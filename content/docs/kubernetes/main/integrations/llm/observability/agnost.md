---
title: Agnost AI
weight: 5
description: Export agentgateway LLM traces to Agnost AI over OTLP/HTTP and review them as user conversations.
---

[Agnost AI](https://agnost.ai/) is a conversation analytics and evals platform for AI agents in production. It accepts OpenTelemetry traces, groups them into users and conversations, and shows where an agent fails, such as frustrated users and slow responses. An agentgateway proxy running in Kubernetes can export LLM traces directly to Agnost AI over OTLP/HTTP, including model, token usage, latency, and prompt and response content.

## Before you begin

1. [Install agentgateway]({{< link-hextra path="/documentation/quickstart/install/" >}}) in your Kubernetes cluster.
2. Set up the [OpenAI LLM provider]({{< link-hextra path="/integrations/llm/providers/openai/" >}}) and its `/openai` route. You can use another provider, but the example requests in this guide use the OpenAI route.
3. Create an [Agnost AI](https://app.agnost.ai/) account and a project for agentgateway traces.
4. Install `kubectl` and `curl`.

## Store your Agnost AI project ID

1. In the [Agnost AI dashboard](https://app.agnost.ai/), open **Settings** > **General** and copy the project ID.
2. Set the project ID in your shell.

   ```sh
   export AGNOST_PROJECT_ID="<your-project-id>"
   ```

3. Create a Kubernetes Secret in the same namespace as the agentgateway proxy.

   ```sh
   kubectl create secret generic agnost-credentials \
     -n {{< reuse "agw-docs/snippets/namespace.md" >}} \
     --from-literal=project-id="${AGNOST_PROJECT_ID}" \
     --dry-run=client -o yaml | kubectl apply -f-
   ```

## Configure trace export

Create an {{< reuse "agw-docs/snippets/backend.md" >}} that enables TLS and sends the project ID from the Secret in the `X-Agnost-Project-ID` header. Then attach an {{< reuse "agw-docs/snippets/policy.md" >}} to the Gateway that serves your LLM route.

```sh
kubectl apply -f- <<'EOF'
apiVersion: {{< reuse "agw-docs/snippets/api-version.md" >}}
kind: {{< reuse "agw-docs/snippets/backend.md" >}}
metadata:
  name: agnost-otlp
  namespace: {{< reuse "agw-docs/snippets/namespace.md" >}}
spec:
  static:
    host: otel.agnost.ai
    port: 443
  policies:
    tls: {}
    auth:
      credentials:
      - location:
          header:
            name: X-Agnost-Project-ID
        secretRef:
          name: agnost-credentials
          key: project-id
---
apiVersion: {{< reuse "agw-docs/snippets/api-version.md" >}}
kind: {{< reuse "agw-docs/snippets/policy.md" >}}
metadata:
  name: agnost-tracing
  namespace: {{< reuse "agw-docs/snippets/namespace.md" >}}
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: agentgateway-proxy
  frontend:
    tracing:
      backendRef:
        group: {{< reuse "agw-docs/snippets/group.md" >}}
        kind: {{< reuse "agw-docs/snippets/backend.md" >}}
        name: agnost-otlp
        port: 443
      protocol: HTTP
      path: /v1/traces
      randomSampling: "true"
      resources:
      - name: service.name
        expression: '"agentgateway"'
      attributes:
        add:
        - name: gen_ai.conversation.id
          expression: 'request.headers["x-session-id"]'
        - name: user.id
          expression: 'request.headers["x-user-id"]'
        - name: llm.input_messages
          expression: 'flattenRecursive(llm.prompt.map(c, {"message": c}))'
        - name: llm.output_messages
          expression: 'flattenRecursive(llm.completion.map(c, {"role": "assistant", "content": c}))'
EOF
```

{{% reuse "agw-docs/snippets/review-table.md" %}}

| Setting | Description |
|---------|-------------|
| `spec.policies.auth.credentials` | Sends the project ID from the `agnost-credentials` Secret in the `X-Agnost-Project-ID` header of each export. |
| `spec.frontend.tracing.attributes.add`, `gen_ai.conversation.id` | Groups requests into one Agnost AI conversation. The example reads the ID from an `x-session-id` request header that your application sends. If the header is missing, agentgateway leaves out the attribute. |
| `spec.frontend.tracing.attributes.add`, `user.id` | Attributes the conversation to a user. The example reads the ID from an `x-user-id` request header. |
| `spec.frontend.tracing.attributes.add`, `llm.input_messages` and `llm.output_messages` | The prompt messages and the completion. Referencing `llm.prompt` or `llm.completion` makes agentgateway inspect request and response bodies. Prompt and response bodies can contain sensitive data, so remove these two entries when your data handling policy does not allow Agnost AI to store message content. |

Agentgateway also emits the standard `gen_ai.*` span attributes for the operation, provider, model, and token usage. Agnost AI stores each LLM request as a model call with these values and its latency.

## Verify the integration

1. Confirm that Kubernetes accepted the backend and attached the policy to the Gateway.

   ```sh
   kubectl get {{< reuse "agw-docs/snippets/backend.md" >}} agnost-otlp -n {{< reuse "agw-docs/snippets/namespace.md" >}}
   kubectl get {{< reuse "agw-docs/snippets/policy.md" >}} agnost-tracing -n {{< reuse "agw-docs/snippets/namespace.md" >}} -o jsonpath='{.status.ancestors[0].conditions}'
   ```

   The backend should report `Accepted=True`. The policy should report both `Accepted=True` and `Attached=True` in its status.

2. Send two requests with the same session ID through agentgateway to the OpenAI route.

   {{< tabs >}}
   {{% tab name="Cloud Provider LoadBalancer" %}}
   ```sh
   curl "$INGRESS_GW_ADDRESS/openai" -H content-type:application/json \
     -H 'x-session-id: session-abc' -H 'x-user-id: user-42' -d '{
     "model": "gpt-4o-mini",
     "messages": [{"role": "user", "content": "Where is my order 123?"}]
   }'
   curl "$INGRESS_GW_ADDRESS/openai" -H content-type:application/json \
     -H 'x-session-id: session-abc' -H 'x-user-id: user-42' -d '{
     "model": "gpt-4o-mini",
     "messages": [
       {"role": "user", "content": "Where is my order 123?"},
       {"role": "assistant", "content": "I need to look that up."},
       {"role": "user", "content": "Thanks, I will wait."}
     ]
   }'
   ```
   {{% /tab %}}
   {{% tab name="Port-forward for local testing" %}}
   ```sh
   curl "localhost:8080/openai" -H content-type:application/json \
     -H 'x-session-id: session-abc' -H 'x-user-id: user-42' -d '{
     "model": "gpt-4o-mini",
     "messages": [{"role": "user", "content": "Where is my order 123?"}]
   }'
   curl "localhost:8080/openai" -H content-type:application/json \
     -H 'x-session-id: session-abc' -H 'x-user-id: user-42' -d '{
     "model": "gpt-4o-mini",
     "messages": [
       {"role": "user", "content": "Where is my order 123?"},
       {"role": "assistant", "content": "I need to look that up."},
       {"role": "user", "content": "Thanks, I will wait."}
     ]
   }'
   ```
   {{% /tab %}}
   {{< /tabs >}}

3. In the [Agnost AI dashboard](https://app.agnost.ai/), open **Conversations**. Ingestion can take up to a minute.
4. Open the conversation for `user-42`. Verify that it lists both requests as model calls, with the prompt and response, model, token usage, and latency of each.

When the model answers with tool calls instead of text, agentgateway records no completion text for that request. The tool results that your application sends in the next request appear in that request's input messages.

## Troubleshoot trace export

- If no traces appear, check that the `agnost-credentials` Secret holds your project ID and that the policy path is `/v1/traces`.
- Set `randomSampling: "true"` while testing. The default is to start no new traces when the request has no incoming trace context.
- If each request appears as its own conversation, check that your application sends the same `x-session-id` header value on every request of a conversation.
- Check the backend and policy `Accepted` and `Attached` conditions, then inspect the proxy logs for OpenTelemetry exporter errors.

For more information, see the [Agnost AI OpenTelemetry guide](https://docs.agnost.ai/otel) and [Kubernetes tracing]({{< link-hextra path="/documentation/observability/traces/setup/" >}}).

---
title: Agnost AI
weight: 5
description: Export agentgateway LLM traces to Agnost AI over OTLP/HTTP and review them as user conversations.
---

[Agnost AI](https://agnost.ai/) is a conversation analytics and evals platform for AI agents in production. It accepts OpenTelemetry traces, groups them into users and conversations, and shows where an agent fails, such as frustrated users and slow responses. Agentgateway can export LLM traces directly to Agnost AI over OTLP/HTTP, including model, token usage, latency, and prompt and response content.

## Before you begin

1. [Complete the LLM quickstart]({{< link-hextra path="/documentation/quickstart/llm/" >}}).
2. Create an [Agnost AI](https://app.agnost.ai/) account and a project for agentgateway traces.
3. Install `curl` for the verification step.

## Get your Agnost AI project ID

1. In the [Agnost AI dashboard](https://app.agnost.ai/), open **Settings** > **General** and copy the project ID.
2. Set the project ID in the shell that starts agentgateway.

   ```sh
   export AGNOST_PROJECT_ID="<your-project-id>"
   ```

## Configure trace export

Add a tracing policy to the agentgateway configuration. Agnost AI accepts OTLP/HTTP at `otel.agnost.ai` and reads the project from the `X-Agnost-Project-ID` header.

```yaml
# yaml-language-server: $schema={{< reuse "agw-docs/snippets/schema.md" >}}
frontendPolicies:
  tracing:
    host: otel.agnost.ai:443
    protocol: http
    path: /v1/traces
    randomSampling: true
    policies:
      backendTLS: {}
      requestHeaderModifier:
        set:
          X-Agnost-Project-ID: "${AGNOST_PROJECT_ID}"
    resources:
      service.name: '"agentgateway"'
    attributes:
      gen_ai.conversation.id: 'request.headers["x-session-id"]'
      user.id: 'request.headers["x-user-id"]'
      llm.input_messages: >-
        flattenRecursive(llm.prompt.map(c, {"message": c}))
      llm.output_messages: >-
        flattenRecursive(llm.completion.map(c, {
          "role": "assistant",
          "content": c
        }))
gateways:
  default:
    port: 3000
routes:
- backends:
  - ai:
      name: openai
      provider:
        openAI:
          model: gpt-4o-mini
  policies:
    backendAuth:
      key: "$OPENAI_API_KEY"
```

{{% reuse "agw-docs/snippets/review-table.md" %}}

| Setting | Description |
|---------|-------------|
| `frontendPolicies.tracing.policies.requestHeaderModifier` | Sets the `X-Agnost-Project-ID` header on each export. Agentgateway expands `${AGNOST_PROJECT_ID}` from the process environment. |
| `gen_ai.conversation.id` | Groups requests into one Agnost AI conversation. The example reads the ID from an `x-session-id` request header that your application sends. If the header is missing, agentgateway leaves out the attribute. |
| `user.id` | Attributes the conversation to a user. The example reads the ID from an `x-user-id` request header. |
| `llm.input_messages`, `llm.output_messages` | The prompt messages and the completion. Referencing `llm.prompt` or `llm.completion` makes agentgateway inspect request and response bodies. Prompt and response bodies can contain sensitive data, so remove these two attributes when your data handling policy does not allow Agnost AI to store message content. |

Agentgateway also emits the standard `gen_ai.*` span attributes for the operation, provider, model, and token usage. Agnost AI stores each LLM request as a model call with these values and its latency.

## Run agentgateway with the configuration

Start agentgateway with the updated file. For Docker, pass the project ID and the provider key into the container without writing them into the image.

```sh
agentgateway -f config.yaml
```

```sh
docker run --rm \
  -p 3000:3000 \
  -v "$PWD/config.yaml:/config.yaml:ro" \
  -e AGNOST_PROJECT_ID \
  -e OPENAI_API_KEY \
  {{< reuse "agw-docs/standalone/image-ref.md" >}}:{{< reuse "agw-docs/standalone/image-tag-default.md" >}} \
  -f /config.yaml
```

## Verify the integration

1. Send two requests with the same session ID through the LLM listener.

   ```sh
   curl http://localhost:3000/v1/chat/completions \
     -H 'Content-Type: application/json' \
     -H 'x-session-id: session-abc' \
     -H 'x-user-id: user-42' \
     -d '{
       "model": "gpt-4o-mini",
       "messages": [{"role": "user", "content": "Where is my order 123?"}]
     }'
   ```

   ```sh
   curl http://localhost:3000/v1/chat/completions \
     -H 'Content-Type: application/json' \
     -H 'x-session-id: session-abc' \
     -H 'x-user-id: user-42' \
     -d '{
       "model": "gpt-4o-mini",
       "messages": [
         {"role": "user", "content": "Where is my order 123?"},
         {"role": "assistant", "content": "I need to look that up."},
         {"role": "user", "content": "Thanks, I will wait."}
       ]
     }'
   ```

2. In the [Agnost AI dashboard](https://app.agnost.ai/), open **Conversations**. Ingestion can take up to a minute.
3. Open the conversation for `user-42`. Verify that it lists both requests as model calls, with the prompt and response, model, token usage, and latency of each.

When the model answers with tool calls instead of text, agentgateway records no completion text for that request. The tool results that your application sends in the next request appear in that request's input messages.

## Troubleshoot trace export

- If no traces appear, confirm that `AGNOST_PROJECT_ID` is set in the environment that starts agentgateway and that `path` is `/v1/traces`.
- Set `randomSampling: true` while testing. The default is to start no new traces when the request has no incoming trace context.
- If each request appears as its own conversation, check that your application sends the same `x-session-id` header value on every request of a conversation.
- Agnost AI accepts OTLP over HTTP. Keep `protocol: http`.

For more information, see the [Agnost AI OpenTelemetry guide](https://docs.agnost.ai/otel) and [OpenTelemetry trace setup]({{< link-hextra path="/documentation/observability/traces/setup/" >}}).

## ChatCompletionRequest

Request body for creating a chat completion. Specify the model, messages, and optional parameters to control the completion behavior.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| model | Model identifier in provider/model format. Supported providers: openai, anthropic, google (e.g., "openai/gpt-4o", "anthropic/claude-sonnet-4-5-20250929", "google/gemini-2.5-pro"). | string | Yes |
| messages | Array of messages representing the conversation history. Must include at least one message with role 'user'. | array of ChatMessage objects | Yes |
| stream | Whether to stream the response as Server-Sent Events (SSE). When true, the response is delivered incrementally as text/event-stream. Defaults to true. | boolean |  |
| async | Process the request asynchronously. Returns a run UID immediately that can be polled via GET /v3/ai/chat_completion_runs/{uid}. Recommended for thinking models (e.g., openai/o1, openai/o3-mini) that may take longer to respond. | boolean |  |
| temperature | Sampling temperature between 0 and 2. Higher values (e.g., 0.8) make the output more random, while lower values (e.g., 0.2) make it more focused and deterministic. | number |  |
| max_tokens | Maximum number of tokens to generate in the completion. The total length of input tokens and generated tokens is limited by the model's context length. | integer |  |
| top_p | Top-p (nucleus) sampling parameter between 0 and 1. The model considers the results of the tokens with top_p probability mass. For example, 0.1 means only tokens comprising the top 10% probability mass are considered. | number |  |
| tools | Array of tool definitions available for the model to call during the completion. The model may choose to call zero or more of these tools based on the conversation context. | array of ToolDefinition objects |  |
| response_format | The format of the model output, for example JSON. When not set, the model returns free-form text. | ResponseFormat object |  |
| stop | Up to 4 sequences where the model will stop generating further tokens. The returned text will not contain the stop sequence. | object |  |

## Example

JSON

```json
{
  "model": "openai/gpt-4o-mini",
  "messages": [
    {
      "role": "user",
      "content": "Say hello"
    }
  ],
  "stream": false,
  "max_tokens": 100
}
```
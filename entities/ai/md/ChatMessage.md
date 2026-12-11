## ChatMessage

A single message in the chat conversation. Messages represent the dialogue between the user, system, assistant, and tools.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| role | The role of the message author. 'system' sets the assistant's behavior, 'user' is the human input, 'assistant' is the model's response, 'tool' is the response to a tool call. | string (enum: `system`, `user`, `assistant`, `tool`) | Yes |
| content | Message content. A string for plain text input, or an array of content parts for multimodal input (images, audio, video, files). | object |  |
| name | Optional name for the participant. Useful for distinguishing between multiple users in a multi-turn conversation. | string |  |
| tool_calls | Tool calls made by the assistant. Only present on messages with role 'assistant' when the model decides to invoke a function. | array of ToolCall objects |  |
| tool_call_id | The unique identifier of the tool call this message responds to. Required on messages with role 'tool'. | string |  |

## Example

JSON

```json
{
  "role": "user",
  "content": "What is the weather in Paris?"
}
```
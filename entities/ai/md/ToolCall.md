## ToolCall

A tool call requested by the assistant during a chat completion. Contains the function name and arguments the model wants to invoke.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| id | Unique identifier for this tool call, used to match tool responses back to the request (e.g., "call_abc123"). | string |  |
| type | The type of tool call. Currently only 'function' is supported. | string (enum: `function`) |  |
| function | The function to be called, including its name and arguments. | object |  |

### Function Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| name | The name of the function to call (e.g., "get_weather"). | string |  |
| arguments | A JSON-encoded string of the arguments to pass to the function (e.g., "{\"location\": \"Paris\"}"). | string |  |

## Example

JSON

```json
{
  "id": "call_abc123",
  "type": "function",
  "function": {
    "name": "get_weather",
    "arguments": "{\"location\": \"Paris\"}"
  }
}
```
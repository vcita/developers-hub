## ToolDefinition

Defines a tool (function) available to the model during chat completion. The model may choose to call one or more tools based on the conversation context.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| type | The type of tool. Currently only 'function' is supported. | string (enum: `function`) | Yes |
| function | The function definition including its name, description, and parameter schema. | object | Yes |

### Function Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| name | The name of the function to be called. Must be a-z, A-Z, 0-9, underscores, or dashes, with a maximum length of 64 (e.g., "get_weather"). | string | Yes |
| description | A clear description of what the function does. The model uses this to decide when and how to call the function (e.g., "Get current weather for a location"). | string |  |
| parameters | A JSON Schema object describing the function's parameters. The model will generate arguments that conform to this schema. | object | Yes |
| strict | Whether to enforce strict schema validation on the generated arguments. When true, the model output is guaranteed to match the schema exactly. | boolean |  |

## Example

JSON

```json
{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get current weather for a location",
    "parameters": {
      "type": "object",
      "properties": {
        "location": {
          "type": "string"
        }
      },
      "required": [
        "location"
      ]
    }
  }
}
```
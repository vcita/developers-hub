## ResponseFormat

Response format specification for structured output. Use this to constrain the model's output to a specific format such as JSON. When not specified, the model returns free-form text.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| type | The format type. 'text' for free-form text (default), 'json_object' for any valid JSON, 'json_schema' for JSON constrained to a specific schema. | string (enum: `text`, `json_object`, `json_schema`) |  |
| json_schema | JSON Schema definition. Required when type is 'json_schema'. Defines the exact structure the model must follow. | object |  |

### Json Schema Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| name | A name for the schema, used for identification (e.g., "person"). | string |  |
| schema | The JSON Schema that the model's output must conform to. | object |  |
| strict | Whether to enforce strict schema validation on the model's output. | boolean |  |

## Example

JSON

```json
{
  "type": "json_schema",
  "json_schema": {
    "name": "person",
    "schema": {
      "type": "object",
      "properties": {
        "name": {
          "type": "string"
        },
        "age": {
          "type": "integer"
        }
      },
      "required": [
        "name",
        "age"
      ]
    }
  }
}
```
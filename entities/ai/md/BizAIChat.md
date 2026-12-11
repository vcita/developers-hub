## BizAIChat

Represents a business AI chat session, including agent, metadata, and audit timestamps.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier (UID) of the chat | string | Yes |
| actor_uid | The unique identifier (UID) of the actor that created the chat | string | Yes |
| agent | Agent associated with the chat | string | Yes |
| metadata | A JSON string used to pass additional information to the chat agent in run time | object |  |
| config | The agent configuration settings for this chat session | object |  |
| created_at | Date the chat was created | string | Yes |
| updated_at | Date the chat was last updated | string | Yes |

### Config Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| instruction | The instructions for the agent. Can be a simple string prompt, a structured object with template variables, or null if not configured. | object |  |
| model_name | The AI model name used for the agent | string |  |

## Example

JSON

```json
{
  "uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "actor_uid": "ghp0f1ee-6c54-4b01-90e6-d701748f0851",
  "agent": "vanilla",
  "metadata": {
    "directory_uid": "k98axtpqg7h1whh6",
    "instruction": "You are a helpful assistant. Answer all questions to the best of your ability."
  },
  "config": {
    "instruction": "You are an experienced business consultant with a friendly voice.",
    "model_name": "gpt-4"
  },
  "created_at": "2021-07-20T14:00:00.000Z",
  "updated_at": "2021-07-20T14:00:00.000Z"
}
```
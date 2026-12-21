## ChatCompletionRun

Represents an async chat completion run. Poll this resource until status is COMPLETED or FAILED.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier of the chat completion run. | string | Yes |
| status | Current status of the run. Possible values: 'QUEUED' (job is waiting to be processed), 'IN_PROGRESS' (job is actively being processed by the LLM provider), 'COMPLETED' (job finished successfully and result is available), 'FAILED' (job encountered an error and error_message is available). | string (enum: `QUEUED`, `IN_PROGRESS`, `COMPLETED`, `FAILED`) | Yes |
| created_at | The date and time when the run was created, in ISO 8601 format (e.g., "2026-02-09T09:31:30.934Z"). | string | Yes |
| updated_at | The date and time when the run was last updated, in ISO 8601 format (e.g., "2026-02-09T09:31:31.000Z"). | string |  |
| result | The completion result. Only present when status is 'COMPLETED'. | ChatCompletion object |  |
| error_message | Error message describing the failure reason. Only present when status is 'FAILED'. | string |  |

## Example

JSON

```json
{
  "uid": "0ce1af9d-3337-419b-933c-02ea21d4d9ca",
  "status": "COMPLETED",
  "created_at": "2026-02-09T09:31:30.934Z",
  "updated_at": "2026-02-09T09:31:31.000Z",
  "result": {
    "uid": "chatcmpl-1677652288-a1b2c3",
    "object": "chat.completion",
    "created_at": "2026-02-09T09:31:30.000Z",
    "model": "openai/gpt-4o-mini",
    "choices": [
      {
        "index": 0,
        "message": {
          "role": "assistant",
          "content": "2 + 2 equals 4."
        },
        "finish_reason": "stop"
      }
    ],
    "usage": {
      "prompt_tokens": 14,
      "completion_tokens": 8,
      "total_tokens": 22
    }
  }
}
```
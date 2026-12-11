## TranscriptionRun

Represents an async transcription run. Poll this resource until status is COMPLETED or FAILED.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier of the transcription run. | string | Yes |
| status | Current status of the run. Possible values: 'QUEUED' (job is waiting to be processed), 'IN_PROGRESS' (job is actively being processed by the transcription provider), 'COMPLETED' (job finished successfully and result is available), 'FAILED' (job encountered an error and error_message is available). | string (enum: `QUEUED`, `IN_PROGRESS`, `COMPLETED`, `FAILED`) | Yes |
| created_at | The date and time when the run was created, in ISO 8601 format (e.g., "2026-02-08T13:18:39.698Z"). | string | Yes |
| updated_at | The date and time when the run was last updated, in ISO 8601 format (e.g., "2026-02-08T13:18:41.000Z"). | string |  |
| result | The transcription result. Only present when status is 'COMPLETED'. | AudioTranscription object |  |
| error_message | Error message describing the failure reason. Only present when status is 'FAILED'. | string |  |

## Example

JSON

```json
{
  "uid": "85ade9f5-2690-48e8-ae5b-b07d6b57b457",
  "status": "COMPLETED",
  "created_at": "2026-02-08T13:18:39.698Z",
  "updated_at": "2026-02-08T13:18:41.000Z",
  "result": {
    "text": "For more information visit www.FEMA.gov",
    "language": "en",
    "duration": 3.5
  }
}
```
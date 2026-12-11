## VoiceCall

Represents a phone call record, including participants, status, recording and audit timestamps.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier of the VoiceCall object | string |  |
| duration | Duration of the call in seconds | integer |  |
| created_at | The time the call was created | string |  |
| updated_at | The time the call was last updated | string |  |
| status | The status of the call (e.g., "ANSWERED_BY_STAFF") | string (enum: `INCOMING_CALL`, `ANSWERED_BY_STAFF`, `MISSED`, `ANSWERED_BY_CALLS_PROVIDER`, `MISSED_CALL_HANDLED`, `VOICEMAIL`) |  |
| direction | The direction of the call. INBOUND for incoming calls to the business, OUTBOUND for outgoing calls from the business. Values are uppercase (e.g., "INBOUND"). | string (enum: `INBOUND`, `OUTBOUND`) |  |
| staff_uid | Unique identifier of the staff member who answered the call | string |  |
| client_uid | Unique identifier of the client who made the call | string |  |
| from_number | The phone number the call was made from | string |  |
| to_number | The phone number the call was made to | string |  |
| call_summary | Text summary of the call | string |  |
| recording | The call recording details | voiceCallRecording object |  |
| external_app_url | Link to an application page with additional details about the call (e.g., "https://example.com/call-details") | string |  |
| external_app_name | The name of the external application that originated or manages the call (e.g., "my.pa") | string |  |
| source_id | A unique source identifier for the call from the provider system (e.g., "call-src-001") | string |  |
| external_uuid | An external unique identifier for the call conversation from the provider system (e.g., "ext-call-001") | string |  |
| handled_by_staff_uid | The unique identifier of the staff who handled the call | string |  |
| handled_at | The date and time when the call was handled | string |  |
| deleted_at | Time the call was deleted - is null if the call is not deleted | string |  |
| transcript_status | Processing status of the associated transcript. IN_PROGRESS means the transcript is being generated, DONE means it is ready, FAILED means generation failed (e.g., "DONE") | string (enum: `IN_PROGRESS`, `DONE`, `FAILED`) |  |

## Example

JSON

```json
{
  "uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "created_at": "2021-07-20T14:00:00.000Z",
  "updated_at": "2021-07-20T14:00:00.000Z",
  "duration": 120,
  "status": "ANSWERED_BY_STAFF",
  "direction": "INBOUND",
  "staff_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "client_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "from_number": "183466347342",
  "to_number": "183466347342",
  "call_summary": "Client called to ask about their account balance",
  "recording": {
    "uid": "rec-abc123xyz",
    "recordingUrl": "https://example.com/recordings/presigned-url",
    "size": 1048576,
    "duration": 300,
    "recording_played": false,
    "recording_type": "CALL"
  },
  "external_app_url": "https://example.com/call-details",
  "external_app_name": "my.pa",
  "source_id": "call-src-001",
  "external_uuid": "ext-call-001",
  "handled_by_staff_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "handled_at": "2021-07-20T14:00:00.000Z",
  "deleted_at": null,
  "transcript_status": "DONE"
}
```
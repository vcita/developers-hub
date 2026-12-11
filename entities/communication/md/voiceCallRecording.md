## VoiceCallRecording

Recording details for a voice call, including a pre-signed access URL and playback metadata.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier of the recording entity (e.g., "rec-abc123xyz") | string | Yes |
| recordingUrl | Pre-signed URL to access the recording file (e.g., "https://example.com/recordings/presigned-url") | string |  |
| size | The size of the recording in bytes (e.g., 1048576) | number | Yes |
| duration | The duration of the recording in seconds (e.g., 300) | number | Yes |
| recording_played | Whether the call recording has been played (e.g., false) | boolean |  |
| recording_type | The type of the recording | string (enum: `CALL`, `VOICEMAIL`) | Yes |

## Example

JSON

```json
{
  "uid": "rec-abc123xyz",
  "recordingUrl": "https://example.com/recordings/presigned-url",
  "size": 1048576,
  "duration": 300,
  "recording_played": false,
  "recording_type": "CALL"
}
```
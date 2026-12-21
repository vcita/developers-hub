## VoiceCallTranscript

Represents the transcript of a voice call, including processing status and individual speaker entries.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| transcript_uid | Unique identifier of the transcript entity (e.g., "a1b2c3d4-5678-90ab-cdef-1234567890ab") | string | Yes |
| status | Processing status of the transcript. IN_PROGRESS means generation is underway, DONE means it is ready, FAILED means generation failed (e.g., "DONE") | string (enum: `IN_PROGRESS`, `DONE`, `FAILED`) | Yes |
| transcript | Array of transcript entries, present only when status is DONE | array of objects |  |

### Transcript Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| timestamp | Timestamp in seconds from start of audio (e.g., 12.5) | number | Yes |
| speaker_role | Role of the speaker in the conversation (e.g., "client", "staff") | string | Yes |
| text | Transcribed text for this segment (e.g., "Hello, how can I help you?") | string | Yes |

## Example

JSON

```json
{
  "transcript_uid": "a1b2c3d4-5678-90ab-cdef-1234567890ab",
  "status": "DONE",
  "transcript": [
    {
      "timestamp": 0,
      "speaker_role": "staff",
      "text": "Hello, thank you for calling. How can I help you today?"
    },
    {
      "timestamp": 3.2,
      "speaker_role": "client",
      "text": "Hi, I'd like to schedule an appointment for next week."
    },
    {
      "timestamp": 7.8,
      "speaker_role": "staff",
      "text": "Sure, let me check available slots for you."
    }
  ]
}
```
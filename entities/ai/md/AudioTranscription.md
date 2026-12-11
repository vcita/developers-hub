## AudioTranscription

Represents an audio transcription result, following the OpenAI Whisper API response format. Contains the transcribed text along with optional metadata such as detected language, audio duration, word-level timestamps, and segment-level data.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| text | The full transcribed text output from the audio file. | string | Yes |
| language | The detected or specified language code in ISO-639-1 format (e.g., "en" for English, "es" for Spanish, "he" for Hebrew). | string |  |
| duration | Total duration of the audio file in seconds (e.g., 3.5). | number |  |
| words | Word-level timestamps for each transcribed word. Only present when using the 'verbose_json' response format. | array of objects |  |
| segments | Segment-level data with timing and optional speaker information. Each segment represents a contiguous block of transcribed speech, useful for diarization and long audio files. | array of objects |  |

### Words Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| word | The transcribed word. | string |  |
| start | Start time of the word in seconds from the beginning of the audio. | number |  |
| end | End time of the word in seconds from the beginning of the audio. | number |  |

### Segments Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| id | Sequential identifier for the segment (e.g., 0, 1, 2). | integer |  |
| start | Start time of the segment in seconds from the beginning of the audio. | number |  |
| end | End time of the segment in seconds from the beginning of the audio. | number |  |
| text | The transcribed text for this segment. | string |  |
| speaker | Speaker identifier when diarization is enabled (e.g., "SPEAKER_00", "SPEAKER_01"). | string |  |

## Example

JSON

```json
{
  "text": "For more information visit www.FEMA.gov",
  "language": "en",
  "duration": 3.5,
  "words": [
    {
      "word": "For",
      "start": 0,
      "end": 0.18
    },
    {
      "word": "more",
      "start": 0.18,
      "end": 0.38
    },
    {
      "word": "information",
      "start": 0.38,
      "end": 0.92
    },
    {
      "word": "visit",
      "start": 0.92,
      "end": 1.24
    },
    {
      "word": "www.FEMA.gov",
      "start": 1.24,
      "end": 3.5
    }
  ],
  "segments": [
    {
      "id": 0,
      "start": 0,
      "end": 3.5,
      "text": "For more information visit www.FEMA.gov",
      "speaker": "SPEAKER_00"
    }
  ]
}
```
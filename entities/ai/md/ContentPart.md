## ContentPart

A content part for multimodal messages. Supports text, images, audio, video, and file inputs. Used within the 'content' array of a ChatMessage when providing multimodal input.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| type | The type of content part. 'text' for plain text, 'image_url' for an image via URL, 'image' for inline image data, 'audio_url' for audio via URL, 'video_url' for video via URL, 'input_audio' for inline audio data, 'file' for file attachments. | string (enum: `text`, `image_url`, `image`, `audio_url`, `video_url`, `input_audio`, `file`) |  |

## Example

JSON

```json
{
  "type": "text"
}
```
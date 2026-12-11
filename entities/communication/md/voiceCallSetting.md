## VoiceCallSetting

Defines voice call settings for a staff member/business, including forwarding, policies, and scripts.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier of the VoiceCallSetting entity (e.g., "56ah3478b56c") | string | Yes |
| business_uid | The unique identifier of the business (e.g., "d290f1ee-6c54-4b01-90e6-d701748f0851") | string | Yes |
| staff_uid | The unique identifier of the staff receiving the forwarded call (e.g., "5ya4gbwm2c3qic8") | string |  |
| forward_number | The phone number of the staff receiving the forwarded call (e.g., "180348567634") | string |  |
| dedicated_number | The dedicated number of the business receiving calls from clients (e.g., "12845783457") | string |  |
| forwarding_enabled | Indicates if voice call forwarding is enabled (e.g., true) | boolean | Yes |
| call_forwarding_policy | Specifies the conditions under which calls are forwarded based on staff availability (e.g., "WORK_HOURS") | string (enum: `ALWAYS`, `WORK_HOURS`, `NEVER`) |  |
| call_timeout_sec | Call ringing timeout in seconds (e.g., 20) | number |  |
| publish_number | Indicates if the dedicated number should be published as the business's phone number (e.g., true) | boolean |  |
| voice_scripts | Configuration of voice messages played to callers during different stages of a voice call. Each key is a message name, value is an object with message (string) and enabled (boolean). | object |  |
| external_app_name | The name of the external application managing the voice call (e.g., "my.pa") | string | Yes |
| app_status | The status of the app (e.g., "INSTALLED") | string (enum: `INSTALLED`, `UNINSTALLED`, `PAYMENT_ISSUE`) | Yes |
| feature | The feature type for this setting (e.g., "VOICE") | string (enum: `VOICE`, `SMS`, `VOICE_SMS`) |  |
| transcript_enabled | Whether automatic transcript processing is enabled for voice calls in this business (e.g., true) | boolean |  |

## Example

JSON

```json
{
  "uid": "56ah3478b56c",
  "business_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "staff_uid": "5ya4gbwm2c3qic8",
  "forward_number": "180348567634",
  "dedicated_number": "12845783457",
  "forwarding_enabled": true,
  "call_forwarding_policy": "WORK_HOURS",
  "call_timeout_sec": 20,
  "publish_number": true,
  "voice_scripts": {
    "greeting_message": {
      "message": "Hi, The call will be forwarded soon, please wait.",
      "enabled": true
    },
    "missed_call_message": {
      "message": "Sorry, please try again later.",
      "enabled": false
    },
    "voicemail_message": {
      "message": "Sorry, the staff is not available right now. Please leave a message after the beep.",
      "enabled": false
    },
    "recording_call_message": {
      "message": "Please note that this is a voice recording, please press 1 to continue.",
      "enabled": false
    }
  },
  "external_app_name": "my.pa",
  "app_status": "INSTALLED",
  "feature": "VOICE",
  "transcript_enabled": true
}
```
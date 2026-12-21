## BusinessRule

Represents a business rule that guides AI behavior for a specific business. Rules are organized by category (tone of voice, business policies, things to avoid, FAQ) and can be AI-generated (system) or user-created. For FAQ category rules, the metadata contains structured question and answer fields extracted from the content. Rules can be activated, deactivated, or held in a pending approval state.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The unique identifier (UID) of the business rule (e.g., "br-a1b2c3d4-5678-90ef-ghij-klmnopqrstuv"). Assigned automatically by the system upon creation. | string | Yes |
| business_uid | The unique identifier (UID) of the business that owns this rule (e.g., "biz-1234abcd-5678-90ef-ghij-klmnopqrstuv"). Automatically set based on the authenticated token. | string | Yes |
| content | The content or text of the business rule (e.g., "Always use a friendly and professional tone when communicating with clients"). For FAQ rules, this typically contains both the question and answer in a combined format. At most 20,000 characters. | string | Yes |
| status | The current status of the business rule, controlling whether the AI agent actively uses it.<br /><br />* `active` - The rule is currently in effect and will be used by the AI agent.<br />* `pending_approval` - The rule has been suggested (typically by the system) and is awaiting staff review before becoming active.<br />* `inactive` - The rule has been deactivated and will not be used by the AI agent. | string (enum: `active`, `pending_approval`, `inactive`) | Yes |
| source | Indicates whether the rule was created by the AI system or by a user (staff member). Only an app token that acts for a staff member can set it on create; a staff token always gets `user`.<br /><br />* `system` - The rule was generated automatically by the AI based on analysis of business conversations.<br />* `user` - The rule was manually created or edited by a staff member. | string (enum: `system`, `user`) | Yes |
| created_by_staff_uid | The UID of the staff member who created the rule (e.g., "stf-9876wxyz-5432-10ab-cdef-ghijklmnopqr"). Will be null for system-generated rules that have not been manually edited. | string |  |
| updated_by_staff_uid | The UID of the staff member who last updated the rule (e.g., "stf-9876wxyz-5432-10ab-cdef-ghijklmnopqr"). Will be null if the rule has never been updated by a staff member. | string |  |
| sort_order | Sort order for displaying rules within a category (e.g., 0). Lower values appear first. Rules within the same category are ordered by this field in ascending order. | integer | Yes |
| metadata | Additional metadata associated with the rule, at most 4,096 characters when serialized. Only an app token that acts for a staff member can set it; a staff token gets `null`. For FAQ rules, includes structured `question` and `answer` fields. For system-generated rules, may include `confidence`, `reasoning`, and `evidence` from the AI analysis. | object |  |
| created_at | The date and time when the business rule was created, in ISO 8601 format (e.g., "2024-12-15T10:30:00.000Z"). | string | Yes |
| updated_at | The date and time when the business rule was last updated, in ISO 8601 format (e.g., "2024-12-16T14:00:00.000Z"). | string | Yes |
| category_code | The category of the business rule. Determines how the AI agent uses this rule.<br /><br />* `tone_of_voice` - Rules about communication style, language, and tone the AI should adopt when interacting with clients.<br />* `policies_and_info` - Rules about business operations, pricing, scheduling policies, and other operational guidelines.<br />* `things_to_avoid` - Rules about topics, phrases, or actions the AI should not mention or perform.<br />* `faq` - Frequently asked questions and their answers. When this category is used, the metadata field should contain structured `question` and `answer` fields.<br />* `client_facing_bot_policies` - Rules specifically for client-facing bot interactions, defining bot behavior, limitations, and escalation policies.<br />* `lead_handling` - Rules about how incoming leads should be qualified, prioritized, and followed up.<br />* `client_handling` - Guidelines for BizAI: which AI recommendations it raises or holds back for leads and clients, what each one recommends, and when. | string (enum: `tone_of_voice`, `policies_and_info`, `things_to_avoid`, `faq`, `client_facing_bot_policies`, `lead_handling`, `client_handling`) | Yes |

### Metadata Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| question | The question part of an FAQ rule (e.g., "What are your business hours?"). Only present for rules with category `faq`. | string |  |
| answer | The answer part of an FAQ rule (e.g., "We are open Monday to Friday, 9 AM to 5 PM."). Only present for rules with category `faq`. | string |  |
| confidence | AI confidence score ranging from 0.0 to 1.0 indicating how confident the system is about this rule (e.g., 0.92). Only present for system-generated rules. | number |  |
| reasoning | AI-generated reasoning explaining why this rule was created or suggested (e.g., "Consistent friendly tone observed across 15 client conversations"). Only present for system-generated rules. | string |  |
| evidence | Evidence from conversations that supports this rule. Contains quotes and references from actual client-staff interactions. | array of objects |  |

## Example

JSON

```json
{
  "uid": "br-a1b2c3d4-5678-90ef-ghij-klmnopqrstuv",
  "business_uid": "biz-1234abcd-5678-90ef-ghij-klmnopqrstuv",
  "content": "Always use a friendly and professional tone when communicating with clients",
  "status": "active",
  "source": "system",
  "created_by_staff_uid": "stf-9876wxyz-5432-10ab-cdef-ghijklmnopqr",
  "updated_by_staff_uid": null,
  "sort_order": 0,
  "metadata": {
    "confidence": 0.92,
    "reasoning": "Consistent friendly tone observed across 15 client conversations"
  },
  "created_at": "2024-12-15T10:30:00.000Z",
  "updated_at": "2024-12-15T10:30:00.000Z",
  "category_code": "tone_of_voice"
}
```
## Staff Quick Action List

Defines a staff member's quick actions and their order/visibility in the UI.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| staff_uid | The unique identifier (UID) of the staff member | string | Yes |
| quick_actions | The staff member's quick actions, with the display order and visibility of each one. | array of objects | Yes |

### Quick Actions Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| name | Name of the quick action | string |  |
| order | Display order of the quick action | integer |  |
| visible | Visibility status of the quick action | boolean |  |
| category | Category the quick action belongs to | string |  |

## Example

JSON

```json
{
  "staff_uid": "d290f1ee6c544b01",
  "quick_actions": [
    {
      "name": "new_appointment",
      "order": 1,
      "visible": true,
      "category": "scheduling"
    },
    {
      "name": "new_invoice",
      "order": 2,
      "visible": false,
      "category": "payments"
    }
  ]
}
```
## StaffPermissionOverridesList

An entity holding the list of permissions that override the default permissions of the BusinessRole assigned to the staff member. When empty role defaults are assigned to the user

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| staff_uid | The unique identifier (UID) of the staff member that the permission overrides apply to | string | Yes |
| permissions | An entity holding the list of permissions that override the default permissions of the BusinessRole assigned to the staff member. When empty, role defaults are assigned to the user. | array of objects | Yes |
| created_at | Date the BusinessRole was created | string | Yes |
| updated_at | Date the BuinsessRole was last updated | string | Yes |

### Permissions Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| key | The unique identifier (UID) of the Permission | string |  |
| state | an enum value of 'allow', 'deny'. Note, when updating the field to 'inherit' the overide is removed and the default permission from the BusinessRole is used | string (enum: `allow`, `deny`) |  |

## Example

JSON

```json
{
  "staff_uid": "d290f1ee-6c54-4b01-90e6-d701748f0851",
  "permissions": [
    {
      "key": "payments.invoices.export",
      "state": "allow"
    },
    {
      "key": "payments.invoices.import",
      "state": "allow"
    },
    {
      "key": "payments.invoices.view",
      "state": "deny"
    },
    {
      "key": "payments.invoices.delete",
      "state": "deny"
    },
    {
      "key": "payments.invoices.create",
      "state": "allow"
    }
  ],
  "created_at": "2021-07-20T14:00:00.000Z",
  "updated_at": "2021-07-20T14:00:00.000Z"
}
```
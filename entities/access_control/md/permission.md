## Permission

An access to capability that can be granted to a Staff member. Permissions follow a hierarchy where category permissions (two-part keys like 'payments.manage') must be enabled before their extended permissions (three-part keys like 'payments.invoices.export') can be used.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| unique_code | The unique identifier of the Permission. The format determines the permission type: category permissions have two parts (e.g., 'payments.manage'), while extended permissions have three parts (e.g., 'payments.invoices.export'). | string | Yes |
| name | The name of the permission shown to the user in English. | string | Yes |
| description | The description of the permission shown to the user in English. | string | Yes |
| permission_type | The type of permission based on its hierarchy level. 'category' permissions (e.g., 'payments.manage') are parent permissions that must be enabled before their child 'extended' permissions (e.g., 'payments.invoices.export') can be used. Category permissions have two parts in their unique_code, while extended permissions have three parts. | string (enum: `category`, `extended`) |  |
| category_key | For extended permissions only. The unique_code of the parent category permission that must be enabled for this extended permission to be valid. For example, if unique_code is 'payments.invoices.export', the category_key would be 'payments.manage'. | string |  |
| position | The display position of the permission in the list of permissions. | integer |  |
| is_changable | Deprecated: Use is_changeable instead. A flag to indicate if the permission, after assigned, can be edited by the business. | boolean |  |
| is_changeable | A flag to indicate if the permission, after assigned, can be edited by the business. By default, permissions are editable but some permissions like business_management.admin_account.manage can not be changed after assigned. | boolean |  |
| created_at | The date and time when the permission was created, in ISO 8601 format. | string | Yes |
| updated_at | The date and time when the permission was last updated, in ISO 8601 format. | string | Yes |

## Example

JSON

```json
{
  "unique_code": "payments.invoices.export",
  "name": "Export Invoices",
  "description": "Can export invoices",
  "permission_type": "extended",
  "category_key": "payments.manage",
  "position": 1,
  "is_changeable": true,
  "created_at": "2021-07-20T14:00:00.000Z",
  "updated_at": "2021-07-20T14:00:00.000Z"
}
```
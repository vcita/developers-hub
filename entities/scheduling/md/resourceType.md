## ResourceType

Defines a type/category of resource required by services (e.g., room type).

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | The entity's unique identifier | string |  |
| created_at | Creation date and time | string |  |
| updated_at | Last update date and time | string |  |
| name | The name of the resource type | string | Yes |
| services | Array of service UIDs that require this resource type | array of strings |  |
| deleted_at | Soft delete timestamp. Null for active resource types | string |  |

## Example

JSON

```json
{
  "uid": "94ca2054-3bb0-4788-8e9e-ee2442975cdd",
  "created_at": "2023-06-15T10:30:00Z",
  "updated_at": "2023-06-15T14:45:10Z",
  "name": "Treatment Room",
  "services": [
    "treatment-service-uid",
    "consultation-service-uid"
  ],
  "deleted_at": null
}
```
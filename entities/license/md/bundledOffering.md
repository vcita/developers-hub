## BundledOffering

A bundled offering represents a relationship between two offerings where one (the child) is automatically included when the other (the parent) is purchased. The parent offering must be of type `package` or `app`, while the child offering can be of type `app` or `addon` (but not `package`). This entity does not include bundled staff seats.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for this bundled offering relationship. | string | Yes |
| created_at | Timestamp indicating when the bundled offering relationship was created, in ISO 8601 format (e.g., "2024-01-01T09:00:00Z"). | string |  |
| updated_at | Timestamp of the bundled offering relationship's most recent update, in ISO 8601 format (e.g., "2024-03-20T12:34:56Z"). | string |  |
| offering_uid | Unique identifier of the parent offering. This is the main product that customers purchase. The parent offering must be of type `package` or `app`. Obtain valid offering UIDs from `GET /v3/license/offerings`. | string | Yes |
| bundled_offering_uid | Unique identifier of the child offering that is bundled with the parent. When the parent offering is purchased, this offering is automatically included at no additional cost. The child offering must be of type `app` or `addon` (not `package`). Obtain valid offering UIDs from `GET /v3/license/offerings`. | string | Yes |

## Example

JSON

```json
{
  "uid": "bc33f12d-98ee-428f-9f65-12bca589cb21",
  "created_at": "2024-01-01T09:00:00Z",
  "updated_at": "2024-03-20T12:34:56Z",
  "offering_uid": "fc33f32c-95ae-4e8f-9f65-18bba589cb43",
  "bundled_offering_uid": "bc33f12d-98ee-428f-9f65-18bba589cb95"
}
```
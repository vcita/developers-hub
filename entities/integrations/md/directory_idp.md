## Directory Idp

Defines the configuration for a Directory's Identity Provider (IDP) integration, including settings for change email, change password, and reset password functionalities.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| uid | Unique identifier for the DirectoryIDP | string | Yes |
| directory_uid | Unique identifier of the directory | string | Yes |
| idp_uid | Unique identifier of the Identity Provider (IDP) | string | Yes |
| change_email | Configuration for change email functionality | object | Yes |
| change_password | Configuration for change password functionality | object | Yes |
| reset_password | Configuration for reset password functionality | object | Yes |
| created_at | Creation timestamp | string | Yes |
| updated_at | Last update timestamp | string | Yes |

### Change Email Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| interaction | The interaction type for change email. 'iframe_modal' opens in an iframe modal, 'new_tab' opens in a new tab, 'api' uses API endpoint, 'disabled' disables the functionality | string (enum: `iframe_modal`, `new_tab`, `api`, `disabled`) | Yes |
| value | The endpoint URL or URL for iframe/new_tab interaction type | string | Yes |

### Change Password Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| interaction | The interaction type for change password. 'iframe_modal' opens in an iframe modal, 'new_tab' opens in a new tab, 'api' uses API endpoint, 'disabled' disables the functionality | string (enum: `iframe_modal`, `new_tab`, `api`, `disabled`) | Yes |
| value | The endpoint URL or URL for iframe/new_tab interaction type | string | Yes |

### Reset Password Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| interaction | The interaction type for reset password. 'iframe_modal' opens in an iframe modal, 'new_tab' opens in a new tab, 'api' uses API endpoint, 'disabled' disables the functionality | string (enum: `iframe_modal`, `new_tab`, `api`, `disabled`) | Yes |
| value | The endpoint URL or URL for iframe/new_tab interaction type | string | Yes |

## Example

JSON

```json
{
  "uid": "dir-idp-123",
  "directory_uid": "dir-456",
  "idp_uid": "idp-789",
  "change_email": {
    "interaction": "iframe_modal",
    "value": "https://example.com/change-email"
  },
  "change_password": {
    "interaction": "new_tab",
    "value": "https://example.com/change-password"
  },
  "reset_password": {
    "interaction": "api",
    "value": "https://api.example.com/reset-password"
  },
  "created_at": "2023-10-01T12:00:00Z",
  "updated_at": "2023-10-01T12:00:00Z"
}
```
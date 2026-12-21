## Directory

Defines a partner directory (brand/tenant) and its core configuration and URLs.

## Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| id | Internal ID for the directory. | integer |  |
| uid | Unique identifier for the directory. | string | Yes |
| name | Name of the directory. Used only internally. | string | Yes |
| partner_name | Partner-facing display name for the directory (e.g., "samplepartner"). | string |  |
| parent_directory_id | ID of the parent directory, if this directory is a child of another directory. Null if top-level. | integer |  |
| admin_business_uid | The uid of the business that is the admin of this directory. Null when the directory has no admin business (e.g., "2kail2r1fx6w7p7a"). | string |  |
| billing_type | Billing type for the directory. | string (enum: `recurly`, `manual`) |  |
| manual_type | Manual type of the directory. Use this to ensure Solution Provider / White Label features even if the directory owner didn't pay for it or there was a payment issue. | string (enum: `solution_provider`, `white_label`, `co_branded`) |  |
| configuration_key | Configuration key for the directory. | string |  |
| branding_theme_id | ID of the branding theme applied to the directory. | string |  |
| management_theme_id | ID of the management theme applied to the directory (e.g., "2366701"). | string |  |
| management_theme_attributes | Attributes for the management theme associated with the directory. | object |  |
| is_managed | Indicates if the directory is managed by a partner. Relevant for reports only. | boolean |  |
| is_deprecated | Indicates if the directory is deprecated. | boolean |  |
| is_slim_register_enabled | Indicates if slim registration mode is enabled during onboarding. | boolean |  |
| locale | Default locale for the directory. | string |  |
| time_zone | Default time zone for the directory. | string |  |
| paypal_email | PayPal email for the directory. | string |  |
| rev_share | Revenue share percentage (e.g., 20). | number |  |
| rev_share_tier2 | Revenue share percentage for tier 2. | number |  |
| only_owner_login_redirect | When true, only the business owner is redirected to the logout URL on logout. When false and logout URL is defined, all logged-out users are redirected. | boolean |  |
| paid_total | Total paid amount. | string |  |
| custom_sms_sending_phone_number | Custom SMS sending phone number. | string |  |
| features | Feature flags for the directory. | object |  |
| features_info | Additional feature information. | object |  |
| settings | Directory settings and configuration options. | object |  |
| welcome_engagement_params | Welcome engagement parameters. | object |  |
| invite_subject | Email subject for invitations. | string |  |
| invite_body | Email body for invitations. | string |  |
| is_unsubscribe_sms | Indicates if unsubscribe text is added to SMS messages. | boolean |  |
| is_disable_analytics | Indicates if analytics are disabled. | boolean |  |
| content_business_id | Content business ID. | integer |  |
| is_content_manager_enabled | Indicates if the directory is added to Verticalization (content manager). | boolean |  |
| is_user_identity_manager_enabled | Indicates if the directory manages user identities. | boolean |  |
| ultimate_monthly_subscription_id | Ultimate monthly subscription ID. | integer |  |
| ultimate_annual_subscription_id | Ultimate annual subscription ID. | integer |  |
| subscriptions_mismatch_at | Timestamp of subscription mismatch. | string |  |
| white_label_subscription_id | White label subscription ID. | integer |  |
| current_subscription_id | Current subscription ID. | integer |  |
| pending_member_id | Pending member ID. | integer |  |
| default_package_id | Default package ID assigned to new businesses in this directory. | integer |  |
| is_default_self_paid | Indicates if default self paid is enabled. | boolean |  |
| redeem_state | Redeem state. | string |  |
| mobile_app_name | Mobile app name. | string |  |
| mobile_app_ios | iOS mobile app URL. | string |  |
| mobile_app_android | Android mobile app URL. | string |  |
| email_template_owner_uid | Email template owner UID. | string |  |
| urls | Collection of setup URLs related to the directory. | object |  |
| domain_hosting | Domain and hosting configuration for the directory's whitelabel setup. | object |  |
| configs | Directory-level configuration flags that control behavior and categorization. | array of strings |  |
| created_at | Timestamp when the directory was created. | string | Yes |
| updated_at | Timestamp when the directory was last updated. | string | Yes |

### Management Theme Attributes Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| id | ID of the management theme. | string |  |
| logo_url | URL of the logo used in the management theme. | string |  |

### Settings Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| block_external_app_uninstall | When enabled, apps purchased via API (payment_type: external) cannot be uninstalled from the App Market. | boolean |  |
| static_page_data | Static page configuration data. Must use the same subdomain as the directory. | object |  |
| myaccount_page_url | My account page URL. | string |  |
| managed_login_url | Managed login URL for SSO (e.g., "https://one.samplepartner.com/authbridge/oauth/login"). | string |  |
| new_staff_url | URL for adding new staff members. | string |  |
| change_password_url | URL for password change (e.g., "https://auth.samplepartner.com/forgot_password?origin_uri=https://one.samplepartner.com/"). | string |  |
| use_login_with_code | Whether login with code is enabled. | boolean |  |
| op_support_url | Operator support page URL. | string |  |
| privacy_policy | Privacy policy URL. If left blank, the default URL is intandem.vcita.com/privacy-policy. | string |  |
| terms_of_service | Terms of service URL. If left blank, the default URL is intandem.vcita.com/terms-of-service. | string |  |
| compliance_in_billing_app | Whether TOS and privacy policy are visible in the billing app. | boolean |  |
| enable_upgrade_page_tab | Whether the upgrade page opens in a new tab ("0" = disabled, "1" = enabled). | string |  |
| enable_separate_payment_method | Whether a separate payment method section is enabled for add-on purchases. Hides the payment method tab and adds a section on the purchased add-ons page ("0" = disabled, "1" = enabled). | string |  |
| external_review_site | External review site configuration. | object |  |
| revshare_coupon | Revenue share coupon code. | string |  |
| app_market_url | Custom app market URL. | string |  |
| ada_handle | ADA chatbot handle code configured in ada.support. Each partner has a separate ADA dashboard (e.g., "samplepartner"). | string |  |
| pendo | Pendo analytics data/configuration for the directory. | string |  |
| chatbot | Custom chatbot HTML snippet injected into the directory pages. | string |  |

### Urls Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| home_url | Home URL for the directory (e.g., "https://www.samplepartner.com/"). | string |  |
| support_url | Support URL for the directory. | string |  |
| faq_url | FAQ URL for the directory. | string |  |
| login_url | Logout redirect URL for the directory. Despite the field name, this is the URL users are redirected to upon logout. | string |  |
| signup_url | Signup URL for the directory. | string |  |
| upgrade_page_url | Upgrade page URL for the directory. | string |  |
| cancel_page_url | Cancel page URL for the directory. | string |  |
| sms_purchase_url | SMS purchase URL for the directory. | string |  |
| backoffice_url | Operator Portal Backoffice URL for the directory. | string |  |

### Domain Hosting Properties

| Name | Description | Type | Required |
| --- | --- | --- | --- |
| subdomain | The subdomain for the directory. Available at subdomain.vcita.com (or subdomain.myclients.io). Required in order to configure host-mapping DNS (e.g., "samplepartner"). | string |  |
| whitelabel_subdomain | When true, forces the whitelabel domain (subdomain.myclients.io) if host mapping is not configured. | boolean |  |
| host_mapping | The whitelabel host for the directory. The vendor must configure the DNS record to point to the configured subdomain.vcita.com or subdomain.myclients.io (e.g., "www.samplepartner.ch"). | string |  |
| ssl_enabled | When true, an SSL certificate has been deployed for the host mapping and all traffic is force-redirected to HTTPS. | boolean |  |
| old_host_mapping | The previous whitelabel host mapping. Used to redirect to myclients.io when the host mapping is removed. | string |  |
| host_mapping_verified_at | Timestamp when the host mapping DNS was last verified. | string |  |

## Example

JSON

```json
{
  "id": 20338,
  "uid": "dir-20338",
  "name": "samplepartner",
  "partner_name": "samplepartner",
  "parent_directory_id": null,
  "admin_business_uid": "2kail2r1fx6w7p7a",
  "billing_type": "manual",
  "manual_type": "co_branded",
  "configuration_key": "samplepartner",
  "branding_theme_id": null,
  "management_theme_id": "2366701",
  "management_theme_attributes": {
    "id": "2366701",
    "logo_url": ""
  },
  "is_managed": true,
  "is_deprecated": false,
  "is_slim_register_enabled": false,
  "locale": "en",
  "time_zone": "America/New_York",
  "paypal_email": "",
  "rev_share": 20,
  "rev_share_tier2": null,
  "only_owner_login_redirect": false,
  "paid_total": null,
  "custom_sms_sending_phone_number": null,
  "features": null,
  "features_info": {
    "524": "available",
    "649": "available"
  },
  "settings": {
    "static_page_data": "",
    "myaccount_page_url": "",
    "managed_login_url": "https://one.samplepartner.com/authbridge/oauth/login",
    "new_staff_url": "",
    "change_password_url": "https://auth.samplepartner.com/forgot_password?origin_uri=https://one.samplepartner.com/",
    "use_login_with_code": false,
    "op_support_url": "",
    "privacy_policy": "",
    "terms_of_service": "",
    "compliance_in_billing_app": true,
    "enable_upgrade_page_tab": "1",
    "enable_separate_payment_method": "0",
    "external_review_site": null,
    "ada_handle": "samplepartner",
    "revshare_coupon": "PARTNER20OFF",
    "app_market_url": "https://apps.samplepartner.com/market",
    "block_external_app_uninstall": false,
    "pendo": "",
    "chatbot": ""
  },
  "welcome_engagement_params": null,
  "invite_subject": null,
  "invite_body": null,
  "is_unsubscribe_sms": false,
  "is_disable_analytics": null,
  "content_business_id": null,
  "is_content_manager_enabled": false,
  "is_user_identity_manager_enabled": true,
  "ultimate_monthly_subscription_id": null,
  "ultimate_annual_subscription_id": null,
  "subscriptions_mismatch_at": null,
  "white_label_subscription_id": null,
  "current_subscription_id": null,
  "pending_member_id": null,
  "default_package_id": 243,
  "is_default_self_paid": true,
  "redeem_state": null,
  "mobile_app_name": "",
  "mobile_app_ios": "",
  "mobile_app_android": "",
  "email_template_owner_uid": "",
  "urls": {
    "home_url": "https://home.example.com",
    "support_url": "https://support.example.com",
    "faq_url": "https://faq.example.com",
    "login_url": "https://login.example.com",
    "signup_url": "https://signup.example.com",
    "upgrade_page_url": "https://upgrade.example.com",
    "cancel_page_url": "https://cancel.example.com",
    "sms_purchase_url": "https://sms.example.com",
    "backoffice_url": "https://backoffice.example.com"
  },
  "domain_hosting": {
    "subdomain": "samplepartner",
    "whitelabel_subdomain": true,
    "host_mapping": "one.samplepartner.com",
    "ssl_enabled": true,
    "old_host_mapping": null,
    "host_mapping_verified_at": "2025-01-20T17:56:00Z"
  },
  "configs": [
    "is_vcita_marketing",
    "is_default_rollout",
    "is_managed_partner"
  ],
  "created_at": "2023-08-01T12:00:00Z",
  "updated_at": "2023-10-01T12:00:00Z"
}
```
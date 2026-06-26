
Identity Attribute Mapping Overview
===================================

*(IDIR, BCeID, and BCSC → Cognito via Keycloak / SiteMinder)*

Overview
--------

This document explains how user identity attributes flow through authentication systems and are mapped into AWS Cognito.

There are two primary integration patterns:

### 1\. IDIR & BCeID (via SiteMinder and Keycloak)

The flow consists of three steps:

1.  **SiteMinder** authenticates the user and provides identity attributes
2.  **Keycloak (Pathfinder SSO)** maps these attributes into OpenID Connect (OIDC) format
3.  **AWS Cognito** maps the OIDC attributes into its user profile

Reference documentation:

-   <https://github.com/bcgov/sso-keycloak/wiki/Identity-Provider-Attribute-Mapping>
-   <https://github.com/bcgov/sso-keycloak/blob/dev/docs/migration-guide.md>

* * * * *

### 2\. BCSC (BC Services Card)

The flow is simpler:

1.  **BCSC OIDC service** provides user attributes via the `userinfo` endpoint
2.  **AWS Cognito** maps these attributes into its user profile

* * * * *

Attribute Mapping Tables
========================

IDIR Mapping
------------

**Note:**\
`preferred_username` is formatted as:

```
{{useridentifier}}@idir

```

| Attribute | SiteMinder | Keycloak (SSO) | Cognito (FAM) |
| --- | --- | --- | --- |
| Email | email | email | email |
| Email Verified | --- | email_verified | email_verified |
| User GUID | useridentifier | idir_user_guid | custom:idp_user_id |
| Username | username | idir_username | custom:idp_username |
| Identity Provider | --- | identity_provider | custom:idp_name |
| Keycloak Username | --- | preferred_username | custom:keycloak_username |
| Display Name | displayname | display_name | custom:idp_display_name |
| First Name | firstname | given_name | given_name |
| Last Name | lastname | family_name | family_name |
| Full Name | --- | name | name |

* * * * *

BCeID Business Mapping
----------------------

**Note:**\
`preferred_username` is formatted as:

```
{{SMGOV_USERGUID}}@bceidbusiness

```

| Attribute | SiteMinder | Keycloak (SSO) | Cognito (FAM) |
| --- | --- | --- | --- |
| Email | email | email | email |
| Email Verified | --- | email_verified | email_verified |
| User GUID | SMGOV_USERGUID | bceid_user_guid | custom:idp_user_id |
| Username | SMGOV_USERDISPLAYNAME | bceid_username | custom:idp_username |
| Identity Provider | --- | identity_provider | custom:idp_name |
| Keycloak Username | --- | preferred_username | custom:keycloak_username |
| Display Name | displayname | display_name | custom:idp_display_name |
| Business GUID | SMGOV_BUSINESSGUID | bceid_business_guid | custom:idp_business_id |
| Business Name | SMGOV_BUSINESSLEGALNAME | bceid_business_name | custom:idp_business_name |

* * * * *

BCSC Mapping
------------

| Attribute | BCSC OIDC | Cognito (FAM) |
| --- | --- | --- |
| Email | email | email |
| Email Verified | email_verified | email_verified |
| User GUID | sub | custom:idp_user_id |
| Identity Provider | aud | custom:idp_name |
| Display Name | display_name | custom:idp_display_name |
| First Name | given_name | given_name |
| Last Name | family_name | family_name |
| Given Names | given_names | custom:given_names |
| Gender | gender | gender |
| Address | address | address |
| Birth Date | birthdate | birthdate |

* * * * *

Token Examples (Simplified)
===========================

Important Notes
---------------

-   Token examples below are representative and include many optional attributes
-   In most implementations, only required attributes should be retained
-   Attribute availability depends on identity provider and configuration

* * * * *

IDIR Example (Cognito ID Token -- Key Fields)
--------------------------------------------

{

  "sub": "user-unique-id",

  "preferred_username": "user@idir",

  "email": "<user@example.com>",

  "email_verified": false,

  "given_name": "John",

  "family_name": "Doe",

  "name": "John Doe",

  "custom:idp_name": "idir",

  "custom:idp_user_id": "GUID",

  "custom:idp_username": "JOHNDOE",

  "custom:idp_display_name": "Doe, John"

}

``

* * * * *

BCeID Business Example (Cognito ID Token -- Key Fields)
------------------------------------------------------

{

  "sub": "user-unique-id",

  "email": "<user@example.com>",

  "custom:idp_name": "bceidbusiness",

  "custom:idp_user_id": "GUID",

  "custom:idp_username": "username",

  "custom:idp_business_id": "business-guid",

  "custom:idp_business_name": "Business Name",

  "custom:idp_display_name": "Display Name"

}

``

* * * * *

BCSC Example (Cognito ID Token -- Key Fields)
--------------------------------------------

{

  "sub": "user-unique-id",

  "email": "<user@example.com>",

  "email_verified": true,

  "given_name": "First",

  "family_name": "Last",

  "custom:given_names": "First Middle",

  "custom:idp_name": "bcsc",

  "custom:idp_user_id": "GUID",

  "custom:idp_display_name": "First Last",

  "birthdate": "YYYY-MM-DD",

  "gender": "value",

  "address": {

    "formatted": "address string"

  }

}

* * * * *

BCSC Technical Considerations
=============================

-   The **BCSC ID token** returned from the token endpoint does **not include user attributes**
-   To retrieve attributes, applications must call the **userinfo endpoint**
-   In some implementations, a **proxy is used** to convert the userinfo response into a compatible format for Cognito

* * * * *

Key Takeaways
=============

-   Identity attributes originate from **external identity providers** (IDIR, BCeID, BCSC)
-   Attributes are **transformed across multiple layers**:
    -   SiteMinder → Keycloak → Cognito (IDIR / BCeID)
    -   BCSC → Cognito directly
-   Attribute naming and structure must be **mapped consistently** to ensure applications receive expected values
-   Only **required attributes should be included** in tokens for security and simplicity


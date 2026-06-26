FAM Runtime Authorization Lookup
================================

Purpose
-------

This document describes how the **FAM Runtime Authorization Lookup** works, including:

-   What inputs it receives
-   How it processes those inputs
-   What outputs it produces

The component is part of the authentication flow and determines which application roles apply to a user.

* * * * *

Overview
========

The **FAM Runtime Authorization Lookup** is an AWS Lambda function triggered during authentication when AWS Cognito generates a JSON Web Token (JWT).

Its role is to:

1.  Identify the user and application
2.  Look up the user's roles in the FAM database
3.  Return the applicable roles to Cognito as group overrides

* * * * *

Inputs
======

Each time the Lambda function is triggered, it receives an **event** from Cognito.

To perform its lookup, the function extracts three key values:

| Requirement | Description | Source Field |
| --- | --- | --- |
| User Type | Identifies the identity provider (e.g., IDIR or BCeID Business) | `request.userAttributes.custom:idp_name` |
| User Identifier | Unique user ID within the identity provider | `request.userAttributes.custom:idp_user_id` |
| Application Identifier | Identifies the application requesting authentication | `callerContext.clientId` |

These values are required for all requests.

* * * * *

Example Input Event 
--------------------------------
```
{

  "callerContext": {

    "clientId": "application-client-id"

  },

  "request": {

    "userAttributes": {

      "custom:idp_name": "idir",

      "custom:idp_user_id": "USER_GUID",

      "custom:idp_username": "USERNAME",

      "email": "<user@example.com>",

      "given_name": "First",

      "family_name": "Last"

    }

  },

  "triggerSource": "TokenGeneration_HostedAuth"

}
```
* * * * *

Processing Behaviour
====================

1\. User Lookup
---------------

The system identifies the user in the FAM database using:

-   `user_type` (IDIR or BCeID)
-   `user_guid` (unique identifier)


* * * * *

2\. Application Lookup
----------------------

The system determines which application is involved based on the Cognito client ID:



* * * * *

3\. Role Lookup
---------------

The system retrieves all roles assigned to the user that apply to the current application.




Role Naming Conventions
-----------------------

### 1\. Simple Roles

If a role has no parent or additional context:

```
<role_name>

```

**Example:**

```
FOM-MINISTRY

```

* * * * *

### 2\. Forest Client Roles (Contextual Roles)

If a role is associated with a forest client and has a parent role:

```
<parent_role_name>.<client_number_id>

```

**Example:**

-   Assigned role: `FOM-SUBMITTER456787`
-   Parent role: `FOM-SUBMITTER`
-   Client ID: `000478HH`

**Resulting group:**

```
FOM-SUBMITTER.000478HH

```

* * * * *

Example Output Event 
---------------------------------
```
{

  "response": {

    "claimsOverrideDetails": {

      "groupOverrideDetails": {

        "groupsToOverride": [

          "FOM-MINISTRY",

          "FOM-SUBMITTER.000478HH"

        ],

        "iamRolesToOverride": [],

        "preferredRole": ""

      }

    }

  }

}
```

* * * * *

Key Takeaways
=============

-   The Lambda function runs during **token generation in Cognito**
-   It uses **user identity + application context** to determine roles
-   Roles are retrieved from the **FAM database**
-   The output is a **set of Cognito group overrides**
-   User records are **created or updated dynamically during login**


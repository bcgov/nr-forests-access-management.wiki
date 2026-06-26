****User‑Role Expiry (End User)**** in Forest Access Management (FAM) enables organizations to grant access that automatically ends at expiry date.

Administrators can assign regular application roles with an optional expiry date, ensuring users have the right access for a certain time period. Expiry rules: roles remain valid until the end of the selected calendar day (BC time), and roles without an expiry never expire. 

Once expired, access is automatically deactivated while remaining visible in FAM for audit, reporting, and troubleshooting purposes.
User‑Role Expiry applies only to end‑user roles (not admin or delegated admin roles). Only active, non‑expired roles are included at JWT token issued by FAM at runtime. For implementation details, integration considerations, and best practices, see the detailed feature documentation.

→ [View details](https://apps.nrs.gov.bc.ca/int/confluence/pages/viewpage.action?pageId=289188133)

***

If you are a developer for FAM consumer apps looking for **API Endpoint integration guide**, please see below:
<details>
<summary>Current <b>User Role Metadata Endpoint</b> (Click to expand)</summary>

## **1. Overview**
The **Current User Role Metadata endpoint** provides downstream systems with **role metadata associated with the authenticated user**.

This API is intended for:

* Consumer services requiring **role context**
* Systems enforcing **authorization decisions**
* Integrations needing **role expiry metadata (as defined in backend)**

***

## **2. Endpoint Details**

| Item            | Value                                                                                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| API Name        | Get Current User Role Metadata                                                                                           |
| HTTP Method     | `GET`                                                                                                                    |
| Endpoint Root   | https://fam.nrs.gov.bc.ca |
| Endpoint Path | `/api/v1/external/me/role-metadata`                                                                                      |
| Authentication  | Bearer Token (JWT)                                                                                                       |
| Request Body    | None                                                                                                                     |
| Response Type   | `application/json`                                                                                                       |
| Swagger UI      | [Dev] <https://1dtlqizlud.execute-api.ca-central-1.amazonaws.com/v1/docs> |

***
## **3. Authentication**

### Required Header

```
Authorization: Bearer <access_token>
```
### Notes

* The endpoint derives the user from the token (no userId parameter required)
* Token must be valid and issued by the configured identity provider (FAM AWS Cognito)

***

## **4. Request**

```
GET /api/v1/external/me/role-metadata
```

| Component    | Value |
| ------------ | ----- |
| Path Params  | None  |
| Query Params | None  |
| Body         | None  |

***

## **5. Response Schema**

```json
{
  "userName": "string",
  "domain": "IDIR",
  "roles": [
    {
      "roleName": "string",
      "displayName": "string",
      "expiryDate": "string",
      "forestClientNumber": "string"
    }
  ]
}
```
## **6. Field Definitions (Fully Aligned with OpenAPI Schema)**

### **Top-Level Fields**

| Field      | Type          | Required | Description                                        |
| ---------- | ------------- | -------- | -------------------------------------------------- |
| `userName` | String        | ✅        | Authenticated user's username (e.g., `JSMITH`)     |
| `domain`   | Enum (String) | ✅        | Identity provider type                             |
| `roles`    | Array         | ❌        | List of roles assigned to the user (empty if none) |

***

### **Domain (Enum Values)**

| Value   | Description              |
| ------- | ------------------------ |
| `IDIR`  | Internal government user |
| `BCEID` | Business BCeID user      |

***

### **Roles Object**

| Field                | Type                        | Required | Description                                     |
| -------------------- | --------------------------- | -------- | ----------------------------------------------- |
| `roleName`           | String                      | ✅        | Role code (e.g., `FOM_REVIEWER`, `SILVA_ADMIN`) |
| `displayName`        | String \| `null`            | ❌        | Human-readable name of the role                 |
| `expiryDate`         | String (ISO 8601) \| `null` | ❌        | UTC timestamp when the role expires. If null, this role never expires.             |
| `forestClientNumber` | String \| `null`            | ❌        | Associated forest client number (if scoped)     |

***
## **Schema Rules & Constraints**

### **Field Constraints**

| Field                | Constraint      |
| -------------------- | --------------- |
| `userName`           | Max length: 20  |
| `roleName`           | Max length: 100 |
| `displayName`        | Max length: 100 |
| `forestClientNumber` | Max length: 8   |

***

## **7. Important Considerations**
* Only **access** token is accepted in header. Else: **401** Error.
* JWT token expiry check is enforced. Else: **401** Error.
* User has to be previously logged into your app (exists in FAM). Else if user does not exist: **403** Error. 

</details>

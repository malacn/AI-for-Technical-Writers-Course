# Create a Customer

Use this endpoint to create one customer record in the Customer Relationship Management (CRM) system.

## Authentication

Authentication uses Open Authorization (OAuth) 2.0 Client Credentials. Request an access token from the token endpoint, then send it in the `Authorization` header of every call.

**Token Request:**

```http
POST https://identity.acmecrm.example.com/oauth2/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>
```

**Token Response:**

```json
{
  "access_token": "eyJ...sample...", 
  "token_type": "Bearer", 
  "expires_in": 3600
}
```

**API Call Authorization:**

```http
Authorization: Bearer <access_token>
```

**Required scope:** `crm.customers.write`  
**Required role:** CRM Administrator or Sales Operations.

---

## Request Parameters

### Headers

| Header | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | string | Yes | Bearer access token. Format: `Authorization: Bearer <access_token>` |
| `Content-Type` | string | Yes | `application/json` |
| `Accept` | string | Recommended | `application/json` |
| `X-Request-Id` | string | No | Caller correlation Identifier (ID). Generated if omitted. |
| `X-Client-Name` | string | No | Integration name, used for audit. |

*Hypertext Transfer Protocol Secure (HTTPS) is required. Extensible Markup Language (XML) is not supported.*

### Path Parameters

This endpoint has no path parameters.

### Query Parameters

This endpoint has no query parameters. Supply customer fields in the JavaScript Object Notation (JSON) body.

### Body Parameters

| Field | Type | Required | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `firstName` | string | Yes | 1–100 characters | Given name. |
| `lastName` | string | Yes | 1–100 characters | Family name. |
| `email` | string | Yes | Valid email format; max 254 characters | Primary email. Primary field for duplicate detection. |
| `phone` | string | No | 7–20 characters; digits, `+`, spaces, hyphens or parentheses | Phone number. |
| `companyName` | string | No | Max 150 characters | Company. |
| `jobTitle` | string | No | Max 100 characters | Job title. |
| `source` | string | Yes | One of: `Website`, `Referral`, `Campaign`, `Event`, `Partner`, `Other` | Record source. |
| `externalId` | string | No | Max 64 characters | Caller identifier. May also identify integration-created records. |
| `consentToContact` | boolean | Yes | `true` or `false` | Contact consent indicator. |

---

## Code Examples

<Tabs>
  <TabItem value="curl" label="Client for URLs (cURL)" default>

```bash
curl -X POST https://api.acmecrm.example.com/v1/customers \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "firstName": "Aarav",
    "lastName": "Mehta",
    "email": "aarav.mehta@example.com",
    "phone": "+91 98765 43210",
    "companyName": "Northstar Technologies",
    "jobTitle": "Product Manager",
    "source": "Referral",
    "externalId": "NS-10027",
    "consentToContact": true
  }'
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
import requests

url = "https://api.acmecrm.example.com/v1/customers"
headers = {
    "Authorization": "Bearer <access_token>",
    "Content-Type": "application/json"
}
payload = {
    "firstName": "Aarav",
    "lastName": "Mehta",
    "email": "aarav.mehta@example.com",
    "source": "Referral",
    "consentToContact": True
}

response = requests.post(url, json=payload, headers=headers)
```

  </TabItem>
  <TabItem value="nodejs" label="JavaScript / Node.js">

```javascript
const url = "https://api.acmecrm.example.com/v1/customers";
const payload = {
    firstName: "Aarav",
    lastName: "Mehta",
    email: "aarav.mehta@example.com",
    source: "Referral",
    consentToContact: true
};

const response = await fetch(url, {
    method: "POST",
    headers: {
        "Authorization": "Bearer <access_token>",
        "Content-Type": "application/json"
    },
    body: JSON.stringify(payload)
});
console.log(response.status, await response.json());
```

  </TabItem>
</Tabs>

---

## Response

### Success Response (`201 Created`)

```http
HTTP/1.1 201 Created
Content-Type: application/json
```

```json
{
  "customerId": "cus_8f12a9c3",
  "status": "created",
  "createdAt": "2026-11-30T10:15:30Z",
  "email": "aarav.mehta@example.com"
}
```

### Response Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `customerId` | string | Unique Identifier (ID) of the newly created customer. |
| `status` | string | Outcome of the request. Example value: `"created"`. |
| `createdAt` | string | Creation time, International Organization for Standardization (ISO) 8601 Coordinated Universal Time (UTC). |
| `email` | string | Email of the created customer. |

---

## Errors

| Hypertext Transfer Protocol (HTTP) Status | Error Code | Description | Recommended Action |
| :--- | :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Missing or invalid field. | Check the field and reason listed in `details`, correct the request and resend. Do not retry unchanged. |
| `401` | `UNAUTHENTICATED` | Token missing, expired or invalid. | Obtain a new access token and resend. |
| `403` | `INSUFFICIENT_PERMISSION` | Scope or role insufficient. | Confirm the token has scope `crm.customers.write` and the integration user has an allowed role. |
| `409` | `DUPLICATE_CUSTOMER` | A customer with the same email already exists. No record is created. | Use the customer search Application Programming Interface (API) to locate and update the existing record. |
| `429` | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded. | Wait as indicated by the `Retry-After` header (where provided), then retry. |
| `500` | `INTERNAL_ERROR` | Unexpected error. | Quote the `requestId` when raising a support query. |

### Error Example

```json
{
  "error": "VALIDATION_ERROR",
  "message": "The request contains invalid fields.",
  "details": [ { "field": "source", "reason": "Unsupported value." } ],
  "requestId": "req_abc123"
}
```

---

## Validation and Behaviour

- **Required Fields:** `firstName`, `lastName`, `email`, `source`, and `consentToContact` must be present.
- **Data Formats:** `email` must be syntactically valid. `source` must be one of the listed values. `consentToContact` must be a boolean.
- **Unique Identifiers:** If `externalId` is supplied, it must be unique for the submitting integration.
- **Duplicate Handling:** `email` is the primary matching field for duplicate detection. If a customer with the same email already exists, the API returns `409 Conflict` and does not create a record.
- **Update Restriction:** This endpoint only creates customers. It does not update existing records.
- **Rate Limit:** 100 requests per minute per integration client. A rate-limited response includes `Retry-After` where applicable.
- **Logging:** Send `X-Request-Id` to correlate calls (generated if omitted) and log it, or the `requestId` returned in the response, for troubleshooting.
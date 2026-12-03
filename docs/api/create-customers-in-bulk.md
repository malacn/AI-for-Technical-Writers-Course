# Create customers in bulk

`POST` `/v1/customers/bulk`

Use this endpoint to create multiple customer records in one request (up to 500). Use it for imports or batch uploads.

---

## Authentication

Authentication uses Open Authorization (OAuth) 2.0 Client Credentials. Request an access token from the token endpoint, then send it in the `Authorization` header of every call.

**Token request:**

```http
POST https://identity.acmecrm.example.com/oauth2/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=<client_id>&client_secret=<client_secret>
```

**Token response:**

```json
{
  "access_token": "eyJ...sample...", 
  "token_type": "Bearer", 
  "expires_in": 3600
}
```

**API call authorization:**

```http
Authorization: Bearer <access_token>
```

**Required scope:** `crm.customers.bulk.write`  
**Required role:** Customer Relationship Management (CRM) Administrator or Sales Operations.

---

## Request parameters

### Headers

| Header | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | string | Yes | Bearer access token. Format: `Authorization: Bearer <access_token>` |
| `Content-Type` | string | Yes | `application/json` |
| `Accept` | string | Recommended | `application/json` |
| `X-Request-Id` | string | No | Caller correlation Identifier (ID). Generated if omitted. |
| `X-Client-Name` | string | No | Integration name, used for audit. |

*Hypertext Transfer Protocol Secure (HTTPS) is required. Extensible Markup Language (XML) is not supported.*

### Path parameters

This endpoint has no path parameters.

### Query parameters

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `validateOnly` | boolean | No | `false` | If `true`, validates the data and returns validation results without creating records. |
| `continueOnError` | boolean | No | `true` | If `true`, valid items are processed and invalid items are reported individually. If `false`, processing stops at the first validation failure. |

### Body parameters

The body is an object containing a `customers` array. Each array item follows the Customer data model.

| Field | Type | Required | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `customers` | array | Yes | At least 1 and at most 500 items | List of Customer objects to create. |
| `customers[].firstName` | string | Yes | 1–100 characters | Given name. |
| `customers[].lastName` | string | Yes | 1–100 characters | Family name. |
| `customers[].email` | string | Yes | Valid email format; max 254 characters | Primary email. Primary field for duplicate detection. |
| `customers[].phone` | string | No | 7–20 characters; digits, `+`, spaces, hyphens or parentheses | Phone number. |
| `customers[].companyName` | string | No | Max 150 characters | Company. |
| `customers[].jobTitle` | string | No | Max 100 characters | Job title. |
| `customers[].source` | string | Yes | One of: `Website`, `Referral`, `Campaign`, `Event`, `Partner`, `Other` | Record source. |
| `customers[].externalId` | string | No | Max 64 characters | Caller identifier. May also identify integration-created records. |
| `customers[].consentToContact` | boolean | Yes | `true` or `false` | Contact consent indicator. |

---

## Code examples

=== "Client for URLs (cURL)"

    ```bash
    curl -X POST "https://api.acmecrm.example.com/v1/customers/bulk?continueOnError=true" \
      -H "Authorization: Bearer <access_token>" \
      -H "Content-Type: application/json" \
      -H "Accept: application/json" \
      -d '{
        "customers": [
          {
            "firstName": "Aarav",
            "lastName": "Mehta",
            "email": "aarav.mehta@example.com",
            "phone": "+91 98765 43210",
            "companyName": "Northstar Technologies",
            "jobTitle": "Product Manager",
            "source": "Referral",
            "externalId": "NS-10027",
            "consentToContact": true
          },
          {
            "firstName": "Mira",
            "lastName": "Rao",
            "email": "mira.rao@example.com",
            "companyName": "Bluefin Labs",
            "source": "Event",
            "externalId": "BF-2041",
            "consentToContact": false
          }
        ]
      }'
    ```

=== "Python"

    ```python
    import requests

    url = "https://api.acmecrm.example.com/v1/customers/bulk"
    params = {"continueOnError": "true"}
    headers = {
        "Authorization": "Bearer <access_token>",
        "Content-Type": "application/json"
    }
    payload = {
        "customers": [
            {
                "firstName": "Mira", 
                "lastName": "Rao", 
                "email": "mira.rao@example.com",
                "source": "Event", 
                "consentToContact": False
            }
        ]
    }

    response = requests.post(url, params=params, json=payload, headers=headers)
    ```

=== "JavaScript / Node.js"

    ```javascript
    const url = "https://api.acmecrm.example.com/v1/customers/bulk?continueOnError=true";
    const payload = {
      customers: [
        { 
          firstName: "Mira", 
          lastName: "Rao", 
          email: "mira.rao@example.com",
          source: "Event", 
          consentToContact: false
        }
      ]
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

---

## Response

### Success response (`200 OK`)

A `200 OK` status is returned when the batch is processed, even if some records fail. You must check the per-record results.

**Example: All records created successfully**

```json
{
  "batchId": "batch_71ac2d",
  "status": "completed",
  "totalRecords": 2,
  "created": 2,
  "failed": 0,
  "results": [
    { "index": 0, "status": "created", "customerId": "cus_8f12a9c3" },
    { "index": 1, "status": "created", "customerId": "cus_9d77b2e1" }
  ]
}
```

**Example: Partial failure (some records rejected)**

```json
{
  "batchId": "batch_71ac2d",
  "status": "completed_with_errors",
  "totalRecords": 3,
  "created": 2,
  "failed": 1,
  "results": [
    { "index": 0, "status": "created", "customerId": "cus_8f12a9c3" },
    { "index": 1, "status": "failed", "error": "VALIDATION_ERROR", "message": "Invalid email." },
    { "index": 2, "status": "created", "customerId": "cus_9d77b2e1" }
  ]
}
```

### Response fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `batchId` | string | Identifier (ID) of the batch. |
| `status` | string | Batch outcome. Values shown in the contract: `completed`, `completed_with_errors`. |
| `totalRecords` | integer | Number of records submitted. |
| `created` | integer | Number of records created. |
| `failed` | integer | Number of records that failed. |
| `results` | array | One result per submitted array index. |
| `results[].index` | integer | Position of the record in the submitted customers array. |
| `results[].status` | string | `created` or `failed`. |
| `results[].customerId` | string | Identifier (ID) of the created customer (present when status is created). |
| `results[].error` | string | Error code (present when status is failed), e.g., `VALIDATION_ERROR`. |
| `results[].message` | string | Human-readable reason (present when status is failed), e.g., `"Invalid email."` |

---

## Errors

These are request-level errors. Problems with individual records are reported inside `results` (see Response section) with a `200 OK`.

| Hypertext Transfer Protocol (HTTP) status | Error code | Description | Recommended action |
| :--- | :--- | :--- | :--- |
| `400` | `BULK_VALIDATION_ERROR` | Invalid batch structure or batch-level field. | Fix the batch structure (for example, a non-empty customers array) and resend. Do not retry unchanged. |
| `401` | `UNAUTHENTICATED` | Token missing, expired or invalid. | Obtain a new access token and resend. |
| `403` | `INSUFFICIENT_PERMISSION` | Scope or role insufficient. | Confirm the token has scope `crm.customers.bulk.write` and the integration user has an allowed role. |
| `413` | `PAYLOAD_TOO_LARGE` | Payload exceeds permitted size. | Reduce the payload size. |
| `429` | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded. | Wait as indicated by the `Retry-After` header (where provided), then retry. |
| `500` | `INTERNAL_ERROR` | Unexpected error. | Quote the `requestId` when raising a support query. |

### Error example

The example below shows the per-record failure format from the contract.

```json
{
  "index": 1, 
  "status": "failed", 
  "error": "VALIDATION_ERROR", 
  "message": "Invalid email."
}
```

---

## Validation and behaviour

- **Batch structure:** The `customers` array must contain at least one record.
- **Validation rules:** Each item is validated with the same Customer data model rules as the single customer endpoint.
- **Duplicate handling:** Duplicates within the same batch are detected by `email`. The later occurrence is rejected. Existing Customer Relationship Management (CRM) records are not updated by this endpoint.
- **Results:** A result is returned for every submitted array index.
- **Error handling (`continueOnError`):** 
  - With `continueOnError=true`, valid items are processed and invalid items are reported individually.
  - With `continueOnError=false`, processing stops at the first validation failure.
- **Validation only (`validateOnly`):** If `validateOnly=true`, the endpoint returns validation results and does not create records.
- **Batch size:** Maximum 500 customers per request.
- **Rate limit:** 10 requests per minute per integration client. A rate-limited response includes `Retry-After` where applicable.
- **Concurrency:** Ordering across separate bulk requests is not guaranteed. The Application Programming Interface (API) version is v1 (in the path).
- **Logging:** Log `X-Request-Id` (or the response `requestId`) and the `batchId` for troubleshooting.
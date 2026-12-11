---
title: Bulk Create Customers — POST /v1/customers/bulk
description: Create up to 500 customer records in one request with POST /v1/customers/bulk. Covers continueOnError, validateOnly, per-record results, and batch error codes.
page_type: reference
endpoint: POST /v1/customers/bulk
scope: crm.customers.bulk.write
stability: draft
canonical: /reference/bulk-create-customers/
---

# Bulk Create Customers

Creates up to 500 customer records in a single request. Use it for imports or batch uploads; to create one record, use Create a Customer.

**Endpoint:** `POST /v1/customers/bulk`
**Base URL:** `https://api.acmecrm.example.com`

!!! warning
    The endpoint returns `200 OK` even when some records fail. Check `status` and the per-record `results` array before treating the batch as successful.

## Authentication

Authentication uses OAuth 2.0 Client Credentials. Request an access token from the token endpoint, then send it in the `Authorization` header of every call.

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
**Required role:** CRM Administrator or Sales Operations
**Rate limit:** 10 requests per minute per integration client. Rate-limited responses include `Retry-After` where applicable.

## Code Examples

=== "cURL"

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

=== "JavaScript"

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

**Success** (`200 OK`, all records created):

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

**Partial failure** (`200 OK`, some records rejected):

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

## Headers

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | string | Yes | Bearer access token. Format: `Authorization: Bearer <access_token>`. |
| `Content-Type` | string | Yes | `application/json`. |
| `Accept` | string | Recommended | `application/json`. |
| `X-Request-Id` | string | No | Caller correlation ID. Generated if omitted. |
| `X-Client-Name` | string | No | Integration name, used for audit. |

HTTPS is required. XML is not supported.

## Path Parameters

This endpoint has no path parameters.

## Query Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `validateOnly` | boolean | No | If `true`, validates the data and returns validation results without creating records. The default value is `false`. |
| `continueOnError` | boolean | No | If `true`, valid items are processed and invalid items are reported individually. If `false`, processing stops at the first validation failure. The default value is `true`. |

## Body Parameters

The body is an object containing a `customers` array. Each item follows the Customer data model. Within a batch, duplicate emails are detected and the later occurrence is rejected; existing CRM records are not updated by this endpoint.

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `customers` | array | Yes | List of customer objects to create. At least 1 and at most 500 items. |
| `customers[].firstName` | string | Yes | Given name. 1–100 characters. |
| `customers[].lastName` | string | Yes | Family name. 1–100 characters. |
| `customers[].email` | string | Yes | Primary email and primary field for duplicate detection. Valid email format; max 254 characters. |
| `customers[].phone` | string | No | Phone number. 7–20 characters; digits, `+`, spaces, hyphens, or parentheses. |
| `customers[].companyName` | string | No | Company. Max 150 characters. |
| `customers[].jobTitle` | string | No | Job title. Max 100 characters. |
| `customers[].source` | string | Yes | Record source. Possible values: `Website`, `Referral`, `Campaign`, `Event`, `Partner`, `Other`. |
| `customers[].externalId` | string | No | Caller identifier. May also identify integration-created records. Max 64 characters. |
| `customers[].consentToContact` | boolean | Yes | Contact consent indicator. `true` or `false`. |

## Response Parameters

| Field | Type | Description |
| :--- | :--- | :--- |
| `batchId` | string | ID of the batch. |
| `status` | string | Batch outcome. Values shown in the contract: `completed`, `completed_with_errors`. |
| `totalRecords` | integer | Number of records submitted. |
| `created` | integer | Number of records created. |
| `failed` | integer | Number of records that failed. |
| `results` | array | One result per submitted array index. |
| `results[].index` | integer | Position of the record in the submitted `customers` array. |
| `results[].status` | string | `created` or `failed`. |
| `results[].customerId` | string | ID of the created customer. Present when `status` is `created`. |
| `results[].error` | string | Error code. Present when `status` is `failed`. Example value: `VALIDATION_ERROR`. |
| `results[].message` | string | Human-readable reason. Present when `status` is `failed`. Example value: `"Invalid email."`. |

!!! note
    Ordering across separate bulk requests is not guaranteed. The API version is v1 (in the path).

## Errors

These are request-level errors. Per-record failures are reported inside `results` with a `200 OK` and are not listed here.

| HTTP Status | Error Code | Cause | Remediation |
| :--- | :--- | :--- | :--- |
| `400` | `BULK_VALIDATION_ERROR` | Invalid batch structure or batch-level field. | Fix the batch structure, for example by sending a non-empty `customers` array, and resend. Do not retry unchanged. |
| `401` | `UNAUTHENTICATED` | Token missing, expired, or invalid. | Obtain a new access token and resend. |
| `403` | `INSUFFICIENT_PERMISSION` | Scope or role insufficient. | Confirm the token has scope `crm.customers.bulk.write` and the integration user has an allowed role. |
| `413` | `PAYLOAD_TOO_LARGE` | Payload exceeds permitted size. | Reduce the payload size. |
| `429` | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded. | Wait as indicated by the `Retry-After` header (where provided), then retry. |
| `500` | `INTERNAL_ERROR` | Unexpected error. | Quote the `requestId` when raising a support query. |
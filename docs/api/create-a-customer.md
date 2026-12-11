---
title: Create a Customer — POST /v1/customers
description: Create one customer record in the CRM with POST /v1/customers. Returns 201 Created. Covers body fields, error codes, and duplicate handling.
page_type: reference
endpoint: POST /v1/customers
scope: crm.customers.write
stability: draft
canonical: /reference/create-customer/
tbc_count: 10
---

# Create a Customer

Creates one customer record. This endpoint does not update existing records; to create multiple customers in one call, use the Bulk Create Customers endpoint.

**Endpoint:** `POST /v1/customers`
**Base URL:** `https://api.acmecrm.example.com`

## Authentication

Authentication uses OAuth 2.0 Client Credentials. Request an access token from the token endpoint, then send it in the `Authorization` header of every call.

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

TODO: confirm the unit of `expires_in` and the token refresh procedure.

**API Call Authorization:**

```http
Authorization: Bearer <access_token>
```

**Required scope:** `crm.customers.write`
**Required role:** CRM Administrator or Sales Operations
**Rate limit:** 100 requests per minute per integration client. Rate-limited responses include `Retry-After` where applicable.

## Code Examples

=== "cURL"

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

=== "Python"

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

=== "JavaScript"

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

**Success** (`201 Created`):

```json
{
  "customerId": "cus_8f12a9c3",
  "status": "created",
  "createdAt": "2026-11-30T10:15:30Z",
  "email": "aarav.mehta@example.com"
}
```

**Failure** (`400 Bad Request`):

```json
{
  "error": "VALIDATION_ERROR",
  "message": "The request contains invalid fields.",
  "details": [ { "field": "source", "reason": "Unsupported value." } ],
  "requestId": "req_abc123"
}
```

TODO: confirm the error body shape for `401`, `403`, `409`, `429`, and `500`. Only the `400` body is shown in the source.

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

This endpoint has no query parameters. Supply customer fields in the JSON body.

## Body Parameters

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `firstName` | string | Yes | Given name. 1–100 characters. |
| `lastName` | string | Yes | Family name. 1–100 characters. |
| `email` | string | Yes | Primary email and primary field for duplicate detection. Valid email format; max 254 characters. |
| `phone` | string | No | Phone number. 7–20 characters; digits, `+`, spaces, hyphens, or parentheses. |
| `companyName` | string | No | Company. Max 150 characters. |
| `jobTitle` | string | No | Job title. Max 100 characters. |
| `source` | string | Yes | Record source. Possible values: `Website`, `Referral`, `Campaign`, `Event`, `Partner`, `Other`. |
| `externalId` | string | No | Caller identifier. May also identify integration-created records. When supplied, must be unique for the submitting integration. Max 64 characters. |
| `consentToContact` | boolean | Yes | Contact consent indicator. `true` or `false`. TODO: confirm how the CRM uses this flag. |

TODO: confirm the maximum request body size for this endpoint.
TODO: confirm the error status and code returned when `externalId` is not unique.
TODO: confirm whether `email` duplicate detection is case-sensitive.

## Response Parameters

| Field | Type | Description |
| :--- | :--- | :--- |
| `customerId` | string | Unique ID of the newly created customer. |
| `status` | string | Outcome of the request. Example value: `"created"`. TODO: confirm the full list of possible values. |
| `createdAt` | string | Creation time, ISO 8601 UTC. |
| `email` | string | Email of the created customer. |

## Errors

| HTTP Status | Error Code | Cause | Remediation |
| :--- | :--- | :--- | :--- |
| `400` | `VALIDATION_ERROR` | Missing or invalid field. | Check the field and reason listed in `details`, correct the request, and resend. Do not retry unchanged. |
| `401` | `UNAUTHENTICATED` | Token missing, expired, or invalid. | Obtain a new access token and resend. |
| `403` | `INSUFFICIENT_PERMISSION` | Scope or role insufficient. | Confirm the token has scope `crm.customers.write` and the integration user has an allowed role. |
| `409` | `DUPLICATE_CUSTOMER` | A customer with the same email already exists. No record is created. | Use the customer search API to locate and update the existing record. TODO: confirm the customer search API endpoint. |
| `429` | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded. | Wait as indicated by the `Retry-After` header (where provided), then retry. |
| `500` | `INTERNAL_ERROR` | Unexpected error. | Quote the `requestId` when raising a support query. TODO: confirm retry guidance for `500`. |

## Open Questions

| # | Item | Owner |
| :--- | :--- | :--- |
| 1 | Unit of `expires_in` and token refresh procedure | Identity team |
| 2 | How the CRM uses `consentToContact` | CRM product |
| 3 | Maximum request body size | API platform |
| 4 | Error status and code when `externalId` is not unique | API platform |
| 5 | Whether email duplicate detection is case-sensitive | CRM product |
| 6 | Full list of `status` values | CRM product |
| 7 | Error body shape for `401`, `403`, `409`, `429`, `500` | API platform |
| 8 | Customer search API endpoint (referenced in `409` remediation) | API platform |
| 9 | Retry guidance for `500` | API platform |
| 10 | Per-value meanings for `source` enum (source provides none) | CRM product |
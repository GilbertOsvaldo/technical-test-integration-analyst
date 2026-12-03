# API Specification – Loan Application

OpenAPI file: `openapi.yaml`  
OpenAPI version: `3.1.0`  
API version: `v1`  
Base URL (placeholder): `https://api.xyz-fintech.example/v1`

## Endpoint

| Method | Path | Purpose |
|---|---|---|
| GET | `/loan-products` | List available loan products. |
| GET | `/loan-products/{productCode}/simulation` | Calculate illustrative loan installment. |
| POST | `/loan-applications` | Create a loan application draft. |
| POST | `/loan-applications/{applicationId}/documents/upload-url` | Request a temporary document upload URL. |
| POST | `/loan-applications/{applicationId}/submit` | Submit an application for processing. |
| GET | `/loan-applications/{applicationId}` | Retrieve application details and status. |
| POST | `/loan-applications/{applicationId}/accept-offer` | Accept a valid loan offer. |

## Important design notes

- Authentication uses an OAuth 2.0 access token represented as a JWT Bearer token.
- `Idempotency-Key` is required on state-changing operations to prevent duplicate processing when a client retries a request.
- `X-Correlation-ID` is used to trace a request across the API Gateway, integration layer, and downstream services.
- The submit and offer-acceptance endpoints return `202 Accepted` because subsequent evaluation or disbursement may continue asynchronously.
- `DISBURSED` must only be assigned after a successful disbursement confirmation from Core Banking.
- File upload is designed around a time-limited pre-signed URL. The backend must verify the uploaded object, file type, size, malware scan result, and association with the correct application.
- The API must enforce object-level authorization so a customer can only access their own application.

## Placeholder / confirmation required

The example domain, product codes, account IDs, amounts, fees, installment values, and response content are illustrative. Product limits, interest calculation method, tenor rules, KYC/credit decision rules, document requirements, consent wording/versioning, data retention, and corporate API standards must be confirmed with the relevant business and technology owners before production use.

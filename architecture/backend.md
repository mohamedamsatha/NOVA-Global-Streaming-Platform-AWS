# NOVA – Backend Architecture

## Overview

NOVA uses Amazon API Gateway, AWS Lambda, and Amazon DynamoDB to implement its premium access backend.

The backend receives authenticated API requests, processes premium access operations, interacts with DynamoDB, and generates CloudFront signed URLs for premium content delivery.

## AWS Services

### 1. Amazon API Gateway

NOVA uses an Amazon API Gateway HTTP API to expose backend endpoints.

**API Name:** `nova`

**API ID:** `8so70z2ah5`

**Stage:** `prod`

**Base URL:**

```text
https://8so70z2ah5.execute-api.ap-south-1.amazonaws.com/prod
```

### Configured Routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/premium/status` | Retrieves premium access status |
| POST | `/api/premium/demo-activate` | Demo premium activation endpoint |
| GET | `/api/premium/signed-url` | Generates a signed URL for premium content |

### 2. JWT Authorizer

API Gateway uses a JWT Authorizer connected to the Amazon Cognito User Pool.

The authorizer validates the JWT presented in the Authorization header before allowing protected requests to reach the backend.

### 3. AWS Lambda

**Function Name:** `nova-premium-backend`

**Runtime:** Node.js 22

**Handler:** `index.handler`

Lambda handles the backend operations:

- Processes premium status requests.
- Handles the demo activation route.
- Retrieves premium access information from DynamoDB.
- Generates CloudFront signed URLs for premium resources.

### 4. Lambda Environment Configuration

The Lambda function uses environment variables to reference its configuration.

| Variable | Purpose |
|---|---|
| `TABLE_NAME` | DynamoDB table name |
| `CLOUDFRONT_KEY_PAIR_ID` | CloudFront public key ID |
| `CLOUDFRONT_PRIVATE_KEY_BASE64` | Base64-encoded private signing key |
| `PREMIUM_RESOURCE_URL` | Premium CloudFront resource URL |
| `ALLOWED_ORIGIN` | Allowed frontend origin for CORS |

**Security:** Private key values and other sensitive credentials are not included in this repository.

### 5. Amazon DynamoDB

**Table Name:** `nova-premium-access`

DynamoDB stores premium access information used by the backend.

Lambda accesses the table through its configured AWS permissions.

## API Request Flow

1. The frontend sends a request to API Gateway.
2. API Gateway's JWT Authorizer validates the authentication token.
3. The request reaches the Lambda backend after authorization.
4. Lambda performs the required operation.
5. Lambda reads or updates the relevant DynamoDB data when needed.
6. The backend returns an API response to the frontend.

## CORS Configuration

The HTTP API is configured to allow requests from the NOVA CloudFront frontend.

| Configuration | Value |
|---|---|
| Allowed Origin | `https://dlauhbko0j8xx.cloudfront.net` |
| Allowed Headers | `authorization`, `content-type` |
| Allowed Methods | GET, POST, OPTIONS |
| Max Age | 300 seconds |
| Allow Credentials | No |

## Security Design

- Cognito authenticates application users.
- API Gateway JWT Authorizer validates protected API requests.
- Lambda executes backend operations.
- DynamoDB stores premium access information.
- Private signing key material is kept out of GitHub.

## Implementation Status

The premium status endpoint has returned an `ACTIVE` response during testing.

The demo activation endpoint and complete signed URL delivery flow require further validation. This documentation does not claim those flows are fully operational.

## Configuration Summary

API Gateway provides the backend API entry point, Cognito JWT authorization protects the configured routes, Lambda processes requests, and DynamoDB stores premium access information.

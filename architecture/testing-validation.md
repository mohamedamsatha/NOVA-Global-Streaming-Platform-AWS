# NOVA – Testing and Validation

## Overview

This document describes the validation approach for the NOVA Global Streaming Platform architecture.

The tests cover frontend delivery, authentication, API authorization, backend integration, and premium content security.

**AWS Region:** `ap-south-1` (Mumbai)

## 1. Frontend Delivery Validation

**Services:** Amazon S3 and Amazon CloudFront

| Test | Expected Result |
|---|---|
| Open the CloudFront application URL | Frontend application loads |
| Request a frontend resource | CloudFront delivers the resource |
| Access the S3 origin directly | Access is restricted according to bucket policy |
| Request frontend content over HTTP | Redirects to HTTPS |

Application URL:

https://dlauhbko0j8xx.cloudfront.net

## 2. Authentication Validation

**Service:** Amazon Cognito

| Test | Expected Result |
|---|---|
| Open the login flow | Cognito Hosted UI appears |
| Submit valid credentials | Authentication succeeds |
| Complete OAuth authorization flow | Browser returns to the configured callback |
| Exchange authorization code | Tokens are returned |
| Use an invalid or expired token | Protected API request is rejected |

## 3. API Authorization Validation

**Services:** Amazon API Gateway and Cognito JWT Authorizer

| Test | Expected Result |
|---|---|
| Send request with valid JWT | Authorized request reaches backend |
| Send request without token | Unauthorized response |
| Send request with invalid JWT | Authorization fails |
| Send request with expired JWT | Authorization fails |

## 4. Backend Validation

**Services:** AWS Lambda and Amazon DynamoDB

| Test | Expected Result |
|---|---|
| Call premium status endpoint | Premium access status is returned |
| Lambda accesses DynamoDB | Database operation succeeds |
| Call demo activation endpoint | Expected activation response is returned |
| Inspect Lambda execution | Backend operation can be investigated |

## 5. Premium Signed URL Validation

**Services:** AWS Lambda and Amazon CloudFront

| Test | Expected Result |
|---|---|
| Request a signed URL | Backend returns a valid signed URL |
| Open a valid signed URL | CloudFront serves the premium resource |
| Open a URL with an invalid signature | CloudFront denies access |
| Open an expired signed URL | CloudFront denies access after expiry |
| Request premium content without a signed URL | CloudFront restricts access |

**Important:** These are validation scenarios. The complete premium signed URL delivery flow is still undergoing end-to-end validation and must not be considered successful until each relevant test has been executed.

## 6. CORS Validation

**Services:** Amazon API Gateway and frontend application

| Test | Expected Result |
|---|---|
| Request API from configured CloudFront origin | Allowed by CORS |
| Request API from an unapproved origin | Browser blocks access according to CORS policy |
| Send an OPTIONS preflight request | Configured CORS response is returned |

## 7. Security Validation

- S3 frontend origin uses CloudFront OAC.
- Cognito handles user authentication.
- API Gateway validates JWT tokens on protected routes.
- CloudFront premium behavior uses a Trusted Key Group.
- Private signing key is not stored in GitHub.
- Premium content is not intentionally exposed through a public S3 URL.

## 8. Current Validation Status

| Component | Status |
|---|---|
| S3 frontend storage | Configured |
| CloudFront frontend delivery | Configured |
| CloudFront OAC | Configured |
| Cognito authentication | Configured |
| API Gateway HTTP API | Configured |
| JWT Authorizer | Configured |
| Lambda backend | Configured |
| DynamoDB premium access table | Configured |
| Premium status endpoint | Returned `ACTIVE` during testing |
| Demo activation endpoint | Requires further validation |
| Signed URL generation and playback | Requires end-to-end validation |

## Conclusion

NOVA demonstrates the integration of AWS content delivery, authentication, API authorization, serverless backend processing, and restricted premium media delivery.

The validation process distinguishes between configured AWS components and functionality that has successfully passed end-to-end testing.

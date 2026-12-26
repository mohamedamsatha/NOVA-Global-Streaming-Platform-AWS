# NOVA – Deployment Guide

## Overview

This document describes the AWS configuration required to deploy the NOVA Global Streaming Platform architecture.

The project uses Amazon S3, CloudFront, Cognito, API Gateway, Lambda, and DynamoDB.

**AWS Region:** `ap-south-1` (Mumbai)

## 1. Amazon S3 – Frontend Storage

1. Create an S3 bucket.
2. Upload the static frontend files.
3. Organize the frontend files under the configured origin prefix.
4. Keep the bucket private.
5. Configure a bucket policy that permits the CloudFront distribution to retrieve objects.

**Configured bucket:** `nova-11`

**Frontend prefix:**

```text
NOVA-CloudFront-Frontend/
```

## 2. Amazon CloudFront – Content Delivery

1. Create a CloudFront distribution.
2. Configure the S3 bucket as the origin.
3. Configure Origin Access Control (OAC).
4. Associate the OAC with the S3 origin.
5. Configure the default behavior for frontend content.
6. Configure the `/premium/*` behavior.
7. Enable HTTPS redirection.
8. Associate the premium behavior with the Trusted Key Group.

**Configured distribution:** `E2GWTEQQK2M2UU`

**Application URL:**

https://dlauhbko0j8xx.cloudfront.net

## 3. Amazon Cognito – Authentication

1. Create a Cognito User Pool.
2. Create a public app client for the browser-based application.
3. Configure the Cognito Hosted UI domain.
4. Enable Authorization Code Grant.
5. Configure PKCE.
6. Configure the required OAuth scopes.
7. Add the CloudFront application URL as the callback and sign-out URL.

## 4. CloudFront Public Key and Trusted Key Group

1. Create a CloudFront public key.
2. Configure the corresponding public key.
3. Create a Trusted Key Group.
4. Add the public key to the group.
5. Associate the Trusted Key Group with the `/premium/*` behavior.

**Configured key group:** `nova`

**Public Key ID:** `K19U16AFN621D7`

Keep the corresponding private key securely stored. Never upload it to GitHub.

## 5. Amazon DynamoDB

1. Create the DynamoDB table.
2. Configure the required primary key structure.
3. Configure the Lambda execution role with the required table permissions.

**Configured table:** `nova-premium-access`

## 6. AWS Lambda – Backend

1. Create the Lambda function.
2. Select the Node.js 22 runtime.
3. Configure the handler as `index.handler`.
4. Package the required application dependencies.
5. Upload the deployment ZIP.
6. Configure the required environment variables.
7. Attach an IAM execution role with appropriate permissions.

**Function name:** `nova-premium-backend`

Required environment variable names:

```text
TABLE_NAME
CLOUDFRONT_KEY_PAIR_ID
CLOUDFRONT_PRIVATE_KEY_BASE64
PREMIUM_RESOURCE_URL
ALLOWED_ORIGIN
```

Do not publish the values of private keys or credentials.

## 7. Amazon API Gateway

1. Create an HTTP API.
2. Configure the Lambda integration.
3. Create the premium API routes.
4. Configure the `prod` stage.
5. Configure the JWT Authorizer using the Cognito User Pool issuer and app client audience.
6. Attach authorization to the protected routes.
7. Configure CORS for the CloudFront frontend origin.

**API name:** `nova`

**API ID:** `8so70z2ah5`

## 8. Deployment Validation

After configuring the services, verify:

- CloudFront can retrieve frontend objects from S3.
- Cognito Hosted UI authentication works.
- The frontend receives authentication tokens.
- API Gateway validates JWT tokens.
- Lambda can access DynamoDB.
- Premium status API returns the expected response.
- Signed URL generation works.
- CloudFront validates signed URLs and delivers premium content.

## Important Notes

- This guide documents the configured NOVA architecture and its deployment sequence.
- It does not include backend source code.
- Do not commit private keys, tokens, or sensitive environment variable values.
- Premium signed URL delivery must be successfully tested before claiming complete end-to-end deployment validation.

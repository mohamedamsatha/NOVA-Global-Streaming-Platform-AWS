# NOVA – AWS Screenshots and Configuration Evidence

This folder contains screenshots demonstrating the AWS services, configurations, and implementation evidence for the NOVA Global Streaming Platform.

Each screenshot will include a brief explanation of:

- AWS service or feature shown.
- Configuration demonstrated.
- Purpose of the configuration.
- Role in the NOVA architecture.

## Screenshot Documentation

Screenshots will be organized and documented in the following sections as implementation evidence is added.

### 1. Amazon S3

Evidence of frontend and premium media storage configuration.

### 2. Amazon CloudFront

Evidence of distribution configuration, origins, cache behaviors, and content delivery settings.

### 3. CloudFront Origin Access Control

Evidence of secure access between CloudFront and the S3 origin.

### 4. Amazon Cognito

Evidence of User Pool, App Client, authentication configuration, and Hosted UI.

### 5. Amazon API Gateway

Evidence of HTTP API routes, JWT authorization, and CORS configuration.

### 6. AWS Lambda

Evidence of the `nova-premium-backend` function configuration.

### 7. Amazon DynamoDB

Evidence of the `nova-premium-access` table configuration.

### 8. CloudFront Premium Security

Evidence of the public key, Trusted Key Group, and restricted `/premium/*` behavior.

## Important Notes

- Only actual AWS console screenshots and genuine application test evidence will be added.
- Sensitive information such as private keys, tokens, and credentials must be hidden.
- Screenshots will be accompanied by clear technical explanations.
- Unverified functionality will not be presented as successfully tested.

## Purpose

This folder provides visual evidence of the AWS architecture and its configuration, making the NOVA project easier to understand and review.

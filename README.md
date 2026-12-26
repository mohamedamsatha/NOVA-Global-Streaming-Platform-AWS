# NOVA – Global Streaming Platform on AWS

NOVA is an AWS-based global streaming platform architecture designed to deliver public and premium video content securely through Amazon CloudFront.

The project demonstrates how AWS services can work together to provide content delivery, user authentication, API-based premium access, secure media delivery, and backend data management.

## Architecture Overview

![NOVA AWS Architecture](architecture/architecture.png)

### Architecture Flow

```mermaid
flowchart TD
    U[User / Browser]

    subgraph Frontend["Frontend Delivery"]
        CF[Amazon CloudFront]
        S3[Amazon S3 - Frontend Files]
        OAC[Origin Access Control]
    end

    subgraph Auth["Authentication"]
        COG[Cognito User Pool]
        JWT[JWT Access Token]
    end

    subgraph Backend["Premium Backend"]
        API[Amazon API Gateway - HTTP API]
        AUTH[JWT Authorizer]
        L[ AWS Lambda - nova-premium-backend]
        DB[(Amazon DynamoDB)]
    end

    subgraph SecureDelivery["Premium Content Delivery"]
        KG[CloudFront Trusted Key Group]
        PK[CloudFront Public Key]
        SIGN[Signed URL]
        VIDEO[S3 Premium Video Object]
    end

    U --> CF
    CF --> OAC
    OAC --> S3

    U --> COG
    COG --> JWT
    JWT --> API
    API --> AUTH
    AUTH --> L
    L --> DB
    L --> SIGN
    SIGN --> CF
    KG --> PK
    PK --> CF
    CF --> VIDEO
```

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Stores frontend files and premium video content |
| Amazon CloudFront | Delivers content globally |
| CloudFront OAC | Secures access to the S3 frontend origin |
| CloudFront Trusted Key Group | Validates signed URL access |
| CloudFront Public Key | Verifies signed URL signatures |
| Amazon Cognito | User authentication |
| Amazon API Gateway | Exposes premium access API endpoints |
| JWT Authorizer | Validates JWT tokens |
| AWS Lambda | Handles premium backend operations |
| Amazon DynamoDB | Stores premium access information |

## Application Components

### 1. Frontend and Content Delivery

The frontend is hosted in Amazon S3 and delivered through Amazon CloudFront.

- S3 stores the frontend website files.
- CloudFront distributes content to users.
- Origin Access Control restricts direct access to the S3 origin.
- CloudFront provides separate delivery behavior for premium content.

**CloudFront URL:**  
https://dlauhbko0j8xx.cloudfront.net

### 2. User Authentication

Amazon Cognito handles user authentication.

The application uses:

- Cognito User Pool
- OAuth 2.0 Authorization Code Grant
- Proof Key for Code Exchange (PKCE)
- OpenID Connect scopes
- JWT tokens

The frontend uses the authenticated user's token when calling protected API endpoints.

### 3. Premium Backend

Amazon API Gateway exposes the premium-related API routes. A JWT authorizer protects the API, and AWS Lambda handles backend operations.

**API Gateway base URL:**

https://8so70z2ah5.execute-api.ap-south-1.amazonaws.com/prod

Configured routes:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/premium/status` | Checks premium access status |
| POST | `/api/premium/demo-activate` | Demo premium activation endpoint |
| GET | `/api/premium/signed-url` | Requests a signed URL for premium content |

### 4. Premium Content Security

Premium video content is stored in Amazon S3 and delivered through CloudFront.

The `/premium/*` CloudFront behavior uses a Trusted Key Group.

The intended access flow is:

1. The authenticated user requests premium content.
2. The frontend requests a signed URL from the backend.
3. Lambda generates a CloudFront signed URL using the private key.
4. CloudFront validates the signature using the configured public key.
5. If the signature and access conditions are valid, CloudFront allows access to the premium resource.

This separates ordinary public content delivery from restricted premium content delivery.

### 5. Database

Amazon DynamoDB stores premium access information.

**Table:** `nova-premium-access`

The backend uses this table when handling premium access-related operations.

## Security Design

- S3 frontend access is controlled through CloudFront Origin Access Control.
- Cognito manages user authentication.
- API Gateway JWT Authorizer protects premium API routes.
- CloudFront Trusted Key Groups support signed URL validation.
- Private signing key material is maintained in Lambda environment configuration and is not published in this repository.

## Project Information

| Property | Value |
|---|---|
| Project | NOVA – Global Streaming Platform |
| Cloud Provider | Amazon Web Services |
| AWS Region | ap-south-1 (Mumbai) |
| Frontend Delivery | Amazon S3 + CloudFront |
| Authentication | Amazon Cognito |
| API | Amazon API Gateway |
| Backend | AWS Lambda |
| Database | Amazon DynamoDB |

## Repository Structure

```text
NOVA-Global-Streaming-Platform-AWS/
│
├── README.md
│
├── architecture/
│   ├── architecture.png
│   ├── frontend.md
│   ├── authentication.md
│   ├── content-delivery.md
│   ├── backend.md
│   ├── premium-security.md
│   └── monitoring.md
│
├── Screenshots/
│   └── README.md
│
├── deployment-guide.md
│
└── testing-validation.md
```

## Documentation

Detailed architecture, AWS configuration, deployment information, and validation evidence will be documented in the corresponding repository files.

## Development Approach

This project focuses on AWS architecture design, service configuration, integration, and cloud-based security implementation.

The repository documents the AWS infrastructure and

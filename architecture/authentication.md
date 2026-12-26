# NOVA – Authentication Architecture

## Overview

NOVA uses **Amazon Cognito** to authenticate users and manage application sign-in.

The application uses OAuth 2.0 Authorization Code Grant with Proof Key for Code Exchange (PKCE). After successful authentication, Cognito provides tokens that the frontend can use when accessing protected API endpoints.

## AWS Service

### Amazon Cognito User Pool

**User Pool ID:**

```text
ap-south-1_xSpQ1iB29
```

**Cognito Domain:**

```text
https://ap-south-1xspq1ib29.auth.ap-south-1.amazoncognito.com
```

**App Client ID:**

```text
7ngbiu8dl1hvfep9nliadpcpfd
```

The application uses a public app client without a client secret because it is a browser-based application.

## OAuth Configuration

| Configuration | Value |
|---|---|
| OAuth Flow | Authorization Code Grant |
| PKCE | Enabled |
| Scopes | `openid`, `email`, `profile` |
| Callback URL | `https://dlauhbko0j8xx.cloudfront.net/` |
| Sign-out URL | `https://dlauhbko0j8xx.cloudfront.net/` |
| Client Type | Public SPA client |
| Client Secret | Not configured |

## Authentication Flow

1. The user opens the NOVA frontend.
2. The frontend redirects the user to the Cognito Hosted UI.
3. The user enters their login credentials.
4. Cognito authenticates the user.
5. Cognito redirects the browser to the configured callback URL with an authorization code.
6. The frontend exchanges the authorization code for tokens using the PKCE verifier.
7. The frontend receives the authentication tokens.
8. The frontend uses the appropriate JWT token when calling protected API endpoints.

## What is PKCE?

PKCE stands for Proof Key for Code Exchange.

It protects the authorization code exchange process in public clients such as browser-based applications.

It uses two important values:

- **Code Verifier:** A randomly generated secret value kept by the client during the authentication flow.
- **Code Challenge:** A transformed value derived from the code verifier and sent during the authorization request.

The authorization server verifies the code verifier during token exchange.

This helps prevent an intercepted authorization code from being used by another party.

## JWT Authorization

NOVA uses API Gateway's JWT Authorizer to protect premium API routes.

| Configuration | Value |
|---|---|
| Issuer | `https://cognito-idp.ap-south-1.amazonaws.com/ap-south-1_xSpQ1iB29` |
| Audience | Cognito App Client ID |
| Identity Source | `$request.header.Authorization` |

The frontend sends the token in the Authorization header:

```http
Authorization: Bearer <JWT_TOKEN>
```

API Gateway validates the JWT before allowing the request to reach the backend integration.

## Security Benefits

- Managed user authentication through Amazon Cognito.
- OAuth 2.0 Authorization Code Grant.
- PKCE protection for browser-based authentication.
- JWT-based API authorization.
- No client secret stored in the browser.
- Protected premium API endpoints.

## Configuration Summary

Amazon Cognito handles user authentication, while API Gateway validates JWT tokens for protected API requests. This separates user sign-in from backend API authorization.

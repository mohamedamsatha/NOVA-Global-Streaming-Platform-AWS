# NOVA – Global Content Delivery Architecture

## Overview

NOVA uses Amazon CloudFront to deliver frontend assets and video content to users. Amazon S3 acts as the origin storage for these resources.

CloudFront provides a unified delivery layer with separate cache behaviors for normal frontend content and premium video content.

## AWS Services

### 1. Amazon S3

**Bucket:** `nova-11`

The S3 bucket stores:

- Static frontend files.
- Premium video objects.

The configured CloudFront origin path is:

```text
/NOVA-CloudFront-Frontend
```

### 2. Amazon CloudFront

CloudFront distributes content through its global edge network.

**Distribution ID:** `E2GWTEQQK2M2UU`

**Distribution Domain:**

```text
dlauhbko0j8xx.cloudfront.net
```

CloudFront receives viewer requests and selects the appropriate cache behavior based on the requested path.

## CloudFront Cache Behaviors

NOVA uses separate behaviors for public frontend content and premium resources.

| Configuration | Public Content | Premium Content |
|---|---|---|
| Path pattern | Default behavior (`*`) | `/premium/*` |
| Origin | S3 | S3 |
| Viewer protocol | HTTPS redirect | HTTPS redirect |
| Allowed methods | Default behavior | GET, HEAD |
| Restrict viewer access | No | Yes |
| Trusted key group | Not required | `nova` |
| Cache policy | Distribution default | CachingOptimized |

## Public Content Delivery Flow

1. The user requests a public frontend resource.
2. CloudFront receives the request.
3. CloudFront checks its cache.
4. If the object is not cached, CloudFront retrieves it from S3.
5. The requested resource is returned to the user.

## Premium Content Delivery Flow

1. The user requests a premium video.
2. The application requests a signed URL from its backend.
3. The backend generates a CloudFront signed URL.
4. The browser requests the premium resource using that URL.
5. CloudFront validates the signature using the configured Trusted Key Group.
6. If the signature is valid and the access conditions are satisfied, CloudFront serves the video.

**Note:** The complete premium signed URL delivery flow is still undergoing end-to-end validation.

## Origin Access Control

Origin Access Control (OAC) secures CloudFront access to the S3 origin.

The S3 bucket policy grants the configured CloudFront distribution permission to retrieve objects. This prevents relying on public bucket access for frontend delivery.

## Benefits

- Global content delivery through CloudFront.
- S3-based origin storage.
- Separate public and premium delivery behaviors.
- HTTPS viewer access.
- Restricted premium content access using signed URLs.
- Caching to improve delivery performance.

## Configuration Summary

Amazon S3 stores NOVA's frontend and premium video resources. CloudFront distributes these resources using path-based behaviors, while a Trusted Key Group is configured for premium content protection.

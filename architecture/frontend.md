# NOVA – Frontend Architecture

## Overview

NOVA uses Amazon S3 and Amazon CloudFront to host and deliver its frontend application.

The frontend files are stored in an S3 bucket, while CloudFront acts as the content delivery layer between users and the S3 origin.

## AWS Services

### 1. Amazon S3

**Bucket:** `nova-11`

Amazon S3 stores the static frontend files of the NOVA streaming platform.

Configured frontend origin path:

```text
/NOVA-CloudFront-Frontend
```

S3 acts as the origin for CloudFront rather than serving the website directly to users.

### 2. Amazon CloudFront

CloudFront distributes frontend content to users through its global edge network.

**Distribution ID:**

```text
E2GWTEQQK2M2UU
```

**CloudFront Domain:**

```text
dlauhbko0j8xx.cloudfront.net
```

**Application URL:**

https://dlauhbko0j8xx.cloudfront.net

### 3. Origin Access Control (OAC)

Origin Access Control secures communication between CloudFront and the S3 bucket.

- CloudFront uses OAC to access the S3 origin.
- The S3 bucket policy permits access from the configured CloudFront distribution.
- Users access frontend content through CloudFront instead of directly accessing the S3 origin.

### 4. CloudFront Origin Configuration

| Configuration | Value |
|---|---|
| Origin type | Amazon S3 |
| S3 bucket | `nova-11` |
| Origin path | `/NOVA-CloudFront-Frontend` |
| Origin Access | Origin Access Control |
| OAC name | `oac-nova-11-s3.amazonaws.com-my2w9hxq6pk` |

## Frontend Request Flow

1. A user opens the NOVA CloudFront URL.
2. CloudFront receives the request.
3. CloudFront checks its cache.
4. If the requested object is not available in cache, CloudFront retrieves it from the S3 origin.
5. CloudFront returns the frontend content to the user.

## Architecture Benefits

- Global content delivery through CloudFront.
- Centralized frontend hosting using Amazon S3.
- Private S3 origin access through OAC.
- Reduced direct exposure of the S3 bucket.
- Improved content delivery performance through caching.

## Configuration Summary

The NOVA frontend uses an S3 bucket as its static content origin and CloudFront as its delivery layer. OAC is configured to allow the CloudFront distribution to securely retrieve frontend objects from S3.

This document describes the frontend hosting and delivery architecture, not the frontend source code.

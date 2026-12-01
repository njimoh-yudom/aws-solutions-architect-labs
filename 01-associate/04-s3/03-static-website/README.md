# 01-associate / 04-s3 - Exercise 3: Static Website Hosting

**Date:** Dec 1, 2026
**Cost:** $0.00
**Status:** Done and Tested

## 1. Business Problem

NexaPay required a simple public landing page without provisioning or managing an EC2 server. S3 Static Website Hosting provides serverless hosting for static content at minimal cost.

## 2. Solution

- Bucket: `nexapay-website-jimbo945839`
- Region: us-east-1
- Static website hosting: Enabled
- Hosting type: Host a static website
- Index document: `index.html`
- Error document: `index.html`
- Bucket website endpoint: `http://nexapay-website-jimbo945839.s3-website-us-east-1.amazonaws.com`
- Block Public Access: OFF (all 4 settings disabled - intentional for public website only)
- Bucket Policy: Public Read - Allow `s3:GetObject` for Principal `*` on Resource `arn:aws:s3:::nexapay-website-jimbo945839/*`

## 3. Verification

### Static Website Hosting Enabled
- Path: S3 -> `nexapay-website-jimbo945839` -> Properties -> Static website hosting -> Edit
- Settings: Enable, Host a static website, Index document `index.html`, Error document `index.html`
- Saved. Properties shows: S3 static website hosting Enabled, Bucket website endpoint as above.

### Block Public Access Disabled
- Path: Permissions -> Block Public Access
- Verified: Block all public access = Off. Required for public website, otherwise Bucket Policy is blocked.

### Bucket Policy Applied
- Path: Permissions -> Bucket policy -> Edit
- Policy applied:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::nexapay-website-jimbo945839/*"
    }
  ]
}
```
- Policy allows public read of objects only. It does not allow Put, Delete, or ListBucket.

### Website Test
- Opened Bucket website endpoint in browser: `http://nexapay-website-jimbo945839.s3-website-us-east-1.amazonaws.com`
- Result: Page displayed "Hello NexaPay - Version 2" and "NexaPay is a secure fintech for Africa - Updated."
- Contrast with Exercise 2: Same object via Object URL in Private window returned AccessDenied. Via Website Endpoint after public configuration, it returns the website content. This confirms the change from private to public was intentional and effective.

## 4. Key Concepts Verified

- **Website Endpoint vs Object URL:** Website Endpoint uses `s3-website-` and `http://` (e.g. `http://nexapay-website-jimbo945839.s3-website-us-east-1.amazonaws.com`). Object URL uses `s3.` and `https://`. Only the Website Endpoint applies Index / Error document routing.
- **Public Access Requires Two Steps:** Block Public Access OFF alone does not grant access. A Bucket Policy granting `s3:GetObject` to `*` is also required. Both were applied.
- **Scope of Public Read:** `Resource: .../*` grants read on objects inside the bucket. It does not grant ListBucket on the bucket itself.

## 5. Cost & Cleanup

- **Cost:** $0.00 - Within S3 Free Tier.
- **Cleanup:** Bucket left public for verification. To return to private: Delete Bucket Policy, re-enable Block Public Access (all 4 settings), disable Static Website Hosting. No cleanup performed yet, as bucket will be reused for Lifecycle exercise.
- **Next:** Exercise 4 - Lifecycle + Storage Classes

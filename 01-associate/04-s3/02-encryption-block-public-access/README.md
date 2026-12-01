# 01-associate / 04-s3 - Exercise 2: Encryption + Block Public Access

**Date:** Nov 30, 2026
**Cost:** $0.00
**Status:** Done and Tested

## 1. Business Problem

NexaPay required two baseline controls for S3:
1. Data at rest must be encrypted, even if underlying storage media is compromised.
2. The bucket must remain private by default, even if an ACL or Bucket Policy is misconfigured.

## 2. Solution

- Bucket: `nexapay-website-jimbo945839`
- Region: us-east-1
- Default encryption: SSE-S3 (Server-side encryption with Amazon S3 managed keys)
- Bucket Key: Enabled
- Blocked encryption types: SSE-C blocked
- Block Public Access: Block all public access = On, all 4 individual settings = On
- Bucket policy: None

## 3. Verification

### Default Encryption
- Path: S3 -> `nexapay-website-jimbo945839` -> Properties -> Default encryption -> Edit
- Confirmed: Encryption type SSE-S3, Bucket Key Enabled, Blocked encryption type SSE-C.
- Saved changes. Properties now shows Default encryption SSE-S3 / Enabled.

All objects uploaded to S3 since January 2023 are encrypted with SSE-S3 by default. The Default encryption setting defines the default key management method for future uploads:
- **SSE-S3:** AWS-managed keys. No key management required. No additional charge. Appropriate for website assets.
- **SSE-KMS:** Customer-managed keys in AWS KMS. Provides key-level access control, CloudTrail audit of key usage, and ability to disable a key. $1/month per key plus request charges. Appropriate for sensitive data such as payment reports in production.
- **DSSE-KMS:** Dual-layer KMS encryption. For highly regulated workloads.
- **SSE-C:** Customer-provided keys. Blocked, as loss of the key results in permanent data loss.

Encryption at rest (SSE-S3) does not replace encryption in transit. In-transit protection is provided separately by HTTPS / TLS when using the Console or AWS CLI.

### Block Public Access
- Path: S3 -> `nexapay-website-jimbo945839` -> Permissions -> Block Public Access -> Individual settings
- Verified all 4 settings On:
  1. Block public access granted through new ACLs - On
  2. Block public access granted through any ACLs - On
  3. Block public access granted through new public bucket or access point policies - On
  4. Block public access granted through any public bucket or access point policies - On
- Console banner: "Public access is blocked because Block Public Access settings are turned on for this bucket."

### Public Access Test
- Copied Object URL: `https://nexapay-website-jimbo945839.s3.us-east-1.amazonaws.com/index.html`
- Opened URL in a Private / Incognito browser window (unauthenticated).
- Result:
  ```xml
  <Error>
    <Code>AccessDenied</Code>
    <Message>Access Denied</Message>
  </Error>
  ```
- Access Denied is the expected result for a private bucket and confirms Block Public Access is effective.

## 4. Lessons Learned

- S3 objects are encrypted by default since January 2023. The Default encryption setting selects the key management method, not whether encryption occurs.
- SSE-S3 is sufficient for public website assets. SSE-KMS is preferred for sensitive data requiring key control and audit.
- Block Public Access must remain enabled for private buckets. It is disabled only for intentional public hosting, as in Exercise 3.
- The Objects tab is available only inside a specific bucket. The Buckets list page does not expose Objects / Properties / Permissions tabs.

## 5. Cost & Cleanup

- **Cost:** $0.00 - Within S3 Free Tier.
- **Cleanup:** None. Bucket retained for Exercise 3 Static Website, where Block Public Access will be intentionally disabled and a public read Bucket Policy applied.
- **Next:** Exercise 3 - Static Website Hosting

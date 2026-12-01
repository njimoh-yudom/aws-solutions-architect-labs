# 01-associate / 04-s3 - Exercise 4: Lifecycle + Storage Classes

**Date:** Dec 1, 2026
**Cost:** $0.00
**Status:** Done and Tested

## 1. Business Problem

NexaPay report data has different access patterns over time. Recent reports are accessed daily, older reports are rarely accessed but must be retained for audit. Keeping all data in S3 Standard results in unnecessary storage cost. A Lifecycle rule automates transition to cheaper storage classes and eventual expiration.

## 2. Solution

- Bucket: `nexapay-website-jimbo945839`
- Region: us-east-1
- Lifecycle rule: `NexaPay-Test-Lifecycle`
- Status: Enabled
- Scope: Filtered (prefix `logs/` - does not apply to `index.html`)
- Current version actions:
  - Transition to Standard-IA - 30 days after object creation
  - Transition to Glacier Flexible Retrieval - 60 days after object creation
  - Expire current versions - 365 days after object creation

## 3. Verification

### Lifecycle Rule Created
- Path: S3 -> `nexapay-website-jimbo945839` -> Management -> Lifecycle rules -> Create lifecycle rule
- Configured: Transition to Standard-IA at 30 days, Transition to Glacier Flexible Retrieval at 60 days, Expire at 365 days. Acknowledged transition cost per request.
- Result: Management tab shows Lifecycle rules (1) - `NexaPay-Test-Lifecycle` - Status Enabled - Scope Filtered - Current version actions Transition to Standard-IA...

### Scope Verification
- Rule scope is Filtered to `logs/` prefix. `index.html` at bucket root is not affected. Website remains in S3 Standard and continues to serve correctly.

## 4. Key Concepts Verified

- **Storage Classes:** S3 Standard for frequent access, Standard-IA for infrequent access (minimum 30 days), Glacier Flexible Retrieval for archive (minimum 90 days), Glacier Deep Archive for long-term archive (minimum 180 days).
- **Lifecycle Automation:** Rules run once per day and apply to matching objects automatically. No manual movement required.
- **Minimum Object Size:** Objects less than 128 KB are not transitioned, as transition cost exceeds storage saving. Test objects such as 96 B `index.html` will not transition. The rule applies to realistic objects such as multi-MB reports.
- **Transition Cost:** Each transition incurs a per-request charge. Rules should not be applied to large numbers of tiny objects without cost analysis.

## 5. Cost & Cleanup

- **Cost:** $0.00 - No transitions have occurred yet. Rule will apply only to objects in `logs/` prefix after 30 days.
- **Cleanup:** None. Rule retained for reference. To remove: Management -> Lifecycle rules -> Select rule -> Delete.
- **Next:** Exercise 5 - Cross-Account Access, Exercise 6 - CLI version

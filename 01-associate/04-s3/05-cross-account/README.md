# 01-associate / 04-s3 - Exercise 5: Cross-Account Access (Design + Validation)

**Date:** Dec 1, 2026
**Cost:** $0.00
**Status:** Done - Design Validated, Policy Removed After Validation

## 1. Business Problem

NexaPay required a method to grant an external audit firm (separate AWS account) read-only access to a single prefix `reports/shared-audit/` without sharing credentials, without granting access to other prefixes, and without creating IAM users for external personnel in the NexaPay account.

## 2. Solution (Design)

- Bucket: `nexapay-reports-jimbo945839`
- Region: us-east-1
- Access model: Resource-based Bucket Policy in Account A (NexaPay) + IAM Role with Trust Policy in Account B (Auditor). Both sides are required. One side alone results in Access Denied.
- Intended scope: Account B can ListBucket limited to `reports/shared-audit/` and GetObject on `reports/shared-audit/*` only. No Put, Delete, or List on other prefixes.
- Production Principal: `arn:aws:iam::<Account-B-ID>:root` - Replace placeholder with real auditor Account ID. In Account B, the administrator controls which of their users can use the access via an IAM Role.

## 3. Policy Design

Validated policy structure (two statements, split by action):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CrossAccountList",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<Account-B-ID>:root"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::nexapay-reports-jimbo945839",
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "reports/shared-audit/",
            "reports/shared-audit/*"
          ]
        }
      }
    },
    {
      "Sid": "CrossAccountGet",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<Account-B-ID>:root"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::nexapay-reports-jimbo945839/reports/shared-audit/*"
    }
  ]
}
```

## 4. Verification

### Attempt 1 - Single Statement (Failed Validation)
- Initial design combined ListBucket + GetObject in one statement with Condition `s3:prefix` and `StringEquals`.
- Console reported 3 errors: ListBucket and GetObject require different Resource types, and `s3:prefix` condition does not apply to GetObject. `StringEquals` does not support wildcard in prefix.
- Corrected by splitting into two statements: ListBucket only (Resource = bucket, Condition = StringLike + s3:prefix) and GetObject only (Resource = bucket/reports/shared-audit/*, no Condition).

### Attempt 2 - Placeholder Account ID (Failed Save)
- Pasted corrected JSON with Principal `arn:aws:iam::123456789012:root` (AWS docs example ID).
- Console validation: Errors 0, Warnings 0, but Save failed with "Unknown Error - Invalid principal in policy".
- Finding: AWS validates that the Principal account exists. A non-existent example ID is rejected. This is a safety control against typo in Account ID.

### Attempt 3 - Own Account ID as Validation Substitute (Saved)
- Replaced Principal in both statements with own Account ID `961341527302` to validate JSON structure.
- Result: "Successfully edited bucket policy." Policy displayed with CrossAccountList + CrossAccountGet.
- This validates structure only. With own Account ID, the policy is same-account, not cross-account. In production, swapping the ID to the real Account B ID converts it to cross-account with no other change.

### Cleanup
- After validation, Bucket Policy was deleted (Edit -> Clear -> Save). Bucket returned to "No policy to display" - no placeholder access retained.
- Existing access via IAM Role `NexaPay-EC2-S3-Reports-ReadOnly` (from IAM Exercise 4) was not affected, as it is an identity-based IAM Policy on the Role, not a Bucket Policy. Bucket Policy was blank before this exercise and is blank after.

## 5. Key Concepts Verified

- **IAM Policy vs Bucket Policy:** IAM Policy is identity-based, attached to User / Group / Role. Bucket Policy is resource-based, attached to Bucket. Same-account EC2 -> S3 can use IAM Policy. Cross-account and public website must use Bucket Policy, as the external principal has no IAM identity in Account A.
- **Split ListBucket and GetObject:** ListBucket requires Resource = bucket ARN, GetObject requires Resource = bucket/prefix/* ARN. They must be in separate statements. `s3:prefix` condition applies to ListBucket only, with `StringLike` for wildcard support.
- **Two-Sided Trust:** Bucket Policy in Account A alone is insufficient. Account B must also have an IAM Role with a Trust Policy allowing its users to assume the role, and an IAM Policy permitting the S3 actions. Both sides must allow.
- **Principal Validation:** AWS rejects Bucket Policies with non-existent Account IDs. This prevents granting access to a mistyped account.

## 6. Cost & Cleanup

- **Cost:** $0.00
- **Cleanup:** Bucket Policy removed after validation. No cross-account access remains. No `reports/shared-audit/` objects were created. Bucket `nexapay-reports-jimbo945839` returned to prior state (no Bucket Policy, Block Public Access ON).
- **Limitation (Honest):** Full end-to-end cross-account test requires a second AWS account. Not performed. Policy syntax and save behaviour validated with own Account ID as substitute. Production deployment requires replacing the Principal ID with the real auditor Account ID and creating the corresponding Role in Account B.
- **Next:** Exercise 6 - CLI version (S3 via AWS CLI)

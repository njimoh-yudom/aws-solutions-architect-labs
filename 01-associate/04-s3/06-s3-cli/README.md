# 01-associate / 04-s3 - Exercise 6: S3 via AWS CLI (Console Exercises 1-5 Redone in CLI)

**Date:** Dec 3, 2026
**Cost:** $0.00
**Status:** Done and Tested

## 1. Business Problem

Console operations do not scale. In production, S3 configuration must be repeatable via CLI commands and scripts. This exercise redoes S3 Exercises 1-5 using AWS CLI only, on a dedicated test bucket, to prove CLI equivalence.

## 2. Solution

- Test bucket: `nexapay-cli-test-jimbo945839`
- Region: us-east-1
- Identity: `admin-jimbo` (verified via `aws sts get-caller-identity`, Account `961341527302`)
- Method: AWS CLI (`aws s3` + `aws s3api`) on Ubuntu. Long outputs used `--no-cli-pager` and `--query` + `--output text` to avoid pager and manual Version ID transcription errors.

## 3. Verification

### Part 1 - Versioning (Exercise 1 in CLI)
- `aws s3 mb s3://nexapay-cli-test-jimbo945839 --region us-east-1` -> `make_bucket`
- `aws s3api put-bucket-versioning --bucket nexapay-cli-test-jimbo945839 --versioning-configuration Status=Enabled`
- `aws s3api get-bucket-versioning` -> `Status: Enabled`
- Uploaded `cli-test.html` Version 1 + Version 2 via `aws s3 cp`
- `aws s3api list-object-versions --query Versions[].VersionId` -> 2 Version IDs, equivalent to Console Objects (2)

### Part 2 - Encryption + Block Public Access (Exercise 2 in CLI)
- `aws s3api put-bucket-encryption --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'`
- `aws s3api get-bucket-encryption` -> `SSEAlgorithm: AES256` (SSE-S3), `BlockedEncryptionTypes: SSE-C`
- `aws s3api put-public-access-block --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true`
- `aws s3api get-public-access-block` -> All 4 `true`

### Part 3 - Static Website (Exercise 3 in CLI)
- `aws s3api put-public-access-block ... BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false` -> Block Public Access OFF for public website
- `aws s3api put-bucket-website --website-configuration '{"IndexDocument":{"Suffix":"index.html"},"ErrorDocument":{"Key":"index.html"}}'`
- Created `website-policy.json` via `cat > website-policy.json <<'EOF'` (Public Read, Principal `*`, Action `s3:GetObject`, Resource `arn:aws:s3:::nexapay-cli-test-jimbo945839/*`)
- `aws s3api put-bucket-policy --policy file://website-policy.json`
- Uploaded `index.html` via `aws s3 cp`, `aws s3api get-bucket-website` -> `IndexDocument: index.html`
- Browser test: `http://nexapay-cli-test-jimbo945839.s3-website-us-east-1.amazonaws.com` -> Displayed "Hello NexaPay CLI Website"

### Part 4 - Lifecycle (Exercise 4 in CLI)
- Created `lifecycle.json` via heredoc: Rule `NexaPay-Test-Lifecycle`, Enabled, Filter Prefix `logs/`, Transitions 30 days -> `STANDARD_IA`, 60 days -> `GLACIER`, Expiration 365 days
- `aws s3api put-bucket-lifecycle-configuration --lifecycle-configuration file://lifecycle.json`
- `aws s3api get-bucket-lifecycle-configuration` -> Rule displayed with correct transitions and expiration

### Part 5 - Cross-Account (Exercise 5 in CLI)
- Created `cross-account-cli.json` via heredoc: Two statements, `CrossAccountList` (ListBucket, Resource bucket, Condition StringLike + s3:prefix) and `CrossAccountGet` (GetObject, Resource `reports/shared-audit/*`, no Condition), Principal `arn:aws:iam::961341527302:root` (own ID as validation substitute, as in Console Exercise 5)
- `aws s3api put-bucket-policy --policy file://cross-account-cli.json` (overwrites Public Read policy - bucket can hold only one Bucket Policy)
- `aws s3api get-bucket-policy` -> Displayed `CrossAccountList` + `CrossAccountGet`

## 4. Key Concepts Verified

- **CLI Equivalence:** Every Console action has a CLI equivalent. `s3api` commands expose the same API as Console. `aws s3` is high-level (cp, ls, mb, rb), `aws s3api` is low-level (put-bucket-versioning, put-bucket-encryption, put-bucket-policy).
- **Bucket Names Cannot Be Renamed:** Initial bucket created with typo `nexapay-cli-test-jimbojimbo945839` (double jimbo) could not be renamed. Required delete + recreate with correct name `nexapay-cli-test-jimbo945839`.
- **Versioned Delete Requires Version IDs:** `aws s3 rb --force` deletes current version only, not old versions or Delete Markers. Full cleanup requires listing Versions + DeleteMarkers and deleting each Version ID via `aws s3api delete-object --version-id`. Version IDs are case-sensitive (`r` vs `R` caused Invalid version id error). Copy-paste IDs, do not transcribe from screenshots.
- **Pager Behaviour:** Long `s3api` outputs open in `less` pager (shown as `:` prompt). Typing appears to do nothing while in pager. Press `q` or `Ctrl+C` to exit. Use `--no-cli-pager` and `--query` + `--output text` for short outputs.
- **Bucket Policy Single Policy:** A bucket holds only one Bucket Policy at a time. Applying Cross-Account policy overwrites Public Read website policy. Website breaks after Part 5 - expected, bucket is cleaned up after.
- **JSON Files via Heredoc:** Policy JSON created via `cat > file.json <<'EOF'` in Terminal avoids chat formatting issues (entity chips) that break copy-paste from chat.

## 5. Cost & Cleanup

- **Cost:** $0.00 - Within S3 Free Tier.
- **Cleanup:** Test bucket `nexapay-cli-test-jimbo945839` to be deleted after verification:
  - `aws s3api delete-bucket-policy`, `delete-bucket-website`, `delete-bucket-lifecycle`, `delete-bucket-encryption`
  - Delete all Versions + Delete Markers for `cli-test.html` + `index.html` via `delete-object --version-id`
  - `aws s3 rb s3://nexapay-cli-test-jimbo945839 --force`
  - Verify `aws s3 ls` shows only `nexapay-reports-jimbo945839` + `nexapay-website-jimbo945839`
  - Local files `cli-test.html`, `index.html`, `website-policy.json`, `lifecycle.json`, `cross-account-cli.json` are local test files, not in AWS. Delete locally if not needed.
- **Main Buckets Retained:** `nexapay-reports-jimbo945839` + `nexapay-website-jimbo945839` retained. Website bucket remains public for reference. To return to private: Delete Bucket Policy, re-enable Block Public Access (all 4), disable Static Website Hosting.
- **Next:** Module 05 - EC2, including EC2 Instance Connect vs SSH vs Session Manager deep-dive

## 6. Cheat-Sheet Update

- S3 commands from this exercise to be added to `my-aws-commands.txt` v2 (IAM + S3) at end of S3 module.

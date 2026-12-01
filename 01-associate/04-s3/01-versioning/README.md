# 01-associate / 04-s3 - Exercise 1: S3 Basics + Versioning

**Date:** Nov 28-29, 2026
**Cost:** $0.00
**Status:** Done and Tested

## 1. Business Problem

NexaPay required protection against accidental deletion of financial reports. Without Versioning, a delete is permanent. With Versioning, a delete is recoverable.

## 2. Solution

- Bucket: `nexapay-website-jimbo945839`
- Region: us-east-1
- Block Public Access: ON (all 4 settings enabled)
- Versioning: Enabled
- Object: `index.html`
  - Version 1: 86.0 B - Nov 29, 01:48:15 - Version ID `Q.EDHctn0YiAzZBNK...`
  - Version 2: 96.0 B - Nov 29, 01:51:30 - Version ID `YgL3gW94UAm3DGF...`

With Versioning enabled, each upload of the same key creates a new version with a unique Version ID. Both versions are retained.

## 3. Verification

### Upload Two Versions
- Uploaded `index.html` Version 1 (86 B), then uploaded same key with updated content (Version 2, 96 B).
- With Show versions OFF: Objects (1) - only latest version displayed.
- With Show versions ON: Objects (2) - Version 1 + Version 2, both retained.

### Delete Object (Soft Delete)
- With Show versions OFF, selected the object and deleted it.
- Console confirmation: "Deleting the specified objects adds delete markers to them. If you need to undo the delete action, you can delete the delete markers." Confirmation required `delete`.
- Result: "Successfully deleted objects. A delete marker was added to the current version. Previous versions are still retained."
- With Show versions OFF: Objects (0) - object appears deleted.
- With Show versions ON: Objects (3) - Delete Marker + Version 1 + Version 2.

### Restore by Deleting Delete Marker
- With Show versions ON, selected the Delete Marker and deleted it. Confirmation required `permanently delete` (deleting the marker itself is a hard delete of the marker, not the object).
- Result: Delete Marker removed. Objects (2) with Show versions ON - Version 1 + Version 2 retained. Objects (1) with Show versions OFF - `index.html` restored, Version 2 is latest.

### Delete Version vs Delete Object
- Delete a specific version: Hard delete of that version only. Console warns "can't be undone" and requires `permanently delete`. Verified by attempting this flow and cancelling before confirmation.
- Delete an object (with Show versions OFF): Soft delete. Adds a Delete Marker. Recoverable by deleting the marker. Requires `delete`.

## 4. Key Concepts Verified

- **Key / Prefix / Delimiter:** S3 is flat. The full object name is the Key (e.g. `reports/test-report.txt`). Prefix is the beginning of the key (e.g. `reports/`). Delimiter is `/`, used to group keys to simulate folder structure.
- **ListBucket vs GetObject:** ListBucket permits listing keys (requires `s3:prefix`). GetObject permits downloading object content (requires resource `reports/*`). Both are required to browse and download. List without Get allows listing only. Get without List allows download only if the exact key is known.

## 5. Cost & Cleanup

- **Cost:** $0.00 - Within S3 Free Tier.
- **Cleanup:** None. Bucket retained for Exercise 3 Static Website, with Version 1 + Version 2 of `index.html`.
- **Next:** Exercise 2 - Encryption + Block Public Access

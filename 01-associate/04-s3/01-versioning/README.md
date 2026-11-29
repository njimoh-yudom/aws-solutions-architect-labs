# 01-associate / 04-s3 - Exercise 1: S3 Basics + Versioning - Delete Is Never Permanent

**Date:** Nov 28-29, 2026
**Cost:** $0.00 (S3 Always Free - 5GB, 20k GET, 2k PUT per month)
**Status:** Done and Tested

## 1. Business Problem

NexaPay's finance team deleted `test-report.txt` by mistake last week. Without Versioning, delete = gone forever. With Versioning, delete = hidden with a Delete Marker, and you can restore it in 10 seconds.

Scenario: Create a new bucket for NexaPay's website, enable Versioning, upload 2 versions of the same file, delete the file (soft delete), then restore it by deleting the Delete Marker.

## 2. Solution / Architecture

- Bucket: `nexapay-website-jimbo945839` (different from `nexapay-reports-jimbo945839`, so we do not break reports)
- Region: us-east-1
- Block Public Access: ON (all 4 boxes CHECKED = Locked = Safe). Checked = ON = Locked. Unchecked = OFF = Unlocked.
- Versioning: ENABLED (Disable / Enable - selected Enable)
- File: `index.html`
  - Version 1: `<h1>Hello NexaPay - Version 1</h1>` - 86.0 B - Nov 29, 01:48:15 - Version ID Q.EDHctn0YiAzZBNK...
  - Version 2: `<h1>Hello NexaPay - Version 2</h1>` - 96.0 B - Nov 29, 01:51:30 - Version ID YgL3gW94UAm3DGF...

## 3. What Is Versioning? (Key SAA Concept)

S3 is flat, no real folders. Just a long list of file names (Keys). `reports/` is just part of the file name (Prefix). `/` is the Delimiter that lets AWS pretend there are folders.

Without Versioning: Upload same file name twice = second overwrites first, first is gone forever. Delete = gone forever.

With Versioning: Every upload creates a new Version with a unique Version ID. Delete does NOT delete versions, it adds a Delete Marker on top. File looks gone when Show versions is OFF, but all versions are still there when Show versions is ON. Delete the Delete Marker = file comes back.

## 4. Verification / Testing (Proof It Works)

### Test 1: Upload 2 Versions
- Uploaded `index.html` Version 1 (86 B), then uploaded same name with Version 2 content (96 B).
- With Show versions OFF: Objects (1) - Only latest shown.
- With Show versions ON: Objects (2) - 2 rows, Version 1 + Version 2, both kept.

### Test 2: Delete a VERSION vs Delete an OBJECT (Important Difference)
- First attempt: Selected specific Version (Version ID YgL...) -> Delete page said "Deleting the specified objects can't be undone" and asked for `permanently delete`. This is HARD DELETE of one version. Cancelled - not what we wanted.
- Correct test: Turned Show versions OFF, selected the OBJECT (1 row), clicked Delete. Delete page said "Deleting the specified objects adds delete markers to them. If you need to undo the delete action, you can delete the delete markers." and asked for `delete` (not `permanently delete`). This is SOFT DELETE.
- Result after soft delete: Green banner "Successfully deleted objects. A delete marker was added to the current version. Previous versions are still retained." Objects (0) when Show versions OFF - looks gone. Objects (3) when Show versions ON - Delete Marker + Version 1 + Version 2.

### Test 3: Restore by Deleting Delete Marker
- With Show versions ON, selected Delete Marker, clicked Delete, typed `permanently delete` (deleting a Delete Marker is hard delete of the marker itself, not the file).
- Result: Delete Marker gone. Objects (2) with Show versions ON - Version 1 + Version 2 back. Objects (1) with Show versions OFF - File back, Version 2 is Latest again.

## 5. Lessons Learned

1.  **Block Public Access ON = Checked.** Checked = Locked = ON = Safe. Unchecked = Unlocked = OFF = Public can get in. Leave all 4 boxes CHECKED for private buckets. Only uncheck (with Bucket Policy) for Static Website in Exercise 3.
2.  **Delete a VERSION vs Delete an OBJECT:** Delete a VERSION = Hard delete, permanently deletes that one version, cannot be undone, asks for `permanently delete`. Delete an OBJECT (with versions OFF) = Soft delete, adds Delete Marker, can be undone by deleting Delete Marker, asks for `delete`. Always check if Show versions is ON or OFF before you delete, to know which one you are deleting.
3.  **Show Versions Toggle:** OFF = See only latest version (1 row per file). ON = See all versions + Delete Markers (multiple rows per file). Use OFF for normal work, ON for audit/restore.
4.  **Prefix, Delimiter, Key:** S3 file full name = Key (e.g. `reports/test-report.txt`). Prefix = Beginning of name (e.g. `reports/`). Delimiter = `/` (forward slash) - character that separates folder levels and lets AWS pretend flat list is folders. In ListBucket policy, `s3:prefix: ["", "reports/", "reports/*"]` = Allow listing bucket root, reports/ folder, everything deeper.
5.  **ListBucket vs GetObject:** ListBucket = See the list (needs s3:prefix). GetObject = Download the file (needs Resource reports/*). Need both to browse + download. List without Get = Can see, cannot download. Get without List = Can download if you know exact name, cannot browse.

## 6. Cost & Cleanup

- **Cost:** $0.00 - S3 Always Free. Bucket kept for Exercise 3 Static Website (will reuse same bucket).
- **Cleanup:** Nothing to delete. Bucket `nexapay-website-jimbo945839` kept with 2 versions of `index.html` (Version 1 + Version 2). Will reuse for Static Website in Exercise 3.
- **Next:** Exercise 2 - Encryption + Block Public Access, Exercise 3 - Static Website, Exercise 4 - Lifecycle, Exercise 5 - Cross-Account, Exercise 6 - CLI version

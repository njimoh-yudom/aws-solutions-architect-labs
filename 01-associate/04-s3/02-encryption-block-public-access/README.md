# 01-associate / 04-s3 - Exercise 2: Encryption + Block Public Access - Safe by Default

**Date:** Nov 30, 2026
**Cost:** $0.00 (S3 Always Free)
**Status:** Done and Tested

## 1. Business Problem

NexaPay reports bucket holds financial reports. Two risks:
1. If someone steals the hard drive from AWS data center, can they read reports? -> Encryption
2. If bucket is accidentally made public, can anyone on internet download them? -> Block Public Access

Scenario: Use same bucket nexapay-website-jimbo945839. Confirm Default encryption is SSE-S3. Confirm Block Public Access is ON with all 4 settings ON. Prove private bucket returns Access Denied to stranger.

## 2. Solution / Architecture

- Bucket: `nexapay-website-jimbo945839`
- Region: us-east-1
- Default encryption: Server-side encryption with Amazon S3 managed keys (SSE-S3) - Saved
- Bucket Key: Enable
- Blocked encryption types: SSE-C checked (blocked)
- Block Public Access: Block all public access = On, all 4 Individual settings = On (Checked = ON = Locked)
- Bucket policy: No policy to display

## 3. What Is Encryption? Dummy-Simple

Think of S3 like a hotel safe:
- Before 2023: You had to remember to lock safe. If forgot, files sat in drawer unlocked.
- After 2023: AWS locks safe automatically every time. You cannot leave it unlocked even if you try. Only choice is: Who holds the key?

Since January 2023, EVERY new object uploaded to S3 is encrypted with SSE-S3 by default, even if you never touched Default encryption page. Version 1 + Version 2 of index.html were encrypted the moment they were uploaded.

Choices on Edit page are not whether to encrypt, but whose key to use:
- SSE-S3 (what we have): AWS holds key. AWS locks/unlocks when you download. You never see key. Free, automatic. Perfect for website files.
- SSE-KMS: You hold key in KMS. You can say Only alice-dev can use this key, see in CloudTrail alice-dev decrypted file X at 10:02, disable key to instantly make all files unreadable. Costs $1/month per key + per-request. Use for NexaPay reports with customer payment data in production, where need audit + control.
- DSSE-KMS: Double encryption. Two layers KMS. For banks / hospitals with very strict compliance. Costs more.
- Bucket Key Enable: If later switch to SSE-KMS, AWS reuses same Bucket Key instead of calling KMS for every file, so you pay less. For SSE-S3 does not change anything, but leave on Enable - best practice default.
- Blocked SSE-C: Block people from uploading files encrypted with their own key (Customer-Provided Key). If someone uploads with SSE-C and loses key, no one can ever read file again. So we block it.

Two things NOT automatic:
1. Old files from before Jan 2023: AWS did NOT go back and re-encrypt them. They stay unencrypted until you re-upload / copy them. Not our case - bucket from 2026, all files encrypted.
2. Encryption in transit (on the road): SSE-S3 encrypts file at rest (sitting on AWS disk). It does NOT encrypt while travelling from laptop to AWS. That is different protection: HTTPS / TLS. When you use AWS Console or aws s3 cp with HTTPS, that part is encrypted on road. If someone used plain HTTP (without S), file could be seen on road even though encrypted on disk.

## 4. What Is Block Public Access? Dummy-Simple

Think of 2 doors to bucket:
- ACLs (old way, per-file): Make this one file public - Settings 1 + 2 block that.
- Bucket Policy (new way, whole bucket): Make whole bucket public - Settings 3 + 4 block that.
- New vs Any = Block new mistakes + Block old mistakes that already exist.

With all 4 ON, even if you try to make it public by mistake, AWS says No.

Individual settings verified ON:
1. Block public access to buckets and objects granted through new access control lists (ACLs) - On / Checked
2. Block public access to buckets and objects granted through any access control lists (ACLs) - On / Checked
3. Block public access to buckets and objects granted through new public bucket or access point policies - On / Checked
4. Block public access to buckets and objects granted through any public bucket or access point policies - On / Checked

Checked = ON = Locked. Unchecked = OFF = Unlocked. Leave all 4 CHECKED for private buckets. Only uncheck (with Bucket Policy) for Static Website in Exercise 3.

## 5. Verification / Testing (Proof It Works)

### Test 1: Default Encryption
- Went to S3 -> nexapay-website-jimbo945839 -> Properties -> Default encryption -> Edit
- Confirmed SSE-S3 selected, Bucket Key Enable, Blocked SSE-C checked
- Clicked Save changes -> Properties now shows Default encryption SSE-S3 / Enabled

### Test 2: Block Public Access
- Went to Permissions -> Block Public Access -> Expanded Individual Block Public Access settings
- All 4 = On / Checked
- Blue banner: Public access is blocked because Block Public Access settings are turned on for this bucket

### Test 3: Stranger Test - Access Denied
- Went to Objects -> Clicked index.html -> Copied Object URL: https://nexapay-website-jimbo945839.s3.us-east-1.amazonaws.com/index.html
- Opened URL in Private / Incognito window (Not signed in = stranger on internet)
- Result:
  <Error><Code>AccessDenied</Code><Message>Access Denied</Message></Error>
- Access Denied = SAFE = Block Public Access working. If it had shown Hello NexaPay - Version 2, bucket would be public and anyone could read NexaPay files = FAIL.

## 6. Lessons Learned

1.  **All new S3 objects are encrypted by default since Jan 2023.** Default encryption page chooses whose key, not whether to encrypt.
2.  **SSE-S3 vs SSE-KMS:** SSE-S3 = AWS holds key, free, enough for website. SSE-KMS = You hold key, auditable, controllable, $1/month, better for reports with payment data.
3.  **Checked = Locked.** In Block Public Access, Checked = ON = Locked = Safe. Unchecked = OFF = Unlocked = Public can get in.
4.  **Access Denied is Good for Private Bucket.** For private bucket, Access Denied in Private window = Success. For Static Website in Exercise 3, we will intentionally open bucket and expect Hello NexaPay to show.
5.  **Objects tab is Inside Bucket, Not in Buckets List.** Buckets list shows all buckets. Must click bucket name nexapay-website-jimbo945839 to see tabs Objects | Properties | Permissions | Metrics | Management | Access Points.

## 7. Cost & Cleanup

- **Cost:** $0.00 - S3 Always Free.
- **Cleanup:** Nothing to delete. Bucket kept for Exercise 3 Static Website (will reuse same bucket, will intentionally turn OFF Block Public Access + add Bucket Policy to make it public).
- **Next:** Exercise 3 - Static Website, Exercise 4 - Lifecycle + Storage Classes, Exercise 5 - Cross-Account, Exercise 6 - CLI version

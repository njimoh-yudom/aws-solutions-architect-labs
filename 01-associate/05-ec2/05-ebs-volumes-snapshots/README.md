# 01-associate / 05-ec2 - Exercise 5: EBS Volumes + Snapshots (Data Survives Detach)

**Date:** Dec 11, 2026
**Cost:** $0.00 (t3.micro Free Tier, volumes + snapshot deleted same day)
**Status:** Done and Tested

## 1. Business Problem

Root volume holds OS. If data is only on root volume, EC2 death = data loss. If database grows, need to add / resize data volume without launching new EC2. Before risky DB upgrade, need backup that can restore in 1 minute. Admin must know Attach / Format / Mount / Snapshot / Detach / Delete / Restore, and that EBS must be in same AZ as EC2.

## 2. Solution

- Instance: `nexapay-ex5-ebs-test` (i-0b86be0e18eff5dd8), Amazon Linux 2023, t3.micro, Subnet us-east-1a, Public IP 184.193.40.188, Private IP 172.31.8.38, Key `nexapay-ex4-ssh-key`, SG `nexapay-ex4-ssh-sg`, Role `NexaPay-EC2-S3-Reports-ReadOnly`
- Original Data Volume: `vol-0433e0bdc9a5d1b84`, 5 GiB gp3, AZ us-east-1a, Name `nexapay-ex5-data-volume`, Device /dev/sdf (Linux nvme1n1)
- Snapshot: `snap-00485253e908d64c8`, Description `nexapay-ex5-data-backup - hello.txt`, Full size 68.5 MiB (only used space, not full 5 GiB), Status Completed
- Restored Volume: `vol-0ab709528d610589f`, 5 GiB gp3, AZ us-east-1a, Name `nexapay-ex5-restored-volume`, Created from Snapshot, Different ID from original, Same data

## 3. Verification

### Create + Attach + Format + Mount + Write
- Volumes: 2 volumes seen: vol-090357... 8 GiB In-use (root) + vol-0433... 5 GiB Available (new). Attached via Actions > Attach volume > Instance nexapay-ex5-ebs-test > /dev/sdf. Result: State In-use, Attached resources i-0b86be0e18eff5dd8 (label is "Attached resources", not "Attached to").
- SSH issue fixed by user: First SSH timed out `Connection timed out` port 22. Cause: Laptop IP changed 154.72.171.35 (Ex 4) -> 154.72.169.239 (Ex 5), SG still had old IP. Also earlier restore to My IP from 1.2.3.4/32 had not saved. Fix: `curl -s ifconfig.me` showed new IP, SG updated to My IP 154.72.169.239, SSH succeeded. Lesson: "SSH worked yesterday, fails today" = IP changed.
- `lsblk` showed `nvme0n1` 8G (root, /) + `nvme1n1` 5G (new, no mountpoint). Note: Nitro instances use NVMe names nvme0n1/nvme1n1, not xvda/xvdf. Console says /dev/sdf, Linux says /dev/nvme1n1 - same disk.
- `sudo mkfs -t xfs /dev/nvme1n1` - mkfs = Make FileSystem, -t xfs = Type XFS, sudo = Admin. Output meta-data/data/naming/log + prompt back = formatted. First attempt froze Terminal (SSH hang), new Terminal + re-run succeeded.
- `sudo mkdir /data` + `sudo mount /dev/nvme1n1 /data` - mkdir = Make Directory, mount = Attach disk to folder. `lsblk` after: nvme1n1 MOUNTPOINTS /data.
- `echo "Hello NexaPay EBS - Exercise 5 - Data survives detach" | sudo tee /data/hello.txt` + `cat /data/hello.txt` - echo = Print, | = Pipe (feed left output to right), tee = Write to file + show, cat = Show file. Result: Two identical lines (tee + cat) = file on 5G disk.

### Snapshot + Detach + Delete + Restore
- `sudo umount /data` - umount (not unmount) = Detach disk from folder, like Eject USB. Unix drops n, mount/umount pair. Then `exit` to laptop.
- Snapshot: Volumes > vol-0433... > Create snapshot > Description nexapay-ex5-data-backup - hello.txt > Snapshots Completed. Snapshot ID snap-00485253e908d64c8.
- Detach + Delete: Volumes > vol-0433... > Detach volume > Available > Delete volume > Gone. Volumes left (1) only 8 GiB root. Only copy of hello.txt left in Snapshot.
- Restore: Snapshots > snap-004852... > Create volume from snapshot > gp3 5 GiB AZ us-east-1a Name nexapay-ex5-restored-volume > vol-0ab709528d610589f Available. Attach to nexapay-ex5-ebs-test /dev/sdf > In-use.
- Prove: SSH again, `lsblk` shows nvme1n1 5G, `sudo mount /dev/nvme1n1 /data` (NO mkfs - restored volume already has filesystem + file, mkfs would erase it), `cat /data/hello.txt` shows same line again. Proof: Data survives detach + delete via Snapshot.

## 4. Key Concepts Verified

- **EBS AZ Rule:** Volume and EC2 must be in same AZ (us-east-1a). To move to another AZ: Snapshot > Create volume in other AZ. Exam: Volume in 1a + EC2 in 1b cannot attach.
- **EBS vs Root:** Root = OS, Data volume = Separate hard drive. Data volume can be detached from dead EC2 and attached to new EC2, data follows drive, not EC2.
- **Snapshot Cost:** Snapshot stores only used space (68.5 MiB for 5 GiB volume with 1 small file), $0.05/GB/month, cheap. AMI = Photo of whole EC2, Snapshot = Photo of one volume.
- **Format vs Mount:** mkfs = Draw filing system on blank disk (once). mount = Attach formatted disk to folder (every boot, or manually). Restored volume needs mount only, not mkfs.
- **umount before Detach:** Must umount in OS before Detach in Console, else risk corruption (like pulling USB without Eject).
- **Commands:** lsblk = List Block devices (disks), mkfs = Make FileSystem, mkdir = Make Directory, mount/umount, tee = Write + show, cat = Show file, curl -s ifconfig.me = Show my current Public IP (curl = Fetch from internet, -s = Silent, ifconfig.me = Site that returns your IP).

## 5. Cost & Cleanup

- **Cost:** $0.00 - t3.micro Free Tier, 5 GiB gp3 + 68.5 MiB snapshot deleted same day.
- **Cleanup:** `sudo umount /data` + `exit`, Detached + Deleted restored volume vol-0ab709..., Deleted snapshot snap-004852..., Terminated nexapay-ex5-ebs-test. Verified: 0 EC2 Running, 0 extra Volumes, 0 Snapshots for Ex 5. Key Pair nexapay-ex4-ssh-key + SG nexapay-ex4-ssh-sg retained for next exercises, to be deleted at end of EC2 module.
- **Next:** Exercise 7 - Elastic IP + Placement (Stable Public IP across Stop/Start) + Exercise 8 - EC2 via CLI

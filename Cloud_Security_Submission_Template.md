# Cloud Security: Lab 3 & 4 Submission

### 1. In-Class Lab 3 Evidence (EC2 & Security Group)

*(PASTE SCREENSHOT HERE: AWS Console showing `fecs329-week2-web` EC2 instance in the "Running" state)*

*(PASTE SCREENSHOT HERE: Security Group inbound rules showing SSH (Port 22) restricted to your specific IP address `MyIP/32`)*

*(PASTE SCREENSHOT HERE: Your web browser showing the successful output when visiting `http://<EC2-Public-IP>`)*

---

### 2. At-Home Lab 4 Evidence (S3 Secure Bucket & Versioning)

*(PASTE SCREENSHOT HERE: S3 console showing Block Public Access = ON, Object Ownership = ACLs Disabled, Default Encryption = SSE-S3 or AWS KMS, and Bucket Versioning = Enabled)*

*(PASTE SCREENSHOT HERE: S3 console showing two different object versions listed for the `notes.txt` file)*

---

### 3. Predict-Then-Verify Access Test Evidence

*(PASTE SCREENSHOT HERE: Incognito browser showing the `AccessDenied` XML response when trying to load the unauthenticated S3 object URL)*

**Applied Bucket Policy (Deny-Non-TLS):**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceTLSv12orHigher",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::<YOUR-BUCKET-NAME>",
        "arn:aws:s3:::<YOUR-BUCKET-NAME>/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```
*(Make sure to replace `<YOUR-BUCKET-NAME>` in the JSON above with your actual bucket name!)*

---

### 4. Encrypted EBS Mount & Filesystem Verification

*(PASTE SCREENSHOT HERE: Terminal log output showing the following commands and their results)*
* `lsblk` (Showing the new attached volume)
* `sudo mkfs -t xfs /dev/xvdf` (or nvme1n1 - showing the filesystem formatting)
* `sudo mount /dev/xvdf /mnt/fecs329-ebs` (showing the mount command)
* `echo "Test" | sudo tee /mnt/fecs329-ebs/test.txt` (or similar command proving you wrote to the file)

---

### 5. Teardown Confirmation

*(PASTE SCREENSHOT HERE: EC2 Console showing 0 active (Running) instances)*

*(PASTE SCREENSHOT HERE: EC2 Volumes Console showing 0 unattached EBS volumes)*

*(PASTE SCREENSHOT HERE: S3 Console showing 0 leftover S3 buckets)*

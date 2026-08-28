# Week 3 Submission: Two-Tier VPC and Private Database

### 1. Header
* **Region:** ap-southeast-1
* **Availability Zones:** ap-southeast-1a and ap-southeast-1b (Replace with yours)
* **Date Built:** August 20, 2026

---

### 2. Address Plan
AWS reserves 5 addresses per subnet, leaving 251 usable addresses for a /24 subnet.

| Subnet Name | Availability Zone | IPv4 CIDR | Start IP - End IP | Usable IPs |
| :--- | :--- | :--- | :--- | :--- |
| `fecs329-public-subnet-1` | First AZ | `10.0.1.0/24` | 10.0.1.0 - 10.0.1.255 | 251 |
| `fecs329-private-subnet-1`| First AZ | `10.0.2.0/24` | 10.0.2.0 - 10.0.2.255 | 251 |
| `fecs329-private-subnet-2`| Second AZ | `10.0.3.0/24` | 10.0.3.0 - 10.0.3.255 | 251 |

**Routing Rules:**
* **Public Subnet:** A subnet is public when its route table sends internet-bound traffic (`0.0.0.0/0`) to an Internet Gateway (`igw-...`).
* **Private Subnet:** A subnet is private when its route table has no such internet gateway route. It only retains the local route (`10.0.0.0/16 -> local`), meaning traffic cannot flow directly to or from the internet.

---

### 3. Network Evidence
*(PASTE SCREENSHOT HERE: Route table `fecs329-public-rt` showing the 0.0.0.0/0 route and subnet associations. Remember to redact/blur your Account ID and VPC ID!)*

*(PASTE SCREENSHOT HERE: Route table `fecs329-private-rt` showing the local route only and subnet associations)*

---

### 4. Tier Boundary Configuration
*(PASTE SCREENSHOT HERE: The inbound rules tab of `fecs329-db-sg` showing the source is a security group, not an IP address)*

*(PASTE SCREENSHOT HERE: The RDS Database Connectivity tab showing "Public accessibility: No")*

---

### 5. Service Running
*(PASTE SCREENSHOT HERE: Your web browser showing the successful JSON response for `/health`)*

---

### 6. Private Path Confirmed
*(PASTE SCREENSHOT HERE: Your web browser showing the successful JSON response for `/db-check`)*

**Private Address Confirmation:** 
The `resolved_address` returned by the `/db-check` endpoint is `10.0.2.91` (Replace with your exact IP). This falls inside my `fecs329-private-subnet-1` CIDR range (`10.0.2.0/24`). This proves the database is private because its endpoint resolves to an internal VPC address, making it impossible to route to from the public internet.

---

### 7. Boundary Test and Diagnosis
*(PASTE SCREENSHOT HERE: The web browser showing the "connected: false" timeout error for `/db-check` AFTER you broke the security group)*

**Troubleshooting Record:**
* **Symptom:** The `/health` endpoint answers successfully, but the `/db-check` endpoint returns `"connected": false` and a timeout error.
* **First failing check:** Step 4: Does the database security group allow 3306 from this exact source?
* **Single change made:** I re-attached `fecs329-web-sg` to the EC2 instance (and removed the dummy group).
* **Retest Result:** After restoring the security group, `/db-check` successfully reconnected to the database.

**Why Security Group Referencing is Stronger than IP rules:**
Referencing `fecs329-web-sg` as the source in the database security group is stronger than simply allowing the `10.0.1.0/24` IP range for two reasons. First, only instances specifically carrying that security group can connect; a compromised non-web instance in the same subnet is still blocked. Second, the rule automatically survives if instances are replaced or given new IP addresses, as the trust is bound to the logical group rather than static IPs.

---

### 8. Teardown and Disclosure

**Clean-State Statement:**
I confirm that the EC2 instance, database, subnet group, security groups, and custom VPC I created for Week 3 have been deleted. No resources I created for this lab remain in the assigned Region.

**AI-Use Disclosure:**
AI assistance used: Google Gemini. I can explain the submitted work.

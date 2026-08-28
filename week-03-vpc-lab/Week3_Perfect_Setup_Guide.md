# Week 3: Perfect Lab Setup Guide

If you ever need to do this lab again, follow this exact guide from top to bottom. It avoids all the errors we ran into today!

### Part 1: Build the VPC & Subnets
1. Open the **VPC Console**. Click **Create VPC**, then choose **VPC only**.
   * **Name tag:** `fecs329-week3-vpc`
   * **IPv4 CIDR block:** `10.0.0.0/16`
   * Click **Create VPC**.
2. Go to **Subnets** > **Create subnet**. Select your `fecs329-week3-vpc`. Click "Add new subnet" twice so you can make all three at once:
   * **Subnet 1:** Name `fecs329-public-subnet-1`, AZ `ap-southeast-1a`, CIDR `10.0.1.0/24`
   * **Subnet 2:** Name `fecs329-private-subnet-1`, AZ `ap-southeast-1a`, CIDR `10.0.2.0/24`
   * **Subnet 3:** Name `fecs329-private-subnet-2`, AZ `ap-southeast-1b`, CIDR `10.0.3.0/24` *(Note: Must be a different AZ than subnet 2!)*
   * Click **Create subnets**.
3. Select `fecs329-public-subnet-1`, choose **Actions > Edit subnet settings**, check **Enable auto-assign public IPv4 address**, and save.

### Part 2: Routing
1. Go to **Internet gateways** > **Create internet gateway**. Name it `fecs329-week3-igw`. Create it.
2. Select it, choose **Actions > Attach to VPC**, and attach it to your VPC.
3. Go to **Route tables** > **Create route table**. Name it `fecs329-public-rt`, select your VPC, and create it.
4. **Link to Internet:** Open its **Routes** tab, click **Edit routes > Add route**. Destination: `0.0.0.0/0`, Target: `Internet Gateway`. Save.
5. **Link to Subnet:** Open its **Subnet associations** tab, click **Edit**, select **only** `fecs329-public-subnet-1`, and save.
   * *[📸 TAKE SCREENSHOT 1 HERE]*
6. Create another Route Table named `fecs329-private-rt` in your VPC.
7. Open its **Subnet associations** tab and attach **both private subnets**. (Do NOT add an internet route to this one!).
   * *[📸 TAKE SCREENSHOT 2 HERE]*

### Part 3: Security Groups
1. Go to **Security groups** > **Create security group**.
   * **Name:** `fecs329-web-sg` | **VPC:** `fecs329-week3-vpc`
   * **Inbound rules:** Type `Custom TCP`, Port `8000`, Source `Anywhere-IPv4` (`0.0.0.0/0`). Create it.
2. Create a second security group.
   * **Name:** `fecs329-db-sg` | **VPC:** `fecs329-week3-vpc`
   * **Inbound rules:** Type `MySQL/Aurora (3306)`. For the Source, select `fecs329-web-sg`. Create it.
   * *[📸 TAKE SCREENSHOT 3 HERE]*

### Part 4: Create the Database
1. Go to **RDS Console** > **Subnet groups** > **Create DB subnet group**.
   * **Name:** `fecs329-db-subnet-group` | **VPC:** `fecs329-week3-vpc`
   * Select both Availability Zones, and select **only your two private subnets**. Create it.
2. Go to **Databases** > **Create database**.
   * Select **Standard create / Full configuration**, **MySQL**, and **Free tier / Sandbox**.
   * **DB instance identifier:** `fecs329-db-instance`
   * **Master password:** Set a strong password and write it down!
   * **Instance config:** `db.t3.micro` or `db.t4g.micro`. **Storage:** `20 GiB gp2/gp3`, uncheck storage autoscaling.
   * **Connectivity:** Select your VPC, select your subnet group.
   * **Public access: No**.
   * **Security group:** choose `fecs329-db-sg` (remove the default one).
   * **Additional configuration (at very bottom):** Set Initial database name to `fecs329`.
3. Click **Create database**. Wait 10 minutes for it to become "Available", then copy its **Endpoint**.
   * *[📸 TAKE SCREENSHOT 4 HERE]*

### Part 5: Deploy the Service
1. Go to **EC2** > **Launch instances**. Name: `fecs329-web-server`. OS: **Amazon Linux 2023**.
2. **Key pair:** Select **Proceed without a key pair**.
3. **Network settings (Click Edit!):** 
   * Select `fecs329-week3-vpc`
   * Select `fecs329-public-subnet-1`
   * Select existing security group: `fecs329-web-sg`.
4. Open **Advanced details**, scroll to **User data**, and paste this script (replace endpoint and password!):
```bash
#!/bin/bash
set -euo pipefail
ARCHIVE_URL="https://drive.usercontent.google.com/download?id=1Dpht2HHP9oYS0At9vgX-ln-55W-ZJ_f9&export=download"
DB_HOST="<YOUR_DATABASE_ENDPOINT>"
DB_PASSWORD="<YOUR_DATABASE_MASTER_PASSWORD>"
cd /tmp
curl -fsSL "${ARCHIVE_URL}" -o fecs329-week3-app.tar.gz
tar -xzf fecs329-week3-app.tar.gz
cd fecs329-week3-app
sed -i "s|^DB_HOST=.*|DB_HOST=${DB_HOST}|" .env
sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=${DB_PASSWORD}|" .env
./install.sh
```
5. Click **Launch Instance**. Wait exactly 2 minutes.

### Part 6: Test and Break the Boundary
1. Open your browser to `http://<EC2-PUBLIC-IP>:8000/health`. 
   * *[📸 TAKE SCREENSHOT 5 HERE]*
2. Go to `http://<EC2-PUBLIC-IP>:8000/db-check`. 
   * *[📸 TAKE SCREENSHOT 6 HERE]*
3. **Break it:** Go to your EC2 instance > Actions > Security > Change security groups. Remove `fecs329-web-sg` and attach any other dummy group.
4. Refresh the `/db-check` page. It will time out! 
   * *[📸 TAKE SCREENSHOT 7 HERE]*
5. Put `fecs329-web-sg` back on to fix it.

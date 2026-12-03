# AWS Implementation Proof & Evidence Ledger

**Project Title:** Connecting Two Amazon Virtual Private Clouds Using VPC Peering  
**AWS Account ID:** `349319989962`  
**AWS Region:** Asia Pacific (Sydney) — `ap-southeast-2` (Availability Zone: `ap-southeast-2a`)  
**AMI Used:** `ami-00661ea457b6438b0` (Amazon Linux 2023 x86_64)  
**Instance Type:** `t3.micro`  
**Key Pair:** `vpc-peering-key`  

---

## 1. Existing `screenshots/` Folder Inspection

- **Folder Checked:** `screenshots/`
- **Current Contents:** `README.md` only (`0` `.png` / `.jpg` image files saved in this folder at the time of inspection).
- **Terraform State Inspection:**
  - `terraform/terraform.tfstate` currently shows `serial: 68`, `"resources": []`, `"outputs": {}` — confirming `terraform destroy` was executed and all `22` Terraform-managed AWS resources have already been cleaned up.
  - `terraform/terraform.tfstate.backup` (`serial: 43`) and prior live CLI/script logs preserve the exact AWS resource IDs, private/public IP addresses, and live SSH/ping outputs recorded during deployment.

> **Evidence Integrity Note:** No fake screenshots or fabricated outputs are included. Every item whose `.png` screenshot file is not yet saved inside `screenshots/` is marked **`PENDING`** below, along with exact instructions to capture it. *(Note: Since `terraform.tfstate` shows the lab has already been destroyed, if you have not already saved AWS Console screenshots elsewhere on your computer, you will need to re-run `terraform apply` briefly from `terraform/`, capture the missing Console/PowerShell screenshots, and run `terraform destroy` immediately afterward.)*

---

## 2. AWS Infrastructure Implementation Proof

| Screenshot Name | What the Screenshot Demonstrates | AWS Resource / Instance Involved | Test Purpose | Actual Result (Observed in Session) | Status |
|---|---|---|---|---|---|
| `01_vpc_a_configuration.png` | **VPC A** details, CIDR `10.10.0.0/16`, DNS support/hostnames enabled, state `available` | `ewb-vpc-a` (`vpc-0925d4f3a79c7f24e`) | Verify isolated VPC A creation with workbook CIDR `10.10.0.0/16` | Verified in Terraform output & state: `vpc-0925d4f3a79c7f24e`, `10.10.0.0/16`, `enable_dns_support=true`, `enable_dns_hostnames=true`. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `02_vpc_b_configuration.png` | **VPC B** details, CIDR `10.20.0.0/16`, no Internet Gateway attached | `ewb-vpc-b` (`vpc-03b49f8245c9b6f27`) | Verify isolated VPC B creation with non-overlapping CIDR `10.20.0.0/16` and no IGW | Verified in Terraform output & state: `vpc-03b49f8245c9b6f27`, `10.20.0.0/16`. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `03_public_and_private_subnets.png` | All 3 subnets with exact CIDRs, AZ `ap-southeast-2a`, and public IP auto-assign settings | `ewb-public-subnet-a` (`subnet-082aad0ff04e01831`, `10.10.1.0/24`)<br>`ewb-private-subnet-a` (`subnet-051f425f83feb1943`, `10.10.2.0/24`)<br>`ewb-private-subnet-b` (`subnet-05225550a1bbaeec3`, `10.20.1.0/24`) | Verify public/private subnet segmentation across VPC A and VPC B | Verified in Terraform output & state: `map_public_ip_on_launch=true` on Public Subnet A only; `false` on both private subnets. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `04_internet_gateway.png` | Internet Gateway attached exclusively to **VPC A** (`ewb-vpc-a`) | `ewb-vpc-a-igw` (`igw-0f1dcc48904aa912f`) | Confirm internet ingress/egress exists only for VPC A and not VPC B | Verified in Terraform output & state: `igw-0f1dcc48904aa912f` attached to `vpc-0925d4f3a79c7f24e`. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `05_route_tables_and_associations.png` | All 3 route tables, route entries (`0.0.0.0/0 -> igw`, `10.20.0.0/16 -> pcx`, `10.10.0.0/16 -> pcx`), and explicit subnet associations | `ewb-public-rt-a` (`rtb-0837a3198f2d310e5`, assoc `rtbassoc-0b5b0c6059a6399de`, peering route `r-rtb-0837a3198f2d310e5662290444`)<br>`ewb-private-rt-a` (`rtb-0ed65cf4c25da3a33`, assoc `rtbassoc-0c6e7653df54af8cd`, peering route `r-rtb-0ed65cf4c25da3a33662290444`)<br>`ewb-private-rt-b` (`rtb-0dc62c4018eb01bcc`, assoc `rtbassoc-0abe9c058b97fcaa0`, peering route `r-rtb-0dc62c4018eb01bcc519371977`) | Confirm internet access only in Public Subnet A and bidirectional VPC Peering routing across all 3 subnets | Verified in Terraform plan/refresh output & state. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `06_ec2_instances_bastion_app_a_app_b.png` | EC2 Instances table showing all 3 `t3.micro` instances running with exact static private IPs and no public IPs on App-A / App-B | `ewb-bastion-host` (`i-0d0b9fcdc0e03714f`, Private `10.10.1.10`, Public `32.236.240.169`, `eni-0ca0d61ccf664937a`)<br>`ewb-app-a` (`i-09c7701f2f427600a`, Private `10.10.2.10`, Public: none, `eni-07733be97e25e0f17`)<br>`ewb-app-b` (`i-04cd35c6737d771aa`, Private `10.20.1.10`, Public: none, `eni-0284a2852bf21d87d`) | Verify exact private IPs and private-only exposure for App-A and App-B | Verified in `terraform output`, `terraform.tfstate.backup`, and live SSH checks. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `07_active_vpc_peering_connection.png` | VPC Peering Connection showing Requester `vpc-0925d4f3a79c7f24e`, Accepter `vpc-03b49f8245c9b6f27`, status `Active` | `ewb-vpc-a-to-vpc-b-peering` (`pcx-0dbf5a2aa479aa2df`) | Confirm active private Layer-3 peering link between VPC A and VPC B | Verified in `terraform output`: `vpc_peering_connection_id = "pcx-0dbf5a2aa479aa2df"`, `vpc_peering_status = "active"`. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |
| `08_security_groups_inbound_rules.png` | Security Group inbound rules enforcing least-privilege `/32` access | `ewb-bastion-sg` (`sg-0f360bf4c55fd39b5`: TCP `22` from student `/32` IP only)<br>`ewb-app-a-sg` (`sg-0547180e79016e5c1`: TCP `22` from `10.10.1.10/32`, ICMP Type `8` from `10.20.1.10/32`)<br>`ewb-app-b-sg` (`sg-0f7696834af9bde1e`: TCP `22` from `10.10.1.10/32`, ICMP Type `8` from `10.10.2.10/32`) | Verify SSH restricted to Bastion/student `/32` and ICMP restricted strictly between App-A and App-B | Verified in Terraform plan/state and live tests. **Image file missing in `screenshots/`.** | **PENDING** *(Infra verified PASS; screenshot not yet saved)* |

---

## 3. Connectivity Testing Proof

| Screenshot Name | What the Screenshot Demonstrates | AWS Resource / Instance Involved | Test Purpose | Actual Result (Observed in Session) | Status |
|---|---|---|---|---|---|
| `09_test_bastion_and_app_a_ssh.png` | PowerShell SSH login to Bastion and ProxyJump SSH login to App-A without copying `.pem` to Bastion | `ewb-bastion-host` (`i-0d0b9fcdc0e03714f`, `32.236.240.169` / `10.10.1.10`) -> `ewb-app-a` (`i-09c7701f2f427600a`, `10.10.2.10`) | **Test 1 & Test 2:** Confirm public-to-Bastion SSH and Bastion-to-App-A ProxyJump access | **Observed live in `test-connectivity.ps1`:**<br>- Test 1: `ip-10-10-1-10.ap-southeast-2.compute.internal` / `10.10.1.10` (`[Test 1] PASSED`)<br>- Test 2: `ip-10-10-2-10.ap-southeast-2.compute.internal` / `10.10.2.10` (`[Test 2] PASSED`).<br>**Image file missing in `screenshots/`.** | **PENDING** *(Live test PASSED; screenshot not yet saved)* |
| `10_test_app_a_to_app_b_fail_before_peering.png` | `ping -c 4 10.20.1.10` executed on App-A while `enable_peering_routes = false` showing `100% packet loss` | `ewb-app-a` (`10.10.2.10`) -> `ewb-app-b` (`10.20.1.10`), routes `r-rtb-*` removed | **Test 3:** Prove VPC A and VPC B cannot communicate without peering routes | **Partial observation:** `terraform apply -var="enable_peering_routes=false"` succeeded (`0 added, 0 changed, 3 destroyed`, `peering_routes_enabled = false`), **but the `100% packet loss` ping output and screenshot were not captured/pasted in chat.** | **PENDING** *(Ping failure output & screenshot missing)* |
| `11_test_app_a_to_app_b_ping_after_peering.png` | `ping -c 4 10.20.1.10` executed on App-A after peering routes active showing `4/4` replies | `ewb-app-a` (`10.10.2.10`) -> `pcx-0dbf5a2aa479aa2df` -> `ewb-app-b` (`10.20.1.10`) | **Test 4 & Test 5:** Prove private cross-VPC connectivity from VPC A to VPC B | **Observed live:**<br>`4 packets transmitted, 4 received, 0% packet loss, time 3110ms`, `rtt min/avg/max/mdev = 0.174/0.310/0.634/0.188 ms` (`[Test 5] PASSED`), and re-verified later at `avg 0.243 ms`. **Image file missing in `screenshots/`.** | **PENDING** *(Live test PASSED; screenshot not yet saved)* |
| `12_test_app_b_to_app_a_ping_after_peering.png` | `ping -c 4 10.10.2.10` executed on App-B showing `4/4` replies | `ewb-app-b` (`10.20.1.10`) -> `pcx-0dbf5a2aa479aa2df` -> `ewb-app-a` (`10.10.2.10`) | **Test 6:** Prove bidirectional private connectivity from VPC B back to VPC A | **Observed live:**<br>`4 packets transmitted, 4 received, 0% packet loss, time 3130ms`, `rtt min/avg/max/mdev = 0.168/0.184/0.213/0.017 ms` (`[Test 6] PASSED`). **Image file missing in `screenshots/`.** | **PENDING** *(Live test PASSED; screenshot not yet saved)* |
| `13_test_ssh_app_b_via_bastion.png` | ProxyJump SSH login from Windows through Bastion across VPC Peering into App-B | `ewb-bastion-host` (`10.10.1.10`) -> `pcx-0dbf5a2aa479aa2df` -> `ewb-app-b` (`i-04cd35c6737d771aa`, `10.20.1.10`) | **Test 7:** Verify Bastion can administer App-B inside VPC B without a public IP on App-B | **Observed live:**<br>`ip-10-20-1-10.ap-southeast-2.compute.internal` / `10.20.1.10` (`[Test 7] PASSED`). **Image file missing in `screenshots/`.** | **PENDING** *(Live test PASSED; screenshot not yet saved)* |
| `14_test_controlled_icmp_failure.png` | `ping -c 4 10.20.1.10` failing with `100% packet loss` after removing ICMP Echo Request inbound rule from `ewb-app-b-sg` | `ewb-app-a` (`10.10.2.10`) -> `ewb-app-b-sg` (`sg-0f7696834af9bde1e`) | **Test 8 (Part 1):** Prove Security Group rules actively enforce firewall blocking even with active peering | **Not observed in session:** Controlled `100% packet loss` output and AWS Console rule deletion screenshot were not captured/pasted. | **PENDING** *(Test output & screenshot missing)* |
| `15_test_icmp_restored_success.png` | `ping -c 4 10.20.1.10` succeeding (`4/4` received) after restoring ICMP Echo Request rule on `ewb-app-b-sg` | `ewb-app-a` (`10.10.2.10`) -> `ewb-app-b-sg` (`sg-0f7696834af9bde1e`) -> `ewb-app-b` (`10.20.1.10`) | **Test 8 (Part 2):** Verify restoring the ICMP rule immediately restores private ping | **Partially observed:** Final `ping -c 4 10.20.1.10` succeeded (`4 packets transmitted, 4 received, 0% packet loss`, `avg 0.243 ms`), **but screenshot showing restored rule + output is missing.** | **PENDING** *(Screenshot missing; confirm rule toggle performed)* |

---

## 4. Cleanup Evidence

| Screenshot Name | What the Screenshot Demonstrates | AWS Resource / Instance Involved | Test Purpose | Actual Result (Observed in Session) | Status |
|---|---|---|---|---|---|
| `16_cleanup_terraform_destroy_and_console.png` | `terraform destroy` completion output (`22 destroyed`) and AWS Console (`ap-southeast-2`) showing `0` running EC2 instances (`ewb-bastion-host`, `ewb-app-a`, `ewb-app-b` terminated; VPCs & peering deleted) | All `22` Terraform-managed resources (`vpc-0925d4f3a79c7f24e`, `vpc-03b49f8245c9b6f27`, `pcx-0dbf5a2aa479aa2df`, `i-0d0b9fcdc0e03714f`, `i-09c7701f2f427600a`, `i-04cd35c6737d771aa`, subnets, IGW, route tables, SGs) | Verify safe student cost protection and clean teardown per workbook | **Verified in `terraform/terraform.tfstate`:** `serial: 68`, `"resources": []`, `"outputs": {}` (all Terraform resources destroyed). **Terminal & Console screenshots missing in `screenshots/`.** | **PENDING** *(State confirms destroyed; screenshot not yet saved)* |

---

## 5. Exact Instructions to Capture Any Missing Screenshots

> **If you already captured screenshots earlier** and saved them in `Pictures\Screenshots` or `Downloads`, simply rename them to match the filenames above and move them into `screenshots/`.  
> **If you still need to capture them** (since `terraform.tfstate` shows the resources are currently destroyed):

### Step A — Briefly Re-Deploy the Lab for Screenshots (Windows PowerShell)
1. Ensure your current public IP is updated in `terraform/terraform.tfvars`:
   ```powershell
   cd C:\Users\91812\Documents\AWS_VPC_Peering_Mini_Project\AWS-VPC-PEERING-MINI-PROJECT\terraform
   (Invoke-RestMethod -Uri "https://checkip.amazonaws.com").Trim() + "/32"
   ```
2. Deploy with peering routes **disabled** first so you can capture **Test 3** cleanly:
   ```powershell
   terraform apply -var="enable_peering_routes=false"
   ```
   Wait 60 seconds, run `terraform output`, and update `HostName` in `C:\Users\91812\.ssh\config` with the new `bastion_public_ip`.
3. Capture `10_test_app_a_to_app_b_fail_before_peering.png` by running:
   ```powershell
   ssh app-a "ping -c 4 10.20.1.10"
   ```
   *(Capture the PowerShell window showing `100% packet loss`.)*

### Step B — Enable Peering & Capture Connectivity + AWS Console Screenshots
1. Enable peering routes:
   ```powershell
   terraform apply
   ```
2. Capture **PowerShell terminal screenshots** (`09_...`, `11_...`, `12_...`, `13_...`) by running:
   ```powershell
   cd ..\scripts
   .\test-connectivity.ps1 -BastionPublicIp "<NEW_BASTION_PUBLIC_IP>" -PemKeyPath "$env:USERPROFILE\.ssh\vpc-peering-key.pem"
   ```
   *(You can also run `ssh bastion`, `ssh app-a`, `ssh app-b`, and `ping -c 4` individually if you want separate screenshots per test.)*
3. Open **AWS Management Console** in region **Asia Pacific (Sydney) `ap-southeast-2`** and capture (`Win + Shift + S`):
   - **VPC -> Your VPCs:** Capture `01_vpc_a_configuration.png` (`ewb-vpc-a`) and `02_vpc_b_configuration.png` (`ewb-vpc-b`).
   - **VPC -> Subnets:** Capture `03_public_and_private_subnets.png` showing `ewb-public-subnet-a`, `ewb-private-subnet-a`, `ewb-private-subnet-b`.
   - **VPC -> Internet gateways:** Capture `04_internet_gateway.png` showing `ewb-vpc-a-igw` attached to `ewb-vpc-a`.
   - **VPC -> Route tables:** Capture `05_route_tables_and_associations.png` showing `ewb-public-rt-a`, `ewb-private-rt-a`, `ewb-private-rt-b` (Routes tab + Subnet associations tab).
   - **EC2 -> Instances:** Capture `06_ec2_instances_bastion_app_a_app_b.png` showing `ewb-bastion-host`, `ewb-app-a`, and `ewb-app-b` with Private/Public IP columns visible.
   - **VPC -> Peering connections:** Capture `07_active_vpc_peering_connection.png` showing `ewb-vpc-a-to-vpc-b-peering` with status **Active**.
   - **EC2 -> Security Groups:** Capture `08_security_groups_inbound_rules.png` showing Inbound rules for `ewb-bastion-sg`, `ewb-app-a-sg`, and `ewb-app-b-sg`.

### Step C — Capture Controlled ICMP Block & Restore (Test 8)
1. In **AWS Console -> EC2 -> Security Groups -> `ewb-app-b-sg` -> Inbound rules -> Edit inbound rules**, delete the **Custom ICMP - IPv4 (Echo Request)** rule (`10.10.2.10/32`) and save.
2. In PowerShell, run `ssh app-a "ping -c 4 10.20.1.10"` and capture `14_test_controlled_icmp_failure.png` (`100% packet loss`).
3. Restore the rule with `terraform apply` (or re-add it in Console), re-run `ssh app-a "ping -c 4 10.20.1.10"`, and capture `15_test_icmp_restored_success.png` (`0% packet loss`).

### Step D — Capture Cleanup Evidence (`16_cleanup_terraform_destroy_and_console.png`)
1. Run:
   ```powershell
   cd C:\Users\91812\Documents\AWS_VPC_Peering_Mini_Project\AWS-VPC-PEERING-MINI-PROJECT\terraform
   terraform destroy
   ```
2. Capture both the `Destroy complete! Resources: 22 destroyed.` PowerShell output and **AWS Console (`ap-southeast-2`) -> EC2 -> Instances** confirming `0` running instances remain (and check `VPC -> Your VPCs` / `Peering connections` are cleaned up).

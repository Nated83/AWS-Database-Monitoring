# SOP 2: Database, Storage and Monitoring on AWS

| | |
|---|---|
| **Owner** | Nathan |
| **Region** | us-east-1 (N. Virginia) |
| **Status** | Complete |
| **Builds on** | SOP 1: Highly Available Web Application (network, `EC2Role`, Session Manager) |
| **Last updated** | 2026-12-16 |

## 1. Purpose

This SOP adds the data and operations layer to the highly available web application: a **Multi-AZ MySQL database** reachable only from the web tier, **private versioned S3 storage** reached through a gateway endpoint, and **CloudWatch alarms with SNS email alerts** plus a dashboard. Each requirement is verified with a test, including a forced database failover and a least-privilege check.

## 2. Architecture

![SOP 2 architecture](SOP2-Architecture.svg)

**Legend:** blue = database traffic on 3306; green = replication to the standby (dashed = failover); teal = S3 through the gateway endpoint; orange = outbound through the NAT (packages and SSM); purple = Session Manager; red = metrics → alarms → SNS → email.

**Traffic paths**

- **Database:** `testpc` (`Web-SG`) → `DB-SG` (MySQL 3306) → RDS primary; synchronous copy to the standby in the second AZ
- **S3:** instance → `privroutes` → S3 **gateway endpoint** (prefix-list route), never through the NAT
- **Outbound:** instance → `privroutes` → NAT (PubSubnet1) → IGW
- **Alerts:** CloudWatch alarm → SNS topic `lab-alerts` → email

**AWS icon view**

![SOP 2 architecture with AWS icons](phase4-architecture.png)

## 3. Requirements

- **Database:** MySQL that survives an AZ failure, reachable only from web servers, never from the internet, encrypted at rest, as cheap as possible.
- **Storage:** private, encrypted, protected against accidental deletion or overwrite; web servers use their IAM role with access to this bucket only; S3 traffic must not use the NAT.
- **Monitoring:** email when database CPU is above 80% or the test instance fails a status check, plus a dashboard.

## 4. Resource inventory

> Screenshots in this SOP have the account ID, ARNs, database endpoint and email address blurred.

| Resource | Name | Key settings | Billed? |
|---|---|---|---|
| VPC / subnets / IGW | `MyVPC`, `PubSubnet1/2`, `PrivSubnet1/2`, `MyIntGateway` | Same CIDRs and AZs as above | No |
| Security group | `DB-SG` | Inbound MySQL/Aurora **3306 from `Web-SG`** only | No |
| DB subnet group | `db-subnet-group` | PrivSubnet1 (us-east-1a) + PrivSubnet2 (us-east-1b) | No |
| RDS database | `lab-mysql` | MySQL Community 8.4, **Multi-AZ DB instance** (primary + standby), db.t3.micro, gp3 20 GiB, no public access, `DB-SG` only, encrypted (`aws/rds`), backups 1 day, deletion protection off | **Yes** |
| EC2 test instance | `testpc` | t3.micro, PrivSubnet1, no public IP, `Web-SG`, `EC2Role` | **Yes** |
| S3 bucket | `nathan-aws-lab-static-1216` | Block all public access on, **versioning on**, SSE-S3 encryption | Storage (cents) |
| VPC endpoint | `s3-gateway` | Gateway type, `com.amazonaws.us-east-1.s3`, on `privroutes` | No |
| IAM inline policy | `S3-static-bucket-access` on `EC2Role` | `ListBucket`, `ListBucketVersions` on the bucket; `Get/Put/DeleteObject` on `bucket/*` | No |
| SNS topic | `lab-alerts` | **Standard** type, email subscription (confirmed) | No (free tier) |
| CloudWatch alarms | `RDS-High-CPU`, `testpc-StatusCheck` | CPU > 80% (5 min avg); StatusCheckFailed ≥ 1 for 2 of 2 minutes | No (free tier) |
| CloudWatch dashboard | `lab-dashboard` | RDS CPU + connections, `testpc` CPU, alarm status | No (free tier) |

**Tagging standard:** every resource gets key `Project`, value `aws-lab` (all lowercase; tag values are case-sensitive).

### 4a. Dependencies

| # | Piece | Needs (AWS requires it to create) | Needs (to actually work) | Used by |
|---|---|---|---|---|
| 1 | VPC `MyVPC` | — | — | Everything |
| 2 | Subnets PubSubnet1, PubSubnet2 | VPC | — | `myroutes`, NAT gateway |
| 3 | Subnets PrivSubnet1, PrivSubnet2 | VPC | — | `privroutes`, DB subnet group, `testpc` |
| 4 | Internet gateway `MyIntGateway` | VPC (attachment) | — | `myroutes` |
| 5 | Route table `myroutes` | VPC, IGW (route target), PubSubnet1/2 (associations) | — | NAT gateway (its path out) |
| 6 | NAT gateway + Elastic IP | **PubSubnet1** (a public subnet), Elastic IP | `myroutes` → IGW | `privroutes` |
| 7 | Route table `privroutes` | VPC, NAT gateway (route target), PrivSubnet1/2 (associations) | — | `testpc`, Session Manager, S3 endpoint |
| 8 | IAM role `EC2Role` + instance profile | — (trust `ec2.amazonaws.com`, `AmazonSSMManagedInstanceCore`) | — | `testpc`, Session Manager |
| 9 | Security group `Web-SG` | VPC | — | `testpc`, `DB-SG` rule |
| 10 | Security group `DB-SG` | VPC, `Web-SG` (rule source) | — | RDS |
| 11 | DB subnet group | Private subnets in **2+ AZs** | — | RDS |
| 12 | RDS `lab-mysql` (Multi-AZ) | DB subnet group, `DB-SG` | — | Web tier |
| 13 | EC2 `testpc` | PrivSubnet1, `Web-SG`, `EC2Role` | Outbound path (NAT) for SSM and packages | Connectivity tests |
| 14 | S3 gateway endpoint | VPC, `privroutes` | — | Instances reaching S3 |
| 15 | S3 bucket | — | — | Web tier |
| 16 | `S3-static-bucket-access` policy | `EC2Role`, the bucket's ARN | — | Instances |
| 17 | SNS topic `lab-alerts` | — | A **confirmed** subscription, or no email is sent | Alarms |
| 18 | CloudWatch alarms | The metric (RDS instance / EC2 instance), SNS topic | — | Dashboard |
| 19 | Dashboard `lab-dashboard` | Metrics, alarms | Saved after every change | Operators |

Build in this order; tear down in reverse. AWS will not delete `Web-SG` while `DB-SG` references it, or the DB subnet group while the database exists.

## 5. Build procedure

### 5.1 Network rebuild and tagging

1. Rebuild the VPC, four subnets, IGW, `myroutes` and `privroutes` (see SOP 1, Phase 1). Leave the NAT out until it is needed.
2. Tag everything `Project = aws-lab`. Verify in **Tag Editor**: filter on the tag and confirm every resource appears; search `(not tagged)` to find misses.

### 5.2 Database security group and subnet group

1. `Web-SG` in the VPC with no inbound rules.
2. `DB-SG`: inbound **MySQL/Aurora (3306)**, source **`Web-SG`**. Default outbound.
3. RDS → Subnet groups → `db-subnet-group` with **PrivSubnet1 + PrivSubnet2** only. Add the tag after creation (Tags tab).

### 5.3 RDS MySQL (Multi-AZ) — use **Standard create**; avoid quick-create options

| Setting | Value |
|---|---|
| Engine / template | MySQL, **Dev/Test** (sandbox forces Single-AZ; Production defaults are expensive) |
| Availability | **Multi-AZ DB instance (2 instances)** |
| Identifier / user | `lab-mysql` / `admin`, self-managed password stored in a password manager |
| Class | **Burstable** `db.t3.micro` |
| Storage | gp3, 20 GiB, autoscaling **off** |
| Connectivity | `MyVPC`, `db-subnet-group`, **Public access: No**, **`DB-SG` only** (remove `default`) |
| Monitoring | Database Insights Standard, Enhanced Monitoring **off** |
| Additional | initial DB `labdb`, backups **1 day**, encryption **on (`aws/rds`)**, deletion protection **off**, tag |

Creation takes about 10–15 minutes; RDS builds the primary, then converts to Multi-AZ by creating the standby.

### 5.4 Test instance and connectivity

1. Launch `testpc` (AL2023, t3.micro) in **PrivSubnet1**, no public IP, `Web-SG`, IAM role `EC2Role`.
2. NAT gateway: **Zonal, in PubSubnet1**, Elastic IP; add `0.0.0.0/0 → nat` to `privroutes`.
3. Connect with **Session Manager** (EC2 → Connect, or search "Session Manager" → Start session). Do not click "Get started" on the Systems Manager landing page.
4. Install the client and connect using the **endpoint from RDS → Connectivity & security**:

   ```bash
   sudo dnf install -y mariadb105
   mysql -h <rds-endpoint> -u admin -p
   ```

   ```sql
   SHOW DATABASES;
   USE labdb;
   CREATE TABLE visitors (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(50));
   INSERT INTO visitors (name) VALUES ('Nathan');
   SELECT * FROM visitors;
   ```

### 5.5 Multi-AZ failover test

1. Note the primary AZ (us-east-1a).
2. RDS → `lab-mysql` → **Actions → Reboot → check "Reboot with failover?"**
3. Watch **Logs & events**: "Multi-AZ instance failover started" → "completed" (about 1 minute).
4. Confirm the primary is now **us-east-1b**, reconnect with the **same endpoint**, and run `SELECT * FROM visitors;`.

### 5.6 S3 static storage

1. Bucket `nathan-aws-lab-static-1216`: Block all public access **on**, **versioning on**, SSE-S3, tag.
2. VPC → Endpoints → **Gateway** endpoint for `com.amazonaws.us-east-1.s3`, attached to **`privroutes`**. Confirm a `pl-… → vpce-…` route appears.
3. Inline policy on `EC2Role`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow",
         "Action": ["s3:ListBucket", "s3:ListBucketVersions"],
         "Resource": "arn:aws:s3:::nathan-aws-lab-static-1216" },
       { "Effect": "Allow",
         "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
         "Resource": "arn:aws:s3:::nathan-aws-lab-static-1216/*" }
     ]
   }
   ```

4. Test from `testpc` (start with `cd ~`; Session Manager starts in a folder `ssm-user` cannot write to):

   ```bash
   cd ~
   echo "hello from testpc" > test.txt
   aws s3 cp test.txt s3://nathan-aws-lab-static-1216/ --region us-east-1
   echo "version 2" > test.txt
   aws s3 cp test.txt s3://nathan-aws-lab-static-1216/ --region us-east-1
   aws s3api list-object-versions --bucket nathan-aws-lab-static-1216 --region us-east-1
   aws s3 ls --region us-east-1   # must fail: AccessDenied (least privilege)
   ```

### 5.7 Alerts and dashboard

1. SNS topic `lab-alerts`, type **Standard** (FIFO topics only support SQS). Email subscription → **confirm from the inbox**.
2. Alarm `RDS-High-CPU`: Metrics → RDS → **DBInstanceIdentifier** (not DBClusterIdentifier) → `lab-mysql` CPUUtilization; Average, 5 min, > 80; notify `lab-alerts`.
3. Alarm `testpc-StatusCheck`: EC2 per-instance StatusCheckFailed; Maximum, 1 min, ≥ 1 for 2 of 2; notify `lab-alerts`.
4. Test the chain from CloudShell:

   ```bash
   aws cloudwatch set-alarm-state --alarm-name RDS-High-CPU --state-value ALARM --state-reason "Testing SNS email" --region us-east-1
   ```

5. Dashboard `lab-dashboard`: RDS CPU + DatabaseConnections, `testpc` CPU, alarm status. **Save after every widget.**

## 6. Evidence

**Rebuilt network: public subnets → myroutes → IGW, private subnets → privroutes, nothing on the main route table**

![Rebuilt network: public subnets → myroutes → IGW, private subnets → privroutes, nothing on the main route table](screenshots/p4-01-network-resource-map.png)

**Tag Editor: all lab resources tagged Project = aws-lab**

![Tag Editor: all lab resources tagged Project = aws-lab](screenshots/p4-03-tags-verified.png)

**DB subnet group: PrivSubnet1 (us-east-1a) + PrivSubnet2 (us-east-1b)**

![DB subnet group: PrivSubnet1 (us-east-1a) + PrivSubnet2 (us-east-1b)](screenshots/p4-06-db-subnet-group.png)

**lab-mysql: internet access gateway disabled, DB-SG only**

![lab-mysql: internet access gateway disabled, DB-SG only](screenshots/p4-08-lab-mysql-creating.png)

**testpc: PrivSubnet1, no public IP**

![testpc: PrivSubnet1, no public IP](screenshots/p4-09-testpc.png)

**Connected from the web tier: labdb exists, table created, row written and read**

![Connected from the web tier: labdb exists, table created, row written and read](screenshots/p4-14-mysql-data.png)

**Failover events: started 20:06, completed 20:07; earlier events show the Multi-AZ conversion**

![Failover events: started 20:06, completed 20:07; earlier events show the Multi-AZ conversion](screenshots/p4-16-failover-events.png)

**After failover: primary in us-east-1b; DB-SG inbound from Web-SG (sg-0702…)**

![After failover: primary in us-east-1b; DB-SG inbound from Web-SG (sg-0702…)](screenshots/p4-30-lab-mysql-after-failover-sg.png)

**Same endpoint after failover, data intact**

![Same endpoint after failover, data intact](screenshots/p4-18-failover-data-intact.png)

**privroutes: S3 prefix list → gateway endpoint, everything else → NAT**

![privroutes: S3 prefix list → gateway endpoint, everything else → NAT](screenshots/p4-21-privroutes-endpoint.png)

**EC2Role inline policy: list and versions on the bucket, read/write/delete on its objects only**

![EC2Role inline policy: list and versions on the bucket, read/write/delete on its objects only](screenshots/p4-31-ec2role-s3-policy.png)

**S3 versioning: three versions of test.txt kept**

![S3 versioning: three versions of test.txt kept](screenshots/p4-20-s3-versions.png)

**S3 bucket: Block all public access On**

![S3 bucket: Block all public access On](screenshots/p4-32-s3-block-public-access.png)

**Least privilege: EC2Role cannot list other buckets**

![Least privilege: EC2Role cannot list other buckets](screenshots/p4-23-s3-least-privilege.png)

**SNS email subscription confirmed**

![SNS email subscription confirmed](screenshots/p4-24-sns-confirmed.png)

**Alarms: RDS-High-CPU and testpc-StatusCheck**

![Alarms: RDS-High-CPU and testpc-StatusCheck](screenshots/p4-27-alarms-created.png)

**Alert chain test: RDS-High-CPU timeline shows the forced In alarm state (red) at about 03:29 UTC, then back to OK**

![Alert chain test: RDS-High-CPU timeline shows the forced In alarm state (red) at about 03:29 UTC, then back to OK](screenshots/p4-33-alarm-test-history.png)

**lab-dashboard: RDS CPU and connections, testpc CPU, alarm status**

![lab-dashboard: RDS CPU and connections, testpc CPU, alarm status](screenshots/p4-29-dashboard-final.png)

## 7. Teardown procedure

1. RDS `lab-mysql` → Delete: no final snapshot, no retained backups, acknowledge, type `delete me` (5–10 minutes).
2. Terminate `testpc`.
3. Delete the NAT gateway → wait for **Deleted** → release its Elastic IP.
4. Delete the S3 gateway endpoint.
5. S3 bucket → **Empty** (removes all versions) → Delete.
6. Delete both CloudWatch alarms and the dashboard; delete the SNS subscription and topic.
7. After RDS is gone: delete the DB subnet group.
8. Delete **`DB-SG` first**, then `Web-SG` (DB-SG references Web-SG).
9. Remove the `S3-static-bucket-access` inline policy from `EC2Role`.

**Verify:** RDS shows no databases; EC2 Instances, Volumes and Elastic IPs are empty; S3 has no lab bucket; Cost Explorer (Daily) drops to $0 within a day or two.

## 8. Cost reference (us-east-1, approximate)

| Resource | Per hour |
|---|---|
| RDS db.t3.micro Multi-AZ (primary + standby) | ~$0.035 + storage |
| NAT gateway + Elastic IP | ~$0.05 + data processed |
| t3.micro test instance | ~$0.01 |
| S3 gateway endpoint, SNS, 2 alarms, 1 dashboard | free / free tier |
| **Running total** | **~$0.10/hour** |

The NAT is about half the cost; the free S3 gateway endpoint keeps S3 traffic off it.

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unknown MySQL server host` | Placeholder or partial name used instead of the RDS endpoint | Copy the full endpoint from RDS → Connectivity & security |
| Session Manager: "instance is not connected" | No IAM role, no outbound path, or NAT placed in a **private** subnet | Attach `EC2Role`; NAT must be in a public subnet; route `0.0.0.0/0 → nat` Active; reboot and wait 3–5 min |
| Route status **Blackhole** | Route target (e.g. a NAT) was deleted | Point the route at the new target |
| `sh: test.txt: Permission denied` | Session Manager starts in a folder `ssm-user` cannot write to | `cd ~` first |
| `AccessDenied … s3:ListBucketVersions` | Action missing from the IAM policy | Add `s3:ListBucketVersions` on the bucket ARN |
| SNS offers only SQS as a protocol | Topic was created as **FIFO** | Recreate as **Standard** |
| Alarm shows "Warning" / no emails | Subscription pending confirmation | Confirm from the inbox; refresh |
| Metric search finds nothing for an RDS instance | Browsing **DBClusterIdentifier** (Aurora) | Use **DBInstanceIdentifier** |
| Dashboard widgets disappear | Dashboard not saved | Click **Save** after each widget |
| Tag filter misses a resource | Key/value typed together, or value in different case | Key `Project`, value exactly `aws-lab` |

## 10. Lessons learned

**NAT gateway in a private subnet.**

- **Situation:** `testpc` had the right IAM role and a `0.0.0.0/0 → nat` route, but Session Manager reported "not connected."
- **Cause:** The NAT gateway was created in a private subnet, so its own traffic followed `privroutes` back to itself with no path to the IGW.
- **Fix:** Recreated the NAT in PubSubnet1 and re-pointed the `privroutes` route, which had turned to **Blackhole** when the old NAT was deleted.
- **Takeaway:** A NAT is only as good as the route table of the subnet it lives in. Check the NAT's subnet first.

![Session Manager not connected](screenshots/p4-10-ssm-not-connected.png)

**Accidental Aurora quick-create.**

- **Situation:** A database appeared before the plan was finished: Aurora PostgreSQL, single instance, in the default VPC (us-east-1c), with an internet access gateway enabled.
- **Fix:** Deleted it (instance, then cluster, no final snapshot) and rebuilt with **Standard create** against a written plan.
- **Takeaway:** Plan the settings first; engine and VPC cannot be changed after creation.

![Accidental Aurora quick-create](screenshots/p4-07-aurora-quick-create.png)

**Route table association mix-up.**

- **Situation:** After creating `privroutes`, PubSubnet1 showed a **blue (private)** icon in the resource map and one subnet still used the main route table.
- **Cause:** PubSubnet1 was ticked instead of PrivSubnet1 when associating `privroutes`.
- **Takeaway:** In the resource map, **green = public, blue = private**. Nothing should connect to the main route table.

![Association mix-up](screenshots/p4-02-network-association-mixup.png)

**IAM least privilege in practice.**

- `s3:ListBucketVersions` was missing from the first policy, so listing versions failed while uploads worked. The error names the principal, action, resource and reason, which makes it the fastest IAM fix to diagnose.

![ListBucketVersions denied](screenshots/p4-19-s3-listbucketversions-denied.png)

**Other small lessons:** tag key and value are separate fields and values are case-sensitive; SNS FIFO topics cannot email; RDS instance metrics live under DBInstanceIdentifier; CloudWatch dashboards must be saved; deleted instances still appear in CloudWatch metrics for a while.

## 11. Security and compliance notes

| Control | How this build supports it |
|---|---|
| **AC-6** Least privilege | `DB-SG` accepts 3306 only from `Web-SG`; `EC2Role` scoped to one S3 bucket (`ListAllMyBuckets` denied) |
| **SC-7** Boundary protection | Database in private subnets with public access off; S3 traffic stays on the AWS network through a gateway endpoint |
| **SC-28** Protection of information at rest | RDS encrypted with KMS (`aws/rds`); S3 default encryption SSE-S3 |
| **CP-9 / CP-10** Backup and recovery | RDS automated backups; Multi-AZ failover tested (about 1 minute, no data loss); S3 versioning |
| **SI-4** System monitoring | CloudWatch alarms on database CPU and instance status checks; dashboard |
| **IR-6 / AU-5** Alerting | Alarms notify via SNS email; alert chain tested with `set-alarm-state` |
| **IA-5** Authenticator management | Lab uses a self-managed master password in a password manager; production should use Secrets Manager with rotation |
| **CM-8** Component inventory | `Project = aws-lab` tagging verified with Tag Editor |

## 12. Next steps

- **Project 2:** rebuild SOP 1 and SOP 2 in Terraform
- **Project 3:** CI/CD with CodePipeline, CodeBuild and CodeDeploy
- **Hardening:** Secrets Manager for the database password, VPC interface endpoints for SSM instead of the NAT, HTTPS (SC-8)

# Cafe-App HA Infrastructure — Deployment Summary

Generated: 2026-12-05  
Session: Kiro CLI, us-east-1, account 550959117358

---

## 1. Final Architecture Summary

### Stacks deployed

| Stack | Status | Last updated (UTC) |
|---|---|---|
| `lab-network-kiro` | CREATE_COMPLETE | 2026-12-05T03:20:14 |
| `cafe-application-kiro` | UPDATE_COMPLETE | 2026-12-05T04:48:02 |

Both original stacks (`lab-network`, `cafe-application`) were not modified.

### Key resource IDs

| Resource | ID / Value |
|---|---|
| VPC | `vpc-04c344dfa6eb02595` (10.1.0.0/16) |
| Public Subnet 1 — us-east-1a | `subnet-085cdeee210f4cc04` (10.1.0.0/24) |
| Public Subnet 2 — us-east-1b | `subnet-04e55cd7b80f4b390` (10.1.1.0/24) |
| Private Subnet 1 — us-east-1a | `subnet-08d4b047782d44553` (10.1.2.0/24) |
| Private Subnet 2 — us-east-1b | `subnet-005ddb39f31b63aa5` (10.1.3.0/24) |
| ALB | `cafe-application-kiro-ALB-49954736.us-east-1.elb.amazonaws.com` |
| ALB ARN | `arn:aws:elasticloadbalancing:us-east-1:550959117358:loadbalancer/app/cafe-application-kiro-ALB/63f718405ee48eba` |
| Target Group ARN | `arn:aws:elasticloadbalancing:us-east-1:550959117358:targetgroup/cafe-application-kiro-TG/00e911ca37a4abaf` |
| ASG | `cafe-application-kiro-ASG` (min=2, max=6, desired=2, AZs: us-east-1a + us-east-1b) |
| Scaling policy | `cafe-application-kiro-CpuScalingPolicy-B21yRWsbm5vG` — TargetTracking, ASGAverageCPUUtilization @ 50% |
| RDS | `cafe-application-kiro-db` — MariaDB 10.11.19, db.t3.micro, 20 GiB gp2, MultiAZ=true |
| Bastion public IP | `44.202.223.252` (SSH allowed from 63.229.217.199/32 only) |
| Secrets (7) | `/cafe-cf-kiro/{dbUrl,dbName,dbUser,dbPassword,timeZone,currency,showServerInfo}` |

### ALB URL

```
http://cafe-application-kiro-ALB-49954736.us-east-1.elb.amazonaws.com/cafe/index.php
```

Returns HTTP 200, page title: **Café!**

---

## 2. Issues Encountered, Causes, and Fixes

### Issue 1 — YAML parse error in lab-network-kiro.yaml (line 116)

**What happened:** `aws cloudformation validate-template` rejected the network template immediately after it was written.

**Error:**
```
An error occurred (ValidationError) when calling the ValidateTemplate operation:
Template format error: YAML not well-formed. (line 116, column 19)
```

**Cause:** All four `AvailabilityZone` selections used the compact inline form:
```yaml
- !GetAZs !Ref AWS::Region
```
CloudFormation's YAML parser does not accept two consecutive tag shorthands on the same sequence element.

**Fix:** Replaced every occurrence with the long-form equivalent:
```yaml
- !GetAZs
  Ref: AWS::Region
```
Four substitutions were made (PublicSubnet1, PublicSubnet2, PrivateSubnet1, PrivateSubnet2).

---

### Issue 2 — Non-ASCII characters in cafe-application-kiro.yaml causing CREATE_FAILED

**What happened:** The first `aws cloudformation deploy` of `cafe-application-kiro` failed immediately. Every resource in the stack reported `CREATE_FAILED`.

**Error (from describe-stack-events):**
```
Resource handler returned message: "Value (ALB ??? allow HTTP from internet) for
parameter GroupDescription is invalid. Character sets beyond ASCII are not supported."
```

**Cause:** The file was written with a UTF-8 BOM (byte-order mark) prepended to the first byte, and decorative Unicode characters were embedded by the writing tool — specifically en-dashes (U+2013, encoded as bytes `0xE2 0x80 0x93`) in `GroupDescription` strings, and box-drawing characters (U+2500 series) in section-header comments. The EC2 API rejects non-ASCII in `GroupDescription`.

**Fix:**
1. Read the file as raw UTF-8 bytes.
2. Stripped the BOM (if the first character was U+FEFF, removed it).
3. Replaced all non-ASCII characters: en-dash and em-dash to `-`, box-drawing horizontals to `-`, box-drawing verticals to `|`, curly quotes to straight quotes, and any remaining character above U+007F to `_`.
4. Wrote the file back without a BOM using `UTF8Encoding($false)`.
5. The BOM removal left `AWSTemplateFormatVersion` as `WSTemplateFormatVersion` (the `A` had been the BOM byte's replacement character). Fixed with a targeted string replacement.

After this, `validate-template` returned a clean 18-parameter response with `CAPABILITY_NAMED_IAM`.

---

### Issue 3 — First deploy created a failed stack, requiring delete-and-redeploy

**What happened:** Because issue 2 was only caught after the first deploy attempt had already begun, CloudFormation created the stack in `ROLLBACK_COMPLETE` state. `aws cloudformation deploy` does not redeploy a stack in that state.

**Cause:** `ROLLBACK_COMPLETE` stacks can only be deleted, not updated.

**Fix:** Deleted the failed stack and waited for deletion to complete before redeploying:
```bash
aws cloudformation delete-stack --stack-name cafe-application-kiro --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name cafe-application-kiro --region us-east-1
```
This is the reason `cafe-application-kiro` shows `UPDATE_COMPLETE` rather than `CREATE_COMPLETE` — the final successful state came from an update (the third deploy, which fixed the aws.phar issue) on top of a stack that was first created clean on the second deploy.

---

### Issue 4 — App instances unhealthy: AccessDenied calling rds:DescribeDBInstances

**What happened:** After the second deploy succeeded and the ASG launched instances, all targets stayed `unhealthy`. Checking the user-data log via SSM showed:

**Error (from /var/log/user-data.log on the instance):**
```
aws: [ERROR]: An error occurred (AccessDenied) when calling the DescribeDBInstances
operation: User: arn:aws:sts::550959117358:assumed-role/cafe-application-kiro-AppInstanceRole/
i-06e8cee935b308cb5 is not authorized to perform: rds:DescribeDBInstances
```

**Cause:** The original UserData script called `aws rds describe-db-instances` to discover the RDS endpoint at boot. The IAM policy on `AppInstanceRole` only granted `secretsmanager:GetSecretValue` — not `rds:DescribeDBInstances`. The instances could not look up the DB hostname and failed.

**Fix:** Eliminated the RDS API call entirely. Instead, the `SecretDbUrl` Secrets Manager secret is now populated at stack-creation time using `!GetAtt RDSInstance.Endpoint.Address` directly in the template:
```yaml
SecretDbUrl:
  Type: AWS::SecretsManager::Secret
  DependsOn: RDSInstance
  Properties:
    Name: !Sub '${SecretPathPrefix}/dbUrl'
    SecretString: !GetAtt RDSInstance.Endpoint.Address
```
The UserData now reads the DB host from Secrets Manager like all other parameters. No RDS API permission is needed.

---

### Issue 5 — App returning HTTP 500: aws.phar not found

**What happened:** After fixing issue 4 and doing an instance refresh, the ALB health checker still got HTTP 500. Direct `php` execution on the instance revealed:

**Error (from php output on instance):**
```
PHP Warning:  require(aws.phar): Failed to open stream: No such file or directory
  in /var/www/html/cafe/getAppParameters.php on line 3
PHP Fatal error:  Uncaught Error: Failed opening required 'aws.phar'
  (include_path='.:/usr/share/pear:/usr/share/php')
  in /var/www/html/cafe/getAppParameters.php:3
```

**Cause:** `aws.phar` is a separate file at the root of the `rclc/cafe-app` repository — it is not contained inside `aws.zip`. The original UserData only downloaded the three zip files (`cafe.zip`, `aws.zip`, `db.zip`). `aws.zip` extracts the AWS PHP SDK source tree (including `aws-autoloader.php` and the `Aws/` namespace directory) but not the phar. `getAppParameters.php` does `require 'aws.phar'` from the same directory, so it expects the file at `/var/www/html/cafe/aws.phar`.

**Fix (immediate):** Downloaded `aws.phar` to both running instances via SSM without touching the template or restarting the stack:
```bash
curl -fsSL https://raw.githubusercontent.com/rclc/cafe-app/main/aws.phar \
  -o /var/www/html/cafe/aws.phar
chown apache:apache /var/www/html/cafe/aws.phar
chmod 644 /var/www/html/cafe/aws.phar
systemctl restart httpd
```
Both instances became healthy within the next health-check cycle.

**Fix (template):** Added an explicit `curl` download of `aws.phar` to the UserData, placed after `cafe.zip` is extracted (so the target directory exists):
```bash
# cafe.zip extracted first, creating /var/www/html/cafe/
unzip -o cafe.zip -d /var/www/html/
unzip -o aws.zip  -d /var/www/html/cafe/
unzip -o db.zip   -d /tmp/

# aws.phar is a separate file, not inside any zip
curl -fsSL "$BASE_URL/aws.phar" -o /var/www/html/cafe/aws.phar
```
The stack was then updated (`aws cloudformation deploy` with `UsePreviousValue` for `DBPassword`). The new instance launched by the update's ASG refresh became healthy on its own, confirming the template fix works. This update is why the stack status is `UPDATE_COMPLETE`.

---

### Why cafe-application-kiro shows UPDATE_COMPLETE (not CREATE_COMPLETE)

The sequence of deploys was:

| # | Action | Outcome |
|---|---|---|
| 1 | First `deploy` | Rolled back immediately (non-ASCII chars in GroupDescription) → stack left in ROLLBACK_COMPLETE |
| 2 | `delete-stack` + `deploy` | Stack created cleanly → CREATE_COMPLETE; instances failed with AccessDenied + missing aws.phar |
| 3 | `deploy` (fix: RDS endpoint via secret + aws.phar download) | Stack updated → UPDATE_COMPLETE |

The final state is `UPDATE_COMPLETE` because the stack was successfully created on deploy #2 and then updated on deploy #3.

---

## 3. Verification Commands and Actual Output

All commands were run against us-east-1. No passwords or secret values appear in any output below.

---

### V1 — Stack statuses

```bash
aws cloudformation describe-stacks \
  --region us-east-1 \
  --query "Stacks[?StackName=='lab-network-kiro' || StackName=='cafe-application-kiro']
           .{Name:StackName,Status:StackStatus,Updated:LastUpdatedTime}" \
  --output table
```

```
----------------------------------------------------------------------------------
|                                 DescribeStacks                                 |
+------------------------+------------------+------------------------------------+
|          Name          |     Status       |              Updated               |
+------------------------+------------------+------------------------------------+
|  cafe-application-kiro |  UPDATE_COMPLETE |  2026-12-05T04:48:02.138000+00:00  |
|  lab-network-kiro      |  CREATE_COMPLETE |  2026-12-05T03:20:14.634000+00:00  |
+------------------------+------------------+------------------------------------+
```

---

### V2 — Network stack exports

```bash
aws cloudformation list-exports \
  --region us-east-1 \
  --query "Exports[?starts_with(Name,'lab-network-kiro')].{Name:Name,Value:Value}" \
  --output table
```

```
-------------------------------------------------------------------
|                           ListExports                           |
+------------------------------------+----------------------------+
|                Name                |           Value            |
+------------------------------------+----------------------------+
|  lab-network-kiro-PrivateSubnet1ID |  subnet-08d4b047782d44553  |
|  lab-network-kiro-PrivateSubnet2ID |  subnet-005ddb39f31b63aa5  |
|  lab-network-kiro-PublicSubnet1ID  |  subnet-085cdeee210f4cc04  |
|  lab-network-kiro-PublicSubnet2ID  |  subnet-04e55cd7b80f4b390  |
|  lab-network-kiro-VPCID            |  vpc-04c344dfa6eb02595     |
|  lab-network-kiro-VpcCidr          |  10.1.0.0/16               |
+------------------------------------+----------------------------+
```

---

### V3 — Target group health

```bash
# TG ARN retrieved from stack output
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:550959117358:targetgroup/cafe-application-kiro-TG/00e911ca37a4abaf \
  --region us-east-1 \
  --query "TargetHealthDescriptions[].{InstanceId:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}" \
  --output table
```

```
------------------------------------------------------
|                DescribeTargetHealth                |
+----------------------+-------+---------+-----------+
|      InstanceId      | Port  | Reason  |   State   |
+----------------------+-------+---------+-----------+
|  i-00c1e939463756909 |  80   |  None   |  healthy  |
|  i-09241c0e5e845b93b |  80   |  None   |  healthy  |
+----------------------+-------+---------+-----------+
```

---

### V4 — ALB URL returns HTTP 200

```powershell
Invoke-WebRequest -Uri "http://cafe-application-kiro-ALB-49954736.us-east-1.elb.amazonaws.com/cafe/index.php" -UseBasicParsing
```

```
URL: http://cafe-application-kiro-ALB-49954736.us-east-1.elb.amazonaws.com/cafe/index.php
HTTP Status: 200 OK
Content-Type: text/html; charset=UTF-8
Title: Caf&eacute;!
```

---

### V5 — ASG size and scaling policy

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names cafe-application-kiro-ASG \
  --region us-east-1 \
  --query "AutoScalingGroups[0].{Min:MinSize,Max:MaxSize,Desired:DesiredCapacity,HealthCheckType:HealthCheckType,AZs:AvailabilityZones}" \
  --output json
```

```json
{
    "Min": 2,
    "Max": 6,
    "Desired": 2,
    "HealthCheckType": "ELB",
    "AZs": [
        "us-east-1a",
        "us-east-1b"
    ]
}
```

```bash
aws autoscaling describe-policies \
  --auto-scaling-group-name cafe-application-kiro-ASG \
  --region us-east-1 \
  --query "ScalingPolicies[].{PolicyName:PolicyName,PolicyType:PolicyType,Metric:TargetTrackingConfiguration.PredefinedMetricSpecification.PredefinedMetricType,TargetValue:TargetTrackingConfiguration.TargetValue}" \
  --output table
```

```
------------------------------------------------------------------------
|                           DescribePolicies                           |
+-------------+--------------------------------------------------------+
|  Metric     |  ASGAverageCPUUtilization                              |
|  PolicyName |  cafe-application-kiro-CpuScalingPolicy-B21yRWsbm5vG   |
|  PolicyType |  TargetTrackingScaling                                 |
|  TargetValue|  50.0                                                  |
+-------------+--------------------------------------------------------+
```

---

### V6 — RDS MultiAZ

```bash
aws rds describe-db-instances \
  --db-instance-identifier cafe-application-kiro-db \
  --region us-east-1 \
  --query "DBInstances[0].{Identifier:DBInstanceIdentifier,Engine:Engine,EngineVersion:EngineVersion,Class:DBInstanceClass,MultiAZ:MultiAZ,StorageGiB:AllocatedStorage,StorageType:StorageType,Status:DBInstanceStatus,DeletionProtection:DeletionProtection}" \
  --output table
```

```
----------------------------------------------------
|                DescribeDBInstances               |
+---------------------+----------------------------+
|  Class              |  db.t3.micro               |
|  DeletionProtection |  False                     |
|  Engine             |  mariadb                   |
|  EngineVersion      |  10.11.19                  |
|  Identifier         |  cafe-application-kiro-db  |
|  MultiAZ            |  True                      |
|  Status             |  available                 |
|  StorageGiB         |  20                        |
|  StorageType        |  gp2                       |
+---------------------+----------------------------+
```

---

### V7 — Secrets Manager secrets

```bash
aws secretsmanager list-secrets \
  --region us-east-1 \
  --filters Key=name,Values=/cafe-cf-kiro \
  --query "SecretList[].{Name:Name}" \
  --output table
```

```
----------------------------------
|           ListSecrets          |
+--------------------------------+
|              Name              |
+--------------------------------+
|  /cafe-cf-kiro/currency        |
|  /cafe-cf-kiro/timeZone        |
|  /cafe-cf-kiro/dbUrl           |
|  /cafe-cf-kiro/dbPassword      |
|  /cafe-cf-kiro/showServerInfo  |
|  /cafe-cf-kiro/dbName          |
|  /cafe-cf-kiro/dbUser          |
+--------------------------------+
```

---

### V8 — Original stacks untouched

```bash
aws cloudformation describe-stacks \
  --region us-east-1 \
  --query "Stacks[?StackName=='lab-network' || StackName=='cafe-application']
           .{Name:StackName,Status:StackStatus,LastUpdated:LastUpdatedTime}" \
  --output table
```

```
-----------------------------------------------------------------------------
|                              DescribeStacks                               |
+----------------------------------+--------------------+-------------------+
|            LastUpdated           |       Name         |      Status       |
+----------------------------------+--------------------+-------------------+
|  2026-11-30T07:18:32.829000+00:00|  cafe-application  |  UPDATE_COMPLETE  |
|  None                            |  lab-network       |  CREATE_COMPLETE  |
+----------------------------------+--------------------+-------------------+
```

The `LastUpdated` timestamps confirm neither stack was touched during this session. `lab-network` has never been updated (no timestamp). `cafe-application` was last updated 2026-11-30 — before this session began.

---

### V9 — ALB details

```bash
aws elbv2 describe-load-balancers \
  --names cafe-application-kiro-ALB \
  --region us-east-1 \
  --query "LoadBalancers[0].{Name:LoadBalancerName,DNSName:DNSName,Scheme:Scheme,State:State.Code,Type:Type}" \
  --output table
```

```
-------------------------------------------------------------------------------
|                            DescribeLoadBalancers                            |
+---------+-------------------------------------------------------------------+
|  DNSName|  cafe-application-kiro-ALB-49954736.us-east-1.elb.amazonaws.com   |
|  Name   |  cafe-application-kiro-ALB                                        |
|  Scheme |  internet-facing                                                  |
|  State  |  active                                                           |
|  Type   |  application                                                      |
+---------+-------------------------------------------------------------------+
```

---

### V10 — Bastion host

```bash
aws cloudformation describe-stacks \
  --stack-name cafe-application-kiro \
  --region us-east-1 \
  --query "Stacks[0].Outputs[?OutputKey=='BastionPublicIp'].{Key:OutputKey,Value:OutputValue}" \
  --output table
```

```
---------------------------------------
|           DescribeStacks            |
+------------------+------------------+
|        Key       |      Value       |
+------------------+------------------+
|  BastionPublicIp |  44.202.223.252  |
+------------------+------------------+
```

---

## 4. Files in This Folder

```
C:\Users\lesli\cfn-kiro\
```

| File | Size (bytes) | Last modified |
|---|---|---|
| `cafe-application-kiro.yaml` | 22,656 | 2026-12-04 10:45 PM |
| `kiro-summary.md` | (this file) | 2026-12-05 |
| `lab-application.yaml` | 3,661 | 2026-12-04 9:13 PM (original, unmodified) |
| `lab-network-kiro.yaml` | 8,636 | 2026-12-04 9:20 PM |
| `lab-network.yaml` | 1,997 | 2026-12-04 9:13 PM (original, unmodified) |

`lab-application.yaml` and `lab-network.yaml` are the original class-lab files. They were read at the start of this session and not written to.

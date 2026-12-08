# Terraform Day 07 – Interview Questions, Answers and Scenarios

This document covers IAM, S3, EBS, Load Balancers, Auto Scaling Groups, RDS and VPC Endpoints.

---

## Part 1 – Interview questions and answers

### IAM

**1. What is AWS IAM?**  
IAM is AWS's identity and access management service. It controls which identities can access AWS resources and which actions they can perform.

**2. What is the difference between an IAM user and an IAM role?**  
An IAM user is an identity that can have long-term credentials. A role is an assumable identity that provides temporary credentials to a trusted principal.

**3. What is an IAM policy?**  
A policy is a JSON permissions document containing statements such as `Effect`, `Action`, `Resource` and, where applicable, `Condition`.

**4. What is the difference between a trust policy and a permissions policy?**  
A trust policy defines who or what can assume a role. A permissions policy defines what the role can do after it is assumed.

**5. What is an instance profile?**  
An instance profile is the container through which an IAM role is attached to an EC2 instance.

**6. How do you give an EC2 instance permission to read from S3 using Terraform?**  
Create an IAM role trusted by EC2, create a least-privilege S3 read policy, attach the policy to the role, create an instance profile, and set `iam_instance_profile` on the EC2 resource or launch template.

**7. Why should you avoid hardcoding AWS access keys on EC2?**  
Long-lived keys can leak and are difficult to rotate safely. An instance role provides temporary credentials and avoids storing static keys on the server.

### S3

**8. What is Amazon S3?**  
S3 is object storage. Objects are stored in buckets and identified by keys.

**9. What is S3 versioning?**  
Versioning preserves multiple versions of an object. It can help recover from accidental overwrites or deletes, but it does not prevent deletion and may increase storage costs.

**10. How do you enable versioning using Terraform?**  
Use `aws_s3_bucket_versioning` and set `versioning_configuration { status = "Enabled" }`.

**11. How do you enable encryption on an S3 bucket?**  
Use `aws_s3_bucket_server_side_encryption_configuration`, selecting an appropriate algorithm such as `AES256` for SSE-S3 or a KMS key for SSE-KMS.

**12. How do you block public access to an S3 bucket?**  
Use `aws_s3_bucket_public_access_block` and enable all four block/restrict settings. Also review bucket policies and ACL-related configuration.

**13. Does `s3:GetObject` permission allow listing a bucket?**  
No. `s3:GetObject` applies to object ARNs. Listing requires `s3:ListBucket` on the bucket ARN.

### EBS

**14. What is Amazon EBS?**  
EBS is persistent block storage that can be attached to EC2 instances as virtual disks.

**15. What is the difference between EBS and S3?**  
EBS is block storage commonly used as an EC2 disk. S3 is object storage accessed through service APIs.

**16. Can an EBS volume be attached to an EC2 instance in a different Availability Zone?**  
A standard EBS volume must be attached to an instance in the same Availability Zone.

**17. Does Terraform attachment automatically format and mount an EBS volume?**  
No. Terraform can create and attach the volume, but filesystem creation and mounting inside the operating system require OS-level commands or configuration management.

### Load Balancers

**18. What is a load balancer?**  
A load balancer distributes incoming traffic across healthy registered targets.

**19. What is the difference between ALB and NLB?**  
ALB works at Layer 7 and supports HTTP/HTTPS-aware routing such as host- and path-based rules. NLB works at Layer 4 and handles TCP, UDP and TLS traffic.

**20. What are a listener and target group?**  
A listener accepts traffic on a configured protocol and port and applies a default action or rules. A target group defines the targets and health checks to which traffic can be forwarded.

**21. Why does an ALB commonly use subnets in at least two Availability Zones?**  
An internet-facing ALB requires subnets in at least two AZs, supporting availability across zones.

**22. Why might ALB targets be unhealthy?**  
The application may not be running, the health-check path or port may be wrong, the target security group may not allow traffic from the ALB security group, or the application may return an unexpected status code.

### Auto Scaling Groups

**23. What is an Auto Scaling Group?**  
An ASG manages a group of EC2 instances and maintains capacity within configured minimum and maximum limits.

**24. What are `min_size`, `desired_capacity` and `max_size`?**  
They define the lower capacity boundary, target capacity and upper capacity boundary respectively.

**25. What is a Launch Template?**  
A Launch Template defines instance launch settings such as AMI, instance type, security groups, storage and user data.

**26. Does setting `min_size`, `desired_capacity` and `max_size` automatically enable CPU-based scaling?**  
No. Those settings define capacity limits and target capacity. You need a scaling policy, such as target tracking, to scale based on metrics.

**27. What is the benefit of connecting an ASG to an ALB target group?**  
Instances launched by the ASG can be registered with the target group and receive traffic when healthy. Terminated instances are deregistered.

### RDS

**28. What is Amazon RDS?**  
RDS is a managed relational database service supporting several database engines.

**29. What is a DB subnet group?**  
It is a collection of subnets used by RDS to place database resources in a VPC. Production designs generally provide private subnets across multiple AZs.

**30. Why should an RDS database normally be private?**  
A private database is not directly reachable from the public internet. Application access can be limited through private networking and security-group rules.

**31. What does `publicly_accessible = false` do?**  
It configures the RDS instance not to have a publicly accessible endpoint. Network routing and security groups must still be configured correctly.

**32. What is the difference between RDS and a database installed on EC2?**  
RDS is managed by AWS, which provides managed capabilities such as backups and maintenance options. On EC2, you manage the operating system, database installation, patching, backups and much of the operational work.

**33. Why are database credentials sensitive in Terraform?**  
Credentials can be present in configuration inputs, plan files and Terraform state. Marking a variable `sensitive` redacts some CLI output but does not encrypt or remove the value from state.

### VPC Endpoints

**34. What is a VPC endpoint?**  
A VPC endpoint provides private connectivity from a VPC to supported AWS services without requiring traffic to traverse the public internet.

**35. What is the difference between Gateway and Interface endpoints?**  
Gateway endpoints are used for S3 and DynamoDB and integrate with route tables. Interface endpoints use PrivateLink and create network interfaces in selected subnets for supported services.

**36. Does an S3 VPC endpoint automatically grant S3 access?**  
No. It provides a network path. IAM policies, bucket policies and endpoint policies still control authorization.

**37. What is the difference between NAT Gateway and an S3 Gateway Endpoint?**  
A NAT Gateway provides outbound internet connectivity for private subnet resources. An S3 Gateway Endpoint provides private connectivity specifically to S3.

---

## Part 2 – Scenario-based questions and answers

### Scenario 1: An EC2 application needs to download files from S3. How would you configure access?

**Answer:**
1. Create an IAM role with an EC2 trust policy.
2. Create a policy granting only the required S3 actions on the required bucket or object ARNs.
3. Attach the policy to the role.
4. Create an instance profile and attach it to EC2 or the Launch Template.
5. Verify access from the instance without storing static access keys.

### Scenario 2: Your application can read an S3 object if given its key, but cannot list the bucket. Why?

**Answer:** The policy may grant `s3:GetObject` on object ARNs but not `s3:ListBucket` on the bucket ARN. Add `s3:ListBucket` only if listing is actually required.

### Scenario 3: A user accidentally overwrites an object in S3. How can you recover it?

**Answer:** If versioning was enabled before the overwrite, retrieve or restore the previous object version. Versioning is a recovery aid, not a complete backup strategy; consider lifecycle and replication requirements too.

### Scenario 4: Your S3 bucket must not be public. What would you configure?

**Answer:** Enable all four S3 Block Public Access settings, avoid public ACLs and policies, and review bucket policies and account-level public access settings.

### Scenario 5: You created an EBS volume, but Terraform reports an attachment error. What would you check?

**Answer:** Confirm the volume and EC2 instance are in the same AZ, verify the volume is available and the device name is valid, and check whether the volume is already attached elsewhere.

### Scenario 6: An EBS volume is attached, but no filesystem is visible in Linux. Why?

**Answer:** Attachment only exposes a block device. The operating system may still need to identify the device, partition it if required, create a filesystem and mount it.

### Scenario 7: ALB shows targets as unhealthy. What would you troubleshoot?

**Answer:**
- Confirm the application is running and listening on the target port.
- Verify the health-check path and expected response code.
- Ensure the target security group allows inbound traffic from the ALB security group.
- Check application logs, OS firewall, NACLs and routing.
- Confirm the target is registered in the correct target group.

### Scenario 8: Users can reach the ALB, but requests time out when forwarded to EC2. What could be wrong?

**Answer:** The ALB-to-target path may be blocked. Check target registration, target health, listener forwarding, application port, target security-group inbound rule and application process.

### Scenario 9: You configured an ASG with minimum 2, desired 2 and maximum 5. Will it automatically scale when CPU reaches 80%?

**Answer:** No. Those values define capacity bounds and desired capacity. Configure a target-tracking or step-scaling policy and the required metric/alarm behavior.

### Scenario 10: An ASG instance is terminated and replaced. How can the replacement receive ALB traffic?

**Answer:** Connect the ASG to the ALB target group. The ASG registers launched instances and deregisters terminated ones. The target must pass health checks before it receives normal traffic.

### Scenario 11: Your application instances are in private subnets and need to connect to RDS. How would you secure it?

**Answer:** Keep RDS private. Configure the DB security group to allow the database port only from the application security group. Ensure VPC routing is in place. Do not open the DB port to `0.0.0.0/0`.

### Scenario 12: Terraform state contains an RDS password. Is marking the variable `sensitive = true` enough?

**Answer:** No. Sensitive marking mainly redacts CLI display. Secure the state backend with encryption, strict IAM access, versioning and appropriate locking; protect plan files and use a secrets manager or secure secret injection process.

### Scenario 13: A private EC2 instance needs to access S3 but should not use a NAT Gateway for that traffic. What can you do?

**Answer:** Create an S3 Gateway VPC endpoint and associate it with the private subnet route tables. Check IAM, bucket and endpoint policies. The endpoint only provides connectivity; it does not grant permissions.

### Scenario 14: A VPC endpoint exists, but the application still receives AccessDenied from S3. Why?

**Answer:** The network path is not the same as authorization. Check the EC2 role's IAM policy, bucket policy, endpoint policy, object ownership/encryption requirements and the exact bucket/object ARN.

### Scenario 15: You need both application internet access and private S3 access. What architecture would you use?

**Answer:** Use a NAT Gateway for general outbound internet traffic and an S3 Gateway Endpoint for S3 traffic. Ensure route tables and policies are configured correctly. Compare costs and requirements before deployment.

---

## Part 3 – Practical coding questions

### Coding question 1: Create an EC2 IAM role

Expected components:
- `aws_iam_role` with EC2 trust policy.
- `aws_iam_policy` with narrowly scoped permissions.
- `aws_iam_role_policy_attachment`.
- `aws_iam_instance_profile`.
- `iam_instance_profile` argument in `aws_instance` or `aws_launch_template`.

### Coding question 2: Create a secure S3 bucket

Expected components:
- `aws_s3_bucket`
- `aws_s3_bucket_versioning`
- `aws_s3_bucket_server_side_encryption_configuration`
- `aws_s3_bucket_public_access_block`

### Coding question 3: Create an ALB

Expected components:
- `aws_lb`
- `aws_lb_target_group`
- `aws_lb_listener`
- Two suitable subnets in separate AZs for an internet-facing ALB.
- Security-group rules allowing client traffic to ALB and ALB-to-target traffic.

### Coding question 4: Create an Auto Scaling Group

Expected components:
- `aws_launch_template`
- `aws_autoscaling_group`
- Private subnet IDs across AZs.
- Target group association.
- A separate scaling policy if metric-based scaling is required.

### Coding question 5: Create a private RDS database

Expected components:
- `aws_db_subnet_group`
- `aws_db_instance`
- Private subnets in multiple AZs.
- DB security group allowing only the application tier.
- Secure credential handling, backups and deletion safeguards.

### Coding question 6: Create an S3 Gateway Endpoint

Expected components:
- `aws_vpc_endpoint`
- Correct regional S3 service name.
- `vpc_endpoint_type = "Gateway"`.
- Private route table IDs.
- Appropriate IAM, bucket and endpoint policies.

---

## Part 4 – Quick revision table

| Topic | Remember |
|---|---|
| IAM role | Assumable identity that provides temporary credentials |
| Trust policy | Defines who can assume the role |
| Permissions policy | Defines allowed or denied actions |
| Instance profile | Attaches an IAM role to EC2 |
| S3 | Object storage: bucket, object, key |
| S3 versioning | Preserves object versions |
| S3 encryption | Protects stored objects |
| EBS | Persistent block storage for EC2 |
| ALB | Layer 7 HTTP/HTTPS load balancing |
| NLB | Layer 4 network load balancing |
| Listener | Accepts traffic on a port/protocol |
| Target group | Targets and health-check configuration |
| ASG | Maintains EC2 capacity |
| Launch Template | Defines EC2 launch settings |
| RDS | Managed relational database |
| DB subnet group | Subnets where RDS can place resources |
| VPC endpoint | Private connectivity to supported AWS services |
| Gateway endpoint | S3 and DynamoDB |
| Interface endpoint | PrivateLink-based network interfaces |

## Part 5 – Day 07 completion checklist

- [ ] Explain IAM users, groups, roles, policies and instance profiles.
- [ ] Create an EC2 role and attach a least-privilege policy.
- [ ] Explain S3 buckets, objects, keys, versioning and encryption.
- [ ] Create a private S3 bucket with versioning and encryption.
- [ ] Explain EBS and attach a volume to an EC2 instance.
- [ ] Explain ALB vs NLB and listener vs target group.
- [ ] Create an ALB listener and target group.
- [ ] Explain ASG capacity settings and Launch Templates.
- [ ] Explain why scaling policies are separate from ASG capacity settings.
- [ ] Explain RDS subnet groups and private DB security.
- [ ] Explain Gateway vs Interface VPC endpoints.
- [ ] Troubleshoot at least three scenarios without looking at notes.

**Practice safety:** Run `terraform plan` before `apply`. Check AWS pricing and destroy lab resources when finished. Verify that no billable resources remain.

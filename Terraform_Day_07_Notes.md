# Terraform Day 07 – AWS Services with Terraform

## 1. Learning objectives

By the end of this lesson, you should understand how Terraform provisions and connects these AWS services:

- IAM roles and policies
- Amazon S3
- Amazon EBS
- Elastic Load Balancing (ALB, NLB and GWLB)
- EC2 Auto Scaling Groups
- Amazon RDS
- VPC endpoints

The examples are learning templates. Review and adapt names, ARNs, subnet IDs, AMI IDs, engine versions and security rules before applying them.

---

## 2. IAM – Identity and Access Management

### What is IAM?

AWS Identity and Access Management (IAM) controls **who can access AWS resources and what actions they can perform**.

Important IAM components:

| Component | Purpose |
|---|---|
| User | Identity generally used by a person or application requiring long-term credentials |
| Group | Collection of IAM users; permissions can be assigned to the group |
| Role | Assumable identity that provides temporary credentials |
| Policy | JSON document defining permissions |
| Instance profile | Container that allows an EC2 instance to receive an IAM role |

### Why attach an IAM role to EC2?

Suppose an EC2 application needs to read files from S3. Avoid storing AWS access keys inside the EC2 instance or application configuration. Attach an IAM role to the instance. The instance can then obtain temporary credentials through the instance profile.

### Terraform example: IAM role for EC2

```hcl
resource "aws_iam_role" "ec2_s3_role" {
  name = "ec2-s3-read-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}
```

The trust policy answers: **who is allowed to assume this role?** Here, the EC2 service can assume it.

### Create a least-privilege S3 read policy

```hcl
resource "aws_iam_policy" "s3_read_policy" {
  name = "read-specific-s3-bucket"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject"]
        Resource = "arn:aws:s3:::my-unique-bucket-name/*"
      }
    ]
  })
}
```

This policy permits reading objects in the bucket. It does **not** grant `s3:ListBucket`; add that separately on the bucket ARN if listing is required.

### Attach policy and create instance profile

```hcl
resource "aws_iam_role_policy_attachment" "attach_s3_read" {
  role       = aws_iam_role.ec2_s3_role.name
  policy_arn = aws_iam_policy.s3_read_policy.arn
}

resource "aws_iam_instance_profile" "ec2_profile" {
  name = "ec2-s3-instance-profile"
  role = aws_iam_role.ec2_s3_role.name
}
```

Attach it to EC2:

```hcl
resource "aws_instance" "app" {
  ami                  = var.ami_id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.ec2_profile.name
}
```

**Permission flow:** EC2 instance → instance profile → IAM role → attached policy → permitted AWS API actions.

### IAM best practices

- Follow least privilege: grant only the required actions and resources.
- Prefer IAM roles and temporary credentials over long-lived access keys.
- Do not hardcode access keys in `.tf` files or commit secrets to GitHub.
- Separate trust policies (who can assume a role) from permission policies (what the role can do).
- Review policies carefully before applying.

---

## 3. Amazon S3

### What is S3?

Amazon Simple Storage Service (S3) is AWS object storage. Data is stored as objects inside buckets.

- **Bucket:** container for objects; bucket names must be globally unique within the S3 partition.
- **Object:** the stored data.
- **Key:** the object's name/path within a bucket.

Common uses include backups, logs, static assets, application files and Terraform remote state.

### Create an S3 bucket

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "replace-with-a-globally-unique-bucket-name"

  tags = {
    Name        = "application-bucket"
    Environment = "dev"
  }
}
```

### Enable versioning

```hcl
resource "aws_s3_bucket_versioning" "app_bucket" {
  bucket = aws_s3_bucket.app_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

Versioning preserves multiple versions of an object. It helps recover from accidental overwrites or deletes, but it does not make deletion impossible and old versions can incur storage charges.

### Enable server-side encryption

```hcl
resource "aws_s3_bucket_server_side_encryption_configuration" "app_bucket" {
  bucket = aws_s3_bucket.app_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

This example enables SSE-S3 encryption. KMS-based encryption can be configured when customer-managed key control or other requirements apply.

### Block public access

```hcl
resource "aws_s3_bucket_public_access_block" "app_bucket" {
  bucket = aws_s3_bucket.app_bucket.id

  block_public_acls       = true
  ignore_public_acls      = true
  block_public_policy     = true
  restrict_public_buckets = true
}
```

Keep buckets private unless public access is explicitly required and has been reviewed.

---

## 4. Amazon EBS – Elastic Block Store

### What is EBS?

EBS provides persistent block storage volumes for EC2 instances. Think of it as a virtual disk attached to an EC2 instance.

| EBS | S3 |
|---|---|
| Block storage | Object storage |
| Commonly attached to EC2 | Accessed through S3 APIs |
| Suitable for filesystems, boot/data disks and databases | Suitable for objects, backups, media and logs |

### Create an EBS volume

```hcl
resource "aws_ebs_volume" "app_data" {
  availability_zone = "ap-south-1a"
  size              = 10
  type              = "gp3"

  tags = {
    Name = "app-data-volume"
  }
}
```

### Attach the volume to EC2

```hcl
resource "aws_volume_attachment" "app_data" {
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.app_data.id
  instance_id = aws_instance.app.id
}
```

Important points:

- The EBS volume and EC2 instance must be in the same Availability Zone.
- Attaching the volume does not automatically create a filesystem or mount it inside the operating system.
- Formatting and mounting are operating-system tasks.
- Take snapshots or use an appropriate backup strategy for important data.
- Understand deletion and `prevent_destroy` implications before managing production volumes.

---

## 5. Elastic Load Balancing

A load balancer distributes incoming traffic across registered targets such as EC2 instances.

### Types of load balancers

| Type | Layer / traffic | Typical use |
|---|---|---|
| Application Load Balancer (ALB) | Layer 7: HTTP/HTTPS | Web applications, host/path-based routing |
| Network Load Balancer (NLB) | Layer 4: TCP/UDP/TLS | High-performance network traffic and static IP use cases |
| Gateway Load Balancer (GWLB) | Layer 3 | Deploying and scaling network virtual appliances |

### ALB building blocks

1. **Load balancer:** receives client traffic.
2. **Listener:** checks for connection requests on a protocol and port.
3. **Listener rule:** optionally routes based on host/path or other supported conditions.
4. **Target group:** identifies targets and health-check settings.
5. **Targets:** EC2 instances, IP addresses or other supported target types.

### Terraform example: ALB

This is a partial example. It assumes that `aws_subnet.public_a`, `aws_subnet.public_b` and `aws_security_group.alb` already exist.

```hcl
resource "aws_lb" "app" {
  name               = "app-alb"
  load_balancer_type = "application"
  internal           = false

  subnets         = [aws_subnet.public_a.id, aws_subnet.public_b.id]
  security_groups = [aws_security_group.alb.id]
}

resource "aws_lb_target_group" "app" {
  name     = "app-targets"
  port     = 8080
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    path                = "/health"
    protocol            = "HTTP"
    matcher             = "200-399"
    interval            = 30
    healthy_threshold   = 2
    unhealthy_threshold = 3
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

For an internet-facing ALB, use suitable public subnets in at least two Availability Zones. Configure the ALB security group to allow the intended client traffic, and configure target security groups to accept the application port **from the ALB security group**. Register targets directly or connect an Auto Scaling Group to the target group.

---

## 6. Auto Scaling Group (ASG)

### What is an ASG?

An EC2 Auto Scaling Group maintains a desired number of EC2 instances and can add or remove instances according to configured scaling policies and health checks.

Important settings:

- `min_size`: minimum number of instances.
- `desired_capacity`: target number of instances.
- `max_size`: maximum number of instances.
- Launch Template: defines how instances are launched.
- Health checks: help identify unhealthy instances.
- Scaling policies: define when and how capacity changes.
- Target group attachment: registers instances with a load balancer target group.

### Launch Template example

```hcl
resource "aws_launch_template" "app" {
  name_prefix   = "app-template-"
  image_id      = var.ami_id
  instance_type = "t3.micro"

  vpc_security_group_ids = [aws_security_group.app.id]

  tag_specifications {
    resource_type = "instance"

    tags = {
      Name = "app-instance"
    }
  }
}
```

### Auto Scaling Group example

```hcl
resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  min_size            = 2
  desired_capacity    = 2
  max_size             = 4
  vpc_zone_identifier = [
    aws_subnet.private_a.id,
    aws_subnet.private_b.id
  ]

  target_group_arns = [aws_lb_target_group.app.arn]

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  health_check_type = "ELB"
}
```

This defines capacity boundaries and connects the group to a target group. It does **not**, by itself, create CPU-based scaling. A separate scaling policy and metric/alarm configuration (or a target-tracking policy) is required.

---

## 7. Amazon RDS

### What is RDS?

Amazon Relational Database Service (RDS) is a managed relational database service. AWS manages much of the underlying database infrastructure and routine operational work.

Common engines include PostgreSQL, MySQL, MariaDB, Oracle, SQL Server and Amazon Aurora.

### RDS vs database installed on EC2

| RDS | Database on EC2 |
|---|---|
| Managed database service | You manage the database software and OS |
| AWS provides managed maintenance capabilities | You manage patching and maintenance |
| Supports managed backups and recovery features | You design and operate backup processes |
| Less OS-level control | More OS and software control |

### DB subnet group

An RDS DB subnet group identifies the subnets in which RDS can place database resources. For resilient deployments, provide private subnets in multiple Availability Zones.

```hcl
resource "aws_db_subnet_group" "app" {
  name = "app-db-subnets"

  subnet_ids = [
    aws_subnet.private_db_a.id,
    aws_subnet.private_db_b.id
  ]
}
```

### RDS instance example

```hcl
resource "aws_db_instance" "app" {
  identifier             = "app-database"
  engine                 = "mysql"
  instance_class         = "db.t3.micro"
  allocated_storage      = 20
  storage_type           = "gp3"

  db_name                = "appdb"
  username               = var.db_username
  password               = var.db_password

  db_subnet_group_name   = aws_db_subnet_group.app.name
  vpc_security_group_ids = [aws_security_group.db.id]

  publicly_accessible    = false
  backup_retention_period = 7
  deletion_protection    = true
  skip_final_snapshot    = false
  final_snapshot_identifier = "app-database-final-snapshot"
}
```

This is an illustrative configuration. Select an engine version and instance class supported in your region, and configure credentials securely. Avoid placing plaintext passwords in source control or ordinary `.tfvars` files. Terraform state can contain sensitive values, so secure state storage and access. For a disposable lab, deletion protection and final snapshot settings may need deliberate adjustment; do not copy production safeguards blindly or remove them without understanding the impact.

### RDS security

- Keep the database private (`publicly_accessible = false`) unless there is a reviewed reason otherwise.
- Permit the DB port only from the application tier's security group.
- Use encryption, backups and deletion protection according to requirements.
- Store credentials in a suitable secrets-management system.

---

## 8. VPC Endpoints

### What is a VPC endpoint?

A VPC endpoint provides private connectivity from a VPC to supported AWS services without requiring traffic to traverse the public internet.

### Types

| Endpoint type | Typical services / use |
|---|---|
| Gateway endpoint | S3 and DynamoDB |
| Interface endpoint | Many AWS services through AWS PrivateLink |

### S3 Gateway Endpoint example

```hcl
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.ap-south-1.s3"
  vpc_endpoint_type = "Gateway"

  route_table_ids = [
    aws_route_table.private_a.id,
    aws_route_table.private_b.id
  ]
}
```

A gateway endpoint adds the appropriate route-table integration for the service prefix list.

Important:

- An endpoint provides a network path; it does not automatically grant IAM permissions.
- IAM policies, bucket policies and endpoint policies can all affect access.
- Gateway endpoints for S3 and DynamoDB have no additional endpoint hourly/data-processing charge, while Interface endpoints generally have associated charges. Verify current regional pricing before deploying.

### NAT Gateway vs VPC endpoint

| NAT Gateway | VPC Endpoint |
|---|---|
| Provides outbound internet access for private subnet resources | Provides private access to a supported AWS service |
| Can be used for many internet destinations | Limited to the configured service |
| Has hourly and data-processing charges | Pricing depends on endpoint type |
| Traffic typically exits through an Internet Gateway | Service traffic stays on the AWS network |

---

## 9. How the services fit together

A common three-tier application architecture:

1. **Public tier:** Internet-facing ALB in public subnets across multiple AZs.
2. **Application tier:** EC2 instances in private subnets, managed by an Auto Scaling Group.
3. **Database tier:** RDS in private DB subnets.
4. **Identity:** EC2 instances use an IAM role to access only the AWS services they need.
5. **Storage:** S3 stores application objects, backups or static files; EBS provides instance-attached block storage where required.
6. **Private service access:** VPC endpoints provide private access to supported AWS services such as S3.
7. **Outbound access:** Private instances that need general internet egress may use a NAT Gateway.

### Traffic flow

Client → ALB listener → target group → healthy application EC2 instance → RDS.

The ALB forwards requests to the app tier. The app tier connects to the database using private network routing and narrowly scoped security-group rules.

---

## 10. Practical assignment

Build this in a dedicated Terraform folder and review the plan before applying:

1. Create an IAM role trusted by EC2.
2. Create a least-privilege policy that allows reading objects from one specific S3 bucket.
3. Attach the policy to the role and create an instance profile.
4. Create an S3 bucket with versioning, encryption and public access blocked.
5. Create an EBS volume in the same AZ as a test EC2 instance and attach it.
6. Create an ALB, listener and target group using two public subnets in different AZs.
7. Create a Launch Template and an ASG in private subnets.
8. Connect the ASG to the ALB target group.
9. Create an RDS DB subnet group and private RDS instance.
10. Create an S3 Gateway VPC endpoint for the relevant route tables.

### Validation checklist

- [ ] `terraform fmt`
- [ ] `terraform validate`
- [ ] Review `terraform plan`
- [ ] Confirm IAM trust and permission policies are correct.
- [ ] Confirm S3 public access is blocked and encryption/versioning are enabled.
- [ ] Confirm EBS and EC2 are in the same AZ.
- [ ] Confirm ALB subnets span at least two AZs.
- [ ] Confirm target health checks succeed.
- [ ] Confirm ASG scaling policy exists if automatic metric-based scaling is expected.
- [ ] Confirm RDS is private and only the app tier can reach its port.
- [ ] Confirm endpoint routes and IAM/bucket policies permit the intended S3 access.
- [ ] Destroy lab resources when finished and verify no billable resources remain.

## 11. Important reminders

- Replace example bucket names with globally unique names.
- Replace `var.ami_id` with a valid AMI for the selected region.
- Use valid subnet IDs, Availability Zones, engine versions and instance classes.
- Never commit credentials, Terraform state or sensitive plan files to a public repository.
- A healthy ALB target requires an application that is actually running and responding on the configured port/path.
- An ASG's min/desired/max values do not create a scaling policy automatically.
- EBS attachment does not format or mount a filesystem.
- VPC endpoints do not bypass IAM or resource policies.
- Review AWS pricing before applying. ALB, NAT Gateway, EC2, RDS, EBS, snapshots and public IPv4 resources may incur charges.

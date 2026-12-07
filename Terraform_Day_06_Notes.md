# Terraform Day 06 -- Private Networking and Multi-Tier AWS Architecture

## Learning objectives

-   Understand public and private subnets.
-   Configure NAT Gateway, Elastic IP and private route tables.
-   Launch EC2 in a private subnet.
-   Control web, application and database tier traffic with Security
    Groups.
-   Understand multi-AZ architecture and troubleshoot private
    connectivity.

## 1. Architecture overview

Day 05 created a VPC, public subnet, Internet Gateway (IGW), public
route table, Security Group and EC2 instance. Day 06 extends that design
by placing internal application and database resources in private
subnets.

``` text
                         INTERNET
                            |
                     Internet Gateway
                            |
                 +----------+----------+
                 |                     |
             Public AZ-A           Public AZ-B
                 |                     |
                 +--- Load Balancer ---+
                            |
                 +----------+----------+
                 |                     |
          Private App A          Private App B
                 |                     |
              App EC2               App EC2
                 |                     |
                 +----------+----------+
                            |
                     Private Database
```

Outbound internet path for a private instance:

``` text
Private EC2 -> Private Route Table -> NAT Gateway
           -> Public Route Table -> Internet Gateway -> Internet
```

A NAT Gateway does not make private instances directly reachable from
the internet.

## 2. Public vs private subnets

A subnet is public when its associated route table has a route to an
Internet Gateway for internet-bound traffic. A private subnet has no
direct route to an Internet Gateway.

  Subnet          CIDR             AZ              Purpose
  --------------- ---------------- --------------- -------------------------
  Public A        `10.0.1.0/24`    `ap-south-1a`   Public-facing resources
  Public B        `10.0.2.0/24`    `ap-south-1b`   Public-facing resources
  Private app A   `10.0.11.0/24`   `ap-south-1a`   Application
  Private app B   `10.0.12.0/24`   `ap-south-1b`   Application
  Private DB A    `10.0.21.0/24`   `ap-south-1a`   Database
  Private DB B    `10.0.22.0/24`   `ap-south-1b`   Database

All subnet ranges must fit within the VPC CIDR and must not overlap.

### Terraform: private subnets

``` hcl
resource "aws_subnet" "private_a" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.11.0/24"
  availability_zone       = "ap-south-1a"
  map_public_ip_on_launch = false

  tags = {
    Name = "private-subnet-a"
  }
}

resource "aws_subnet" "private_b" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.12.0/24"
  availability_zone       = "ap-south-1b"
  map_public_ip_on_launch = false

  tags = {
    Name = "private-subnet-b"
  }
}
```

`map_public_ip_on_launch = false` prevents automatic public IPv4
assignment for eligible instances. It does not itself make a subnet
private; routing determines that.

## 3. NAT Gateway

NAT means Network Address Translation. A public NAT Gateway lets
instances in private subnets initiate connections to external
destinations, such as the internet, without allowing unsolicited inbound
internet connections to those private instances.

Typical use: a private EC2 instance needs to download OS updates or
install packages but does not have a public IP.

Key points: - A public NAT Gateway is created in a public subnet. - It
uses an Elastic IP. - Its public subnet must have a route to an IGW. -
Private subnet route tables send internet-bound traffic to the NAT
Gateway. - NAT Gateway has hourly and data-processing charges.

### Elastic IP

An Elastic IP is a static public IPv4 address allocated to an AWS
account.

``` hcl
resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name = "nat-eip"
  }
}
```

### NAT Gateway

``` hcl
resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id

  tags = {
    Name = "main-nat-gateway"
  }

  depends_on = [
    aws_internet_gateway.igw
  ]
}
```

`allocation_id` identifies the Elastic IP allocation. `subnet_id`
identifies the public subnet. Ensure the public subnet route to the IGW
is in place before relying on the NAT Gateway for outbound access.

## 4. Private route table

A route table directs traffic from its associated subnet.

  Route table   Destination   Target
  ------------- ------------- ------------------
  Public        VPC CIDR      local
  Public        `0.0.0.0/0`   Internet Gateway
  Private       VPC CIDR      local
  Private       `0.0.0.0/0`   NAT Gateway

Create the private route table:

``` hcl
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "private-route-table"
  }
}
```

Add the NAT route:

``` hcl
resource "aws_route" "private_nat" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.nat.id
}
```

Associate it with private subnets:

``` hcl
resource "aws_route_table_association" "private_a" {
  subnet_id      = aws_subnet.private_a.id
  route_table_id = aws_route_table.private.id
}

resource "aws_route_table_association" "private_b" {
  subnet_id      = aws_subnet.private_b.id
  route_table_id = aws_route_table.private.id
}
```

For production, consider one NAT Gateway per AZ and route each AZ's
private subnet through its local NAT Gateway. This improves AZ-level
resilience and can reduce cross-AZ traffic, but costs more.

## 5. Public EC2 vs private EC2

  -----------------------------------------------------------------------
  Feature                 Public EC2              Private EC2
  ----------------------- ----------------------- -----------------------
  Subnet                  Public                  Private

  Public IP               Often assigned if       Usually not assigned
                          direct IPv4 access is   
                          needed                  

  Internet route          Through IGW             No direct IGW route

  Outbound internet       Through IGW             Through NAT or VPC
                                                  endpoints, if
                                                  configured

  Common use              Public-facing host or   Application/database
                          bastion                 server
  -----------------------------------------------------------------------

### Terraform: private EC2

``` hcl
resource "aws_instance" "app" {
  ami                         = var.ami_id
  instance_type               = "t3.micro"
  subnet_id                   = aws_subnet.private_a.id
  vpc_security_group_ids      = [aws_security_group.app_sg.id]
  associate_public_ip_address = false

  tags = {
    Name = "private-app-server"
  }
}
```

A private instance can initiate outbound internet connections through
NAT when routes and security rules permit. Administrators can access it
using Systems Manager Session Manager, VPN/private connectivity, or a
carefully secured bastion host.

## 6. Application and database Security Groups

Example design: - Web/load-balancer tier sends application traffic on
TCP 8080. - Application tier connects to MySQL on TCP 3306. - Database
allows traffic only from the application Security Group.

### Application Security Group

``` hcl
resource "aws_security_group" "app_sg" {
  name   = "app-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    description     = "Application traffic from web tier"
    from_port       = 8080
    to_port         = 8080
    protocol        = "tcp"
    security_groups = [aws_security_group.web_sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "app-sg"
  }
}
```

### Database Security Group

``` hcl
resource "aws_security_group" "db_sg" {
  name   = "db-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    description     = "MySQL from application tier"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.app_sg.id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "db-sg"
  }
}
```

The database rule allows MySQL from network interfaces associated with
the application Security Group. Do not expose database port 3306 to
`0.0.0.0/0`. Security Group references control traffic, but routing must
also provide a valid path and the database service must be listening.

## 7. Multi-AZ architecture

An Availability Zone is an isolated location within an AWS Region.
Distributing resources across multiple AZs can reduce the impact of an
AZ failure.

A common design: - Load balancer in public subnets across at least two
AZs. - Application instances in private subnets across multiple AZs. -
Database configured for an appropriate resilient deployment. - Health
checks and sufficient capacity in the remaining AZ.

Multi-AZ placement alone does not guarantee high availability.
Application behavior, data tier, health checks, capacity and failover
must also be designed and tested.

## 8. Suggested project structure

``` text
terraform-day6/
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── vpc.tf
├── public-subnets.tf
├── private-subnets.tf
├── internet-gateway.tf
├── public-route-table.tf
├── nat-gateway.tf
├── private-route-table.tf
├── security-groups.tf
├── ec2.tf
└── outputs.tf
```

Terraform loads all `.tf` files in the same root module. File names are
organizational conventions.

If Day 06 is in a separate directory, include the Day 05 definitions or
adapt references for: - `aws_vpc.main` - `aws_subnet.public` -
`aws_internet_gateway.igw` - `aws_security_group.web_sg`

## 9. Execution workflow

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform show
```

When the lab is no longer needed:

``` bash
terraform destroy
```

Review the plan before applying or destroying resources.
`terraform validate` does not verify AWS credentials, IAM permissions,
quotas, AMI availability or successful resource creation.

## 10. Troubleshooting private connectivity

### Private EC2 cannot download software updates

Check: 1. NAT Gateway is available and in a public subnet. 2. NAT
Gateway has an Elastic IP. 3. Public subnet route table sends
`0.0.0.0/0` to the IGW. 4. Private subnet is associated with the correct
private route table. 5. Private route table sends `0.0.0.0/0` to the NAT
Gateway. 6. Security Group egress and Network ACL rules permit traffic.
7. DNS and operating-system configuration are correct.

### NAT Gateway is available, but private EC2 cannot access the internet

Check the private subnet association and NAT route first. Then check the
NAT Gateway's public subnet route to the IGW, Elastic IP, egress rules,
Network ACLs and DNS.

### Database is accessible from the internet

Check public accessibility, subnet routes and database Security Group
rules. Place it in private subnets and allow its database port only from
the application Security Group.

### How can an administrator access a private EC2 instance?

Use Systems Manager Session Manager, VPN/private connectivity, or a
hardened bastion host. Avoid exposing SSH to the entire internet.

## 11. Practical assignment

Build this network:

  Subnet          CIDR             AZ
  --------------- ---------------- ---------------
  Public A        `10.0.1.0/24`    `ap-south-1a`
  Public B        `10.0.2.0/24`    `ap-south-1b`
  Private app A   `10.0.11.0/24`   `ap-south-1a`
  Private app B   `10.0.12.0/24`   `ap-south-1b`
  Private DB A    `10.0.21.0/24`   `ap-south-1a`
  Private DB B    `10.0.22.0/24`   `ap-south-1b`

Create: 1. One VPC (`10.0.0.0/16`). 2. Two public subnets in separate
AZs. 3. Two private application subnets in separate AZs. 4. Two private
database subnets in separate AZs. 5. One IGW and public route
table/associations. 6. One Elastic IP and one NAT Gateway. 7. Private
route table and associations. 8. Application and database Security
Groups. 9. One private EC2 instance in an application subnet.

One NAT Gateway is sufficient for a learning lab. For production,
evaluate one NAT Gateway per AZ. You do not need to deploy an actual
database to practise the networking and Security Group design.

## 12. Cost and security reminders

-   NAT Gateways incur hourly and data-processing charges.
-   EC2, public IPv4 addresses, load balancers and other AWS resources
    may incur charges.
-   Check current AWS pricing before deploying.
-   Use an AMI valid in the selected Region.
-   Never hardcode AWS credentials.
-   Do not expose SSH or database ports to `0.0.0.0/0`.
-   Review `terraform plan` before applying.
-   Destroy lab resources when no longer needed and verify billable
    resources have been removed.

## 13. Completion checklist

-   [ ] Explain public and private subnets.
-   [ ] Explain NAT Gateway and Elastic IP.
-   [ ] Create a NAT Gateway using Terraform.
-   [ ] Create a private route table and associations.
-   [ ] Explain IGW vs NAT Gateway.
-   [ ] Launch EC2 in a private subnet.
-   [ ] Explain private EC2 outbound internet access.
-   [ ] Create application and database Security Groups.
-   [ ] Explain Security Group-to-Security Group communication.
-   [ ] Explain multi-AZ architecture.
-   [ ] Troubleshoot private instance connectivity.

## Day 07 preview

IAM roles and policies, S3, EBS, Load Balancers, Auto Scaling Groups,
RDS, VPC endpoints and how these services fit into a real-world
architecture.

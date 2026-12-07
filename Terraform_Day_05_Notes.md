# Terraform Day 05 -- AWS Infrastructure with Terraform

## Learning objectives

Create a basic AWS network and EC2 instance using Terraform. Topics:
VPC, CIDR, subnets, Internet Gateway, route tables, Security Groups,
EC2, dependencies, execution workflow and interview scenarios.

## 1. Basic architecture

``` text
Internet
   |
Internet Gateway (IGW)
   |
Public Route Table (0.0.0.0/0 -> IGW)
   |
Public Subnet
   |
Security Group
   |
EC2 Instance
```

A subnet is public when its associated route table has a route to an
Internet Gateway for internet-bound traffic. A public IP alone does not
make a subnet public.

## 2. VPC and CIDR

A Virtual Private Cloud (VPC) is a logically isolated virtual network in
AWS where cloud resources such as EC2 instances, databases and load
balancers can be launched.

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main-vpc"
  }
}
```

CIDR (Classless Inter-Domain Routing) describes an IP address range
using an address and prefix length.

  CIDR              Total IPv4 addresses
  --------------- ----------------------
  `10.0.0.0/16`                   65,536
  `10.0.1.0/24`                      256
  `10.0.1.0/25`                      128

AWS reserves five IPv4 addresses in each subnet, so fewer addresses are
available to resources. Subnet CIDR ranges must fit within the VPC range
and must not overlap.

## 3. Subnets

A subnet is a subdivision of a VPC's IP range. Each subnet belongs to
one Availability Zone.

-   **Public subnet:** Its associated route table has a route to an
    Internet Gateway.
-   **Private subnet:** It has no direct route to an Internet Gateway.
    It may use a NAT Gateway for outbound internet access.

Example public subnet:

``` hcl
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-south-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}
```

`vpc_id` places the subnet in the VPC. `map_public_ip_on_launch = true`
requests automatic public IPv4 assignment for eligible instances. It
does not, by itself, make the subnet public; the route table must
provide a route to an IGW.

## 4. Internet Gateway (IGW)

An Internet Gateway is a horizontally scaled, redundant VPC component
that enables communication between a VPC and the internet when routes,
addressing and security settings are correctly configured.

``` hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "main-igw"
  }
}
```

The VPC reference identifies where the IGW is attached and creates an
implicit Terraform dependency. A VPC can have only one IGW attached at a
time.

Creating an IGW alone does not provide internet connectivity. A route to
it is also required.

## 5. Route tables

A route table contains rules that determine where network traffic from
an associated subnet is directed.

Create a route table:

``` hcl
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "public-route-table"
  }
}
```

Add a default route to the IGW:

``` hcl
resource "aws_route" "internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}
```

`0.0.0.0/0` represents all IPv4 destinations. Associate the route table
with the subnet:

``` hcl
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

The association ensures the subnet uses this route table.

## 6. Security Groups

A Security Group is a stateful virtual firewall associated with network
interfaces and resources such as EC2 instances. It controls inbound and
outbound traffic through allow rules.

Example web Security Group:

``` hcl
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP and restricted SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from administrator IP only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "web-sg"
  }
}
```

Replace `YOUR_PUBLIC_IP/32` with the administrator's actual public IPv4
address. `/32` means one IPv4 address. Do not expose SSH to `0.0.0.0/0`
in a real environment.

This example allows HTTP from anywhere. Restrict access according to the
application's requirements in production.

### Security Group vs Network ACL

  -----------------------------------------------------------------------
  Feature                 Security Group          Network ACL
  ----------------------- ----------------------- -----------------------
  Applies to              Network                 Subnet
                          interface/resource      

  State                   Stateful                Stateless

  Rules                   Allow rules             Allow and deny rules

  Return traffic          Automatically allowed   Must be allowed by the
                          for an allowed          relevant rules
                          connection              

  Evaluation              All applicable rules    Rules evaluated in
                          are considered          number order
  -----------------------------------------------------------------------

## 7. EC2 instance

Amazon Elastic Compute Cloud (EC2) provides virtual servers in AWS.

``` hcl
resource "aws_instance" "web" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.web_sg.id]
  associate_public_ip_address = true

  tags = {
    Name = "terraform-web-server"
  }
}
```

-   `ami`: machine image used to launch the instance.
-   `instance_type`: compute capacity, for example `t3.micro`.
-   `subnet_id`: subnet in which to launch the instance.
-   `vpc_security_group_ids`: Security Groups attached to its network
    interface.
-   `associate_public_ip_address`: requests a public IPv4 address for
    the primary network interface.

AMI IDs are Region-specific. Use a valid AMI in the selected Region.
Opening port 80 does not install or start a web server; the web server
must be installed and running separately.

## 8. Suggested project structure

Terraform loads all `.tf` files in the same root module directory.
Separating resources into files is a convention for maintainability.

``` text
terraform-day5/
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── vpc.tf
├── subnet.tf
├── internet-gateway.tf
├── route-table.tf
├── security-group.tf
├── ec2.tf
└── outputs.tf
```

### providers.tf

``` hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

This provider version constraint is an example. Choose a version
compatible with your project and commit `.terraform.lock.hcl`.

### variables.tf

``` hcl
variable "ami_id" {
  description = "A valid AMI ID in ap-south-1"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

### terraform.tfvars

``` hcl
ami_id        = "REPLACE_WITH_VALID_MUMBAI_AMI_ID"
instance_type = "t3.micro"
```

Replace the AMI placeholder before applying.

### vpc.tf

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main-vpc"
  }
}
```

### subnet.tf

``` hcl
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "ap-south-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}
```

### internet-gateway.tf

``` hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "main-igw"
  }
}
```

### route-table.tf

``` hcl
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "public-route-table"
  }
}

resource "aws_route" "internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

### security-group.tf

``` hcl
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP and restricted SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from administrator IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "web-sg"
  }
}
```

Replace `YOUR_PUBLIC_IP/32` before applying. For a reusable project,
make the administrator CIDR a validated input variable.

### ec2.tf

``` hcl
resource "aws_instance" "web" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.web_sg.id]
  associate_public_ip_address = true

  tags = {
    Name = "terraform-web-server"
  }
}
```

### outputs.tf

``` hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnet_id" {
  value = aws_subnet.public.id
}

output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

## 9. How Terraform understands dependencies

For example:

``` hcl
resource "aws_subnet" "public" {
  vpc_id = aws_vpc.main.id
}
```

Terraform sees the reference to `aws_vpc.main.id` and understands that
the VPC must exist before it can create the subnet. This is an
**implicit dependency**.

References between the route, route table, IGW, subnet, Security Group
and EC2 similarly establish dependencies. Prefer references. Use
`depends_on` only when Terraform cannot infer a required dependency from
an argument reference.

## 10. Terraform execution workflow

Run these commands from the project directory:

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

After a successful apply:

``` bash
terraform output
terraform show
```

When finished practising:

``` bash
terraform destroy
```

Review the plan carefully before applying or destroying resources.

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `terraform init`                    Initializes the directory and
                                      downloads required
                                      providers/modules

  `terraform fmt`                     Formats Terraform configuration
                                      files

  `terraform validate`                Checks configuration syntax and
                                      internal consistency

  `terraform plan`                    Previews proposed infrastructure
                                      changes

  `terraform apply`                   Applies the proposed changes

  `terraform output`                  Displays configured outputs

  `terraform show`                    Displays current state or a saved
                                      plan

  `terraform destroy`                 Plans and applies destruction of
                                      managed resources
  -----------------------------------------------------------------------

`terraform validate` does not prove that AWS credentials, IAM
permissions, quotas, AMI IDs or service availability are correct.

## 11. Troubleshooting scenarios

### EC2 is running, but SSH is not working

Check: 1. Does the instance have a public IPv4 address? 2. Is its subnet
associated with a route table containing `0.0.0.0/0` to the IGW? 3. Is
the IGW attached to the correct VPC? 4. Does the Security Group allow
TCP 22 from your current public IP? 5. Are the key pair, login username
and local network correct? 6. Do network ACL rules permit the traffic?

### EC2 has a public IP but cannot reach the internet

A public IP alone is insufficient. Check the subnet's associated route
table, default route to the IGW, IGW attachment, Security Group egress,
network ACLs and host firewall.

### The IGW exists, but the subnet is not public

The subnet's associated route table needs a route such as `0.0.0.0/0`
pointing to the IGW.

### You need a private database subnet

Create a separate subnet and associate it with a private route table. Do
not add a direct default route to the IGW. Restrict database access
through Security Groups so only the application tier can connect.

### Port 80 is open, but the website does not load

The Security Group only permits traffic. A web server such as Nginx or
Apache must also be installed, configured and running.

### How would you improve availability?

Deploy resources across multiple Availability Zones. A production design
might use a load balancer in public subnets and application instances in
private subnets across multiple AZs. A single EC2 instance in one AZ is
not highly available.

## 12. Interview questions and answers

1.  **What is a VPC?** A logically isolated virtual network in AWS where
    cloud resources are launched.
2.  **What is CIDR?** A notation describing an IP range, such as
    `10.0.0.0/16`.
3.  **What is a subnet?** A range of IP addresses within a VPC; each
    subnet belongs to one Availability Zone.
4.  **What makes a subnet public?** Its associated route table has a
    route to an Internet Gateway for internet-bound traffic. Public
    addressing and suitable security rules are also needed for direct
    IPv4 internet communication.
5.  **What makes a subnet private?** It has no direct route to an
    Internet Gateway; it may use a NAT Gateway for outbound internet
    access.
6.  **What is an Internet Gateway?** A VPC component that enables
    internet communication when routes and addressing are configured
    correctly.
7.  **Is creating an IGW enough for internet access?** No. It must be
    attached to the VPC, and the subnet's route table must have a route
    to it. Addressing and security settings must also permit traffic.
8.  **What is a route table?** A set of rules that determines where
    network traffic is directed.
9.  **What does `0.0.0.0/0` mean?** All IPv4 destinations; it is
    commonly used as a default route.
10. **What is a route table association?** It associates a route table
    with a subnet.
11. **What is a Security Group?** A stateful virtual firewall
    controlling inbound and outbound traffic for network
    interfaces/resources.
12. **Are Security Groups stateful?** Yes. Return traffic for an allowed
    connection is automatically permitted.
13. **Security Group vs Network ACL?** A Security Group applies to
    network interfaces/resources and is stateful. A Network ACL applies
    at the subnet boundary and is stateless, with numbered allow and
    deny rules.
14. **Why use `vpc_id` in a subnet?** It specifies the VPC in which the
    subnet is created.
15. **What is an AMI?** An Amazon Machine Image used as a template to
    launch EC2. AMI IDs are Region-specific.
16. **How do you attach a Security Group to EC2?** Use
    `vpc_security_group_ids` in the `aws_instance` resource.
17. **How does Terraform know to create the VPC before the subnet?** The
    reference to `aws_vpc.main.id` creates an implicit dependency.
18. **What does `map_public_ip_on_launch` do?** It requests automatic
    public IPv4 assignment for eligible instances; it does not create an
    IGW route or independently make the subnet public.
19. **Does a public IP guarantee internet access?** No. Routes, IGW
    attachment, security rules and host configuration must also permit
    traffic.
20. **Does allowing port 80 install a web server?** No. It only permits
    network traffic; the web server must be installed and running
    separately.

## 13. Day 05 practical checklist

-   [ ] Explain what a VPC is.
-   [ ] Explain CIDR notation and subnet ranges.
-   [ ] Create a VPC using Terraform.
-   [ ] Create a public subnet.
-   [ ] Explain public vs private subnets.
-   [ ] Create and attach an Internet Gateway.
-   [ ] Create a route table and default route to the IGW.
-   [ ] Associate the route table with the public subnet.
-   [ ] Create a Security Group with restricted SSH and HTTP rules.
-   [ ] Launch an EC2 instance in the subnet.
-   [ ] Explain implicit dependencies from resource references.
-   [ ] Run `init`, `fmt`, `validate`, `plan`, `apply` and `destroy`.
-   [ ] Troubleshoot an EC2 instance that cannot be reached.

## 14. Cost and security reminders

-   AWS resources can incur charges. Check current pricing before
    creating infrastructure.
-   NAT Gateways, load balancers, public IPv4 addresses, EC2 instances
    and other services may incur charges.
-   Destroy practice resources when no longer needed, then verify in AWS
    that billable resources have been removed.
-   Never hardcode AWS access keys in Terraform files or commit them to
    GitHub.
-   Do not commit Terraform state or plan files to a public repository;
    they can contain sensitive information.
-   Restrict SSH to trusted IP ranges.
-   Use an AMI valid in the selected Region.
-   Review `terraform plan` before applying changes.

## Day 06 preview

Day 06 covers private subnets, NAT Gateway, private route tables,
multiple Availability Zones, public and private EC2 instances,
application-tier/database-tier Security Group communication, and a basic
multi-tier AWS network architecture.

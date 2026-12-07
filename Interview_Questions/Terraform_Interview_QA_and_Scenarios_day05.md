# Terraform Interview Preparation -- Questions, Answers and Scenarios

## Coverage: Terraform fundamentals through Day 05 (AWS VPC, networking and EC2)

This document is designed for interview revision. Answers are concise
enough to speak in an interview, with practical examples where useful.

------------------------------------------------------------------------

# Part 1 -- Terraform Fundamentals

## 1. What is Terraform?

Terraform is an open-source Infrastructure as Code (IaC) tool developed
by HashiCorp. It allows us to define, provision and manage
infrastructure using declarative configuration files written in
HashiCorp Configuration Language (HCL).

## 2. What is Infrastructure as Code?

Infrastructure as Code means managing infrastructure through code
instead of manually creating resources through a graphical console. It
makes infrastructure repeatable, version-controlled, reviewable and
easier to automate.

## 3. What are the benefits of Terraform?

-   Automates infrastructure provisioning.
-   Provides repeatable and consistent deployments.
-   Supports multiple cloud and infrastructure providers.
-   Allows infrastructure configuration to be stored in version control.
-   Creates an execution plan before applying changes.
-   Tracks managed resources through state.

## 4. Is Terraform declarative or imperative?

Terraform is primarily declarative. We describe the desired end state,
and Terraform determines the actions required to move the real
infrastructure towards that state.

## 5. What is HCL?

HCL stands for HashiCorp Configuration Language. It is Terraform's
primary configuration language. It uses blocks, arguments and
expressions to describe infrastructure.

Example:

``` hcl
resource "aws_s3_bucket" "app" {
  bucket = "example-unique-bucket-name"
}
```

## 6. What is a Terraform provider?

A provider is a plugin that allows Terraform to interact with an API,
such as AWS, Azure, Google Cloud or Kubernetes. Providers expose
resource types and data sources.

## 7. What is a Terraform resource?

A resource represents an infrastructure object that Terraform manages,
such as an EC2 instance, VPC, subnet or S3 bucket.

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

Here, `aws_instance` is the resource type and `web` is the local
resource name.

## 8. What is the difference between a provider and a resource?

A provider connects Terraform to a platform/API and defines the resource
types available. A resource represents an individual object managed
through that provider.

## 9. What is the Terraform workflow?

The common workflow is:

1.  Write configuration.
2.  Run `terraform init`.
3.  Run `terraform fmt`.
4.  Run `terraform validate`.
5.  Run `terraform plan`.
6.  Review the plan.
7.  Run `terraform apply`.
8.  Review outputs and state.
9.  Run `terraform destroy` when the practice infrastructure is no
    longer needed.

## 10. Explain important Terraform commands.

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `terraform version`                 Displays the installed Terraform
                                      version

  `terraform init`                    Initializes the working directory
                                      and installs providers/modules

  `terraform fmt`                     Formats Terraform files

  `terraform validate`                Validates configuration syntax and
                                      internal consistency

  `terraform plan`                    Previews proposed changes

  `terraform apply`                   Applies proposed changes

  `terraform destroy`                 Destroys managed infrastructure

  `terraform show`                    Displays state or a saved plan

  `terraform output`                  Displays configured outputs

  `terraform state list`              Lists resource addresses in state

  `terraform providers`               Shows provider requirements
  -----------------------------------------------------------------------

## 11. What happens during `terraform init`?

Terraform initializes the working directory, downloads the required
provider plugins and modules, configures the backend when applicable,
and creates or updates the dependency lock file.

## 12. What is the purpose of `terraform plan`?

It compares the configuration with the current state and the real
infrastructure information available through the provider, then shows
the actions Terraform proposes. It lets us review changes before
applying them.

## 13. Does `terraform validate` check whether AWS resources can be created?

No. It checks configuration syntax and internal consistency. It does not
guarantee valid AWS credentials, IAM permissions, service quotas, AMI
availability or successful resource creation.

## 14. What is Terraform state?

Terraform state is a data file that records the mapping between
Terraform resource addresses and real infrastructure objects, along with
attributes Terraform needs to manage them.

## 15. Why does Terraform need state?

State helps Terraform: - Map configuration resources to real
infrastructure. - Determine what has changed. - Track resource IDs and
attributes. - Calculate proposed changes efficiently. - Manage
dependencies between resources.

## 16. What is the difference between Terraform and Ansible?

Terraform is commonly used to provision and manage infrastructure.
Ansible is commonly used for configuration management and application or
operating-system automation. They can be used together: Terraform
creates infrastructure, and Ansible configures it.

------------------------------------------------------------------------

# Part 2 -- Terraform Configuration, Variables and Outputs

## 17. What are the main Terraform configuration files?

Common file names include:

  File                 Typical purpose
  -------------------- ----------------------------------------
  `main.tf`            Main resource definitions
  `providers.tf`       Terraform and provider configuration
  `variables.tf`       Input variable declarations
  `terraform.tfvars`   Variable values
  `outputs.tf`         Output declarations
  `locals.tf`          Local values
  `versions.tf`        Terraform/provider version constraints

These names are conventions, not mandatory. Terraform loads all `.tf`
and `.tf.json` files in the same module directory.

## 18. What is the Terraform block?

The `terraform` block configures Terraform itself, including required
Terraform version, required providers and backend configuration.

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
```

## 19. What is the provider block?

The provider block configures the provider, for example the AWS Region.

``` hcl
provider "aws" {
  region = "ap-south-1"
}
```

## 20. What is an input variable?

An input variable allows us to pass values into a Terraform module so
that configuration can be reused without hardcoding every value.

``` hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

Reference it using `var.instance_type`.

## 21. What are common Terraform variable types?

-   `string`
-   `number`
-   `bool`
-   `list`
-   `set`
-   `map`
-   `object`
-   `tuple`

Example:

``` hcl
variable "instance_types" {
  type    = list(string)
  default = ["t3.micro", "t3.small"]
}
```

## 22. How can we assign values to variables?

Common methods include: - A `default` value in the variable
declaration. - `terraform.tfvars` or `terraform.tfvars.json`. -
Automatically loaded `*.auto.tfvars` files. - A custom file passed with
`-var-file`. - CLI `-var`. - Environment variables named
`TF_VAR_<variable_name>`. - Interactive prompts when no value is
supplied and no default exists.

## 23. What is the difference between `variables.tf` and `terraform.tfvars`?

`variables.tf` declares input variables, their types, descriptions,
defaults and validation. `terraform.tfvars` supplies values for those
variables.

## 24. What is a sensitive variable?

A variable marked `sensitive = true` is redacted in supported Terraform
CLI output.

``` hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

Sensitive marking does not encrypt the value or remove it from state or
plan files. Protect state, plan files and backend access. Prefer a
secrets-management solution for production secrets.

## 25. What is variable validation?

Variable validation checks whether an input value satisfies a condition.

``` hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}
```

## 26. What is an output variable?

An output exposes a value from a module, such as an EC2 instance ID or
public IP.

``` hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

Use `terraform output` to display root-module outputs.

## 27. What are local values?

Locals assign names to expressions or calculated values for reuse within
a module.

``` hcl
locals {
  common_name = "web-${var.environment}"
}
```

Reference with `local.common_name`.

## 28. What is the difference between input variables and locals?

Input variables receive values from outside the module. Locals calculate
or organize values internally and are not directly set by the caller.

## 29. What is the difference between `var.` and `local.`?

Use `var.name` to reference an input variable. Use `local.name` to
reference a local value.

## 30. What is the difference between an argument and an attribute?

An argument is a value supplied in a resource or data-source
configuration. An attribute is a value exposed by a resource or data
source, often computed by the provider. Some resource fields can be both
configurable arguments and readable attributes.

------------------------------------------------------------------------

# Part 3 -- Meta-Arguments and Dependencies

## 31. What are Terraform meta-arguments?

Meta-arguments are special arguments available on many resource blocks
that control how Terraform manages resource instances and dependencies.
Examples include `count`, `for_each`, `depends_on` and `lifecycle`.

## 32. What is `count`?

`count` creates a specified number of instances of a resource.

``` hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

`count.index` starts at zero. Instances are addressed by numeric index,
such as `aws_instance.web[0]`.

## 33. What is `for_each`?

`for_each` creates one resource instance for each element in a map or
set of strings.

``` hcl
resource "aws_s3_bucket" "app" {
  for_each = toset(["dev-app", "qa-app"])

  bucket = each.key
}
```

For a map, `each.key` gives the key and `each.value` gives the
corresponding value.

## 34. What is the difference between `count` and `for_each`?

`count` identifies instances by numeric indexes. `for_each` identifies
instances by stable map keys or set members. `for_each` is often better
when each instance has a meaningful identity or configuration. Removing
an item from a `count`-based list can shift indexes; removing a
`for_each` key targets that keyed instance.

## 35. What is an implicit dependency?

Terraform infers an implicit dependency when one resource references
another resource's argument or attribute.

``` hcl
resource "aws_subnet" "public" {
  vpc_id = aws_vpc.main.id
}
```

Terraform knows the VPC must exist before it can create the subnet.

## 36. What is `depends_on`?

`depends_on` explicitly declares a dependency when Terraform cannot
infer it from references.

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  depends_on = [aws_internet_gateway.igw]
}
```

Use it only when there is a real dependency that is not expressed by
normal references.

## 37. What is the `lifecycle` block?

The lifecycle block controls certain aspects of resource creation,
replacement and update behavior.

## 38. Explain `create_before_destroy`.

It asks Terraform to create a replacement object before destroying the
old one when replacement is required. It can help reduce interruption,
but it does not guarantee zero downtime. The provider and infrastructure
must allow both objects to coexist.

## 39. Explain `prevent_destroy`.

It causes Terraform to reject a plan that would destroy the resource
while the lifecycle rule remains in the configuration. Removing the
resource block or the rule removes this configuration guard. It is not a
backup or a substitute for provider-side deletion protection.

## 40. Explain `ignore_changes`.

It tells Terraform to ignore changes to selected resource attributes
during update planning. Use it carefully because it can hide
configuration drift.

------------------------------------------------------------------------

# Part 4 -- AWS Networking and EC2

## 41. What is an AWS VPC?

A VPC is a logically isolated virtual network in AWS. We define its IP
address range and place resources such as subnets, EC2 instances and
databases inside it.

## 42. What is CIDR?

CIDR stands for Classless Inter-Domain Routing. It represents an IP
address range using an address and prefix length, such as `10.0.0.0/16`.

## 43. What is a subnet?

A subnet is a range of IP addresses within a VPC. Each subnet belongs to
one Availability Zone.

## 44. What is the difference between a public and private subnet?

A public subnet has an associated route table with a route to an
Internet Gateway. A private subnet does not have a direct route to an
Internet Gateway. It may use a NAT Gateway for outbound internet access.

## 45. Is setting `map_public_ip_on_launch = true` enough to make a subnet public?

No. It requests automatic public IPv4 assignment for eligible instances.
The subnet also needs a route to an Internet Gateway in its associated
route table for internet connectivity.

## 46. What is an Internet Gateway?

An Internet Gateway is a VPC component that enables communication
between resources in the VPC and the internet when routes, addressing
and security settings are correctly configured.

## 47. Is attaching an Internet Gateway enough for internet access?

No. The subnet's associated route table needs an appropriate route to
the IGW. The resource also needs suitable public addressing and security
configuration.

## 48. What is a route table?

A route table contains rules that determine where network traffic from
an associated subnet is directed.

## 49. What does `0.0.0.0/0` mean?

It represents all IPv4 destinations. It is commonly used as a default
route.

## 50. What is a route table association?

It associates a route table with a subnet so that the subnet uses the
routes defined in that table.

## 51. What is a Security Group?

A Security Group is a stateful virtual firewall associated with network
interfaces and resources such as EC2 instances. It controls inbound and
outbound traffic through allow rules.

## 52. Are Security Groups stateful or stateless?

Security Groups are stateful. Return traffic for an allowed connection
is automatically permitted.

## 53. What is a Network ACL?

A Network Access Control List is a stateless traffic filter applied at
the subnet boundary. It supports allow and deny rules evaluated in
rule-number order.

## 54. What is the difference between Security Groups and Network ACLs?

Security Groups apply to network interfaces/resources, are stateful and
use allow rules. Network ACLs apply at the subnet boundary, are
stateless and support both allow and deny rules.

## 55. What is EC2?

Amazon Elastic Compute Cloud (EC2) provides resizable virtual servers in
AWS.

## 56. What is an AMI?

An Amazon Machine Image is a template used to launch an EC2 instance.
AMI IDs are Region-specific.

## 57. How do you attach a Security Group to an EC2 instance in Terraform?

Use the `vpc_security_group_ids` argument:

``` hcl
resource "aws_instance" "web" {
  ami                    = var.ami_id
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]
}
```

## 58. Does a public IP guarantee internet connectivity?

No. The route table, IGW attachment, Security Group, Network ACL and
operating-system firewall must also permit the traffic.

------------------------------------------------------------------------

# Part 5 -- Scenario-Based Interview Questions and Answers

## Scenario 1: You created an EC2 instance in a public subnet, but you cannot SSH into it. How do you troubleshoot?

**Answer:**

I would check the network path and access configuration step by step:

1.  Confirm the EC2 instance is running and has a public IPv4 address.
2.  Confirm the subnet is associated with the intended route table.
3.  Confirm the route table has `0.0.0.0/0` pointing to the Internet
    Gateway.
4.  Confirm the Internet Gateway is attached to the correct VPC.
5.  Check that the Security Group permits inbound TCP port 22 from my
    current public IP.
6.  Check Network ACL inbound and outbound rules, including return
    traffic.
7.  Verify the correct private key, login username and local
    network/firewall.

I would avoid opening SSH to `0.0.0.0/0` as a troubleshooting shortcut.

## Scenario 2: The EC2 instance has a public IP, but it cannot access the internet. What could be wrong?

**Answer:**

A public IP alone does not provide connectivity. I would verify: - The
subnet's associated route table has a default route to the IGW. - The
IGW is attached to the correct VPC. - Security Group egress rules allow
the required traffic. - Network ACL rules allow outbound and return
traffic. - The operating-system firewall and proxy/DNS configuration are
correct.

## Scenario 3: You created an Internet Gateway, but instances still cannot access the internet. Why?

**Answer:**

An IGW must be attached to the VPC, and the route table associated with
the subnet must have a route such as `0.0.0.0/0` pointing to that IGW.
The instance also needs suitable public addressing and security rules. I
would inspect each part of that path.

## Scenario 4: Your application server must be public, but the database must not be directly accessible from the internet. How would you design it?

**Answer:**

I would use separate public and private subnets. The public-facing load
balancer would be placed in public subnets. Application and database
resources would be placed in private subnets as appropriate. The
database Security Group would allow its database port only from the
application-tier Security Group, not from the internet.

## Scenario 5: How would a private EC2 instance download software updates without having a public IP?

**Answer:**

One common design is to place a NAT Gateway in a public subnet and
configure the private subnet's route table with a default route to the
NAT Gateway. The NAT Gateway uses the public subnet's route to the IGW
for outbound internet connectivity. The private instance does not need a
public IP and is not directly reachable from the internet through that
NAT route.

## Scenario 6: What is the difference between an IGW and a NAT Gateway?

**Answer:**

An Internet Gateway enables internet connectivity for appropriately
addressed resources in a VPC when routes and security allow it. A NAT
Gateway allows resources in private subnets to initiate connections to
external destinations, while preventing unsolicited inbound connections
initiated from the internet to those private resources.

## Scenario 7: You have multiple EC2 instances with different configurations. Would you use `count` or `for_each`?

**Answer:**

If I need identical instances and only the number matters, I can use
`count`. If instances have meaningful names or different configurations,
I prefer `for_each` with a map because each instance is identified by a
stable key.

## Scenario 8: You created three instances using `count`. Then you remove the second item from the input list. What can happen?

**Answer:**

Because `count` uses numeric indexes, removing an item from the middle
can shift the identity of later instances. Terraform may propose
updates, replacements or destruction based on the changed
index-to-configuration mapping. For independently named instances,
`for_each` is often safer because keys provide stable identities.

## Scenario 9: Terraform is trying to create a subnet before the VPC. How would you fix it?

**Answer:**

I would first check whether the subnet references the VPC correctly:

``` hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

That reference creates an implicit dependency. If a genuine dependency
exists but cannot be expressed through an argument reference, I would
consider `depends_on`.

## Scenario 10: A developer manually changes an EC2 instance type in the AWS console. What will Terraform do?

**Answer:**

This is configuration drift. During a refresh/plan operation, Terraform
can detect that the real infrastructure differs from the configuration
and state. The plan may propose changing the instance back to the
configured value, or another action depending on the resource and
attribute. I would review the plan and decide whether the manual change
should be reverted or incorporated into the Terraform configuration.

## Scenario 11: Your Terraform configuration is correct, but `terraform apply` fails with AccessDenied. What do you check?

**Answer:**

I would verify which AWS identity Terraform is using, then check whether
that identity has the required IAM permissions for the actions and
resource types being created. I would also check permission boundaries,
service control policies, resource policies and explicit denies where
relevant. I would not solve this by granting broad administrator access
without reviewing the required permissions.

## Scenario 12: `terraform plan` says the AMI ID is invalid. What could be the reason?

**Answer:**

AMI IDs are Region-specific. The AMI may not exist in the provider's
configured Region, may have been deregistered, or may not be accessible
to the account. I would verify the selected Region and look up a valid
AMI for that Region.

## Scenario 13: You opened port 80 in the Security Group, but the website is not accessible. What do you check?

**Answer:**

I would check that a web server is installed and running and is
listening on port 80. Then I would verify the instance's public
addressing, route to the IGW, Security Group inbound rule, Network ACL
and host firewall. Opening port 80 in a Security Group only permits
traffic; it does not install or start the web server.

## Scenario 14: You want SSH access only from your office network. How would you configure it?

**Answer:**

I would add an inbound TCP 22 rule with the office's approved public
CIDR range, for example:

``` hcl
ingress {
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = ["203.0.113.10/32"]
}
```

The example IP is documentation-only; I would replace it with the
organization's real approved public IP range.

## Scenario 15: Your team wants to deploy infrastructure in two AWS Regions. How can Terraform support this?

**Answer:**

I can configure multiple instances of the AWS provider using aliases and
select the appropriate provider for resources in each Region. I would
also consider separate state boundaries and deployment controls to avoid
accidental cross-Region changes.

Example:

``` hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}

resource "aws_vpc" "mumbai" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_vpc" "singapore" {
  provider   = aws.singapore
  cidr_block = "10.1.0.0/16"
}
```

## Scenario 16: You want to prevent accidental deletion of an important resource. What can you use?

**Answer:**

I can use `lifecycle { prevent_destroy = true }` as a Terraform
configuration guard. I would also use provider-side deletion protection
where available, backups and operational controls. `prevent_destroy` is
not a backup and can be removed if the configuration block is removed.

## Scenario 17: A resource must be replaced, but you want Terraform to create the replacement first. What do you use?

**Answer:**

I can use:

``` hcl
lifecycle {
  create_before_destroy = true
}
```

This requests creation before destruction. I must verify that both
resources can coexist and that the architecture supports the transition.
It does not guarantee zero downtime.

## Scenario 18: An attribute is changed outside Terraform, but you do not want Terraform to manage that attribute. What can you use?

**Answer:**

I can consider `lifecycle { ignore_changes = [...] }` for the specific
attribute. I would use it carefully because Terraform will no longer
plan changes for that attribute in the normal way, which can hide drift.

## Scenario 19: A Terraform variable contains a database password. How do you protect it?

**Answer:**

I would avoid hardcoding the password or committing it to source
control. I can mark the variable as sensitive to redact supported CLI
output, but that does not remove the value from state or plan files. I
would use a secure secrets-management system and restrict/encrypt access
to the state backend and plan artifacts.

## Scenario 20: Your `terraform.tfvars` value is not being used. What would you investigate?

**Answer:**

I would check the variable name, file name and working directory.
Terraform automatically loads `terraform.tfvars`,
`terraform.tfvars.json` and `*.auto.tfvars` files. A custom file must be
passed with `-var-file`. I would also check whether a higher-precedence
CLI argument is overriding the value.

## Scenario 21: You need to create five identical EC2 instances. How would you write it?

**Answer:**

For identical instances, I can use `count`:

``` hcl
resource "aws_instance" "web" {
  count         = 5
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

I would use `for_each` instead if each instance needed a stable name or
individual configuration.

## Scenario 22: You need different instance types for development, QA and production. How would you manage this?

**Answer:**

I would define variables for environment and instance type, then supply
different variable values using separate `.tfvars` files or a controlled
environment pipeline. For example:

``` bash
terraform plan -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

For production, I would use a separate state boundary and controlled
approvals rather than relying only on a workspace name.

## Scenario 23: A Terraform apply partially fails. What do you do?

**Answer:**

I would read the error and inspect the state and real infrastructure
before retrying. Terraform may have successfully created some resources
before the failure. I would correct the underlying issue, run
`terraform plan` again and confirm the proposed actions. I would not
manually delete resources or edit the state file without understanding
the consequences.

## Scenario 24: How would you make this Day 05 architecture more production-ready?

**Answer:**

I would consider: - Multiple Availability Zones. - A load balancer in
public subnets. - Application instances in private subnets. - A private
database subnet tier. - Security Group references between tiers rather
than broad CIDR access. - NAT Gateways or VPC endpoints based on
outbound access requirements. - Remote, secured state with locking
appropriate to the backend. - Reusable modules, input validation and
consistent tags. - Monitoring, logging, backups and deployment
approvals.

------------------------------------------------------------------------

# Part 6 -- Practical Coding Questions

## Coding Question 1: Create an EC2 instance using a variable for the AMI and instance type.

``` hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "interview-web"
  }
}
```

## Coding Question 2: Create two EC2 instances using `count`.

``` hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

## Coding Question 3: Create resources using `for_each`.

``` hcl
variable "buckets" {
  type = set(string)
  default = [
    "example-dev-bucket",
    "example-qa-bucket"
  ]
}

resource "aws_s3_bucket" "app" {
  for_each = var.buckets
  bucket   = each.key
}
```

Bucket names must be globally unique and meet AWS naming requirements.
Replace the example names with suitable unique names before applying.

## Coding Question 4: Create an output for an EC2 public IP.

``` hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

## Coding Question 5: Create a local value and use it as an EC2 tag.

``` hcl
variable "environment" {
  type = string
}

locals {
  server_name = "web-${var.environment}"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = local.server_name
  }
}
```

## Coding Question 6: Create a VPC and a subnet.

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

## Coding Question 7: Create an Internet Gateway and public route.

``` hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route" "internet" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.igw.id
}
```

Remember to associate the route table with the intended subnet using
`aws_route_table_association`.

------------------------------------------------------------------------

# Part 7 -- Quick Revision Sheet

  -----------------------------------------------------------------------
  Topic                               Key point to remember
  ----------------------------------- -----------------------------------
  Terraform                           Declarative Infrastructure as Code
                                      tool

  HCL                                 Terraform configuration language

  Provider                            Connects Terraform to a
                                      platform/API

  Resource                            Infrastructure object managed by
                                      Terraform

  State                               Maps Terraform resource addresses
                                      to real objects

  `init`                              Initializes directory and downloads
                                      dependencies

  `plan`                              Previews proposed changes

  `apply`                             Applies changes

  Variable                            Input to a module

  Local                               Internal calculated/reusable value

  Output                              Exposes a module value

  `count`                             Numeric instance indexes

  `for_each`                          Keyed instances from a map or set

  `depends_on`                        Explicit dependency

  `create_before_destroy`             Requests replacement creation
                                      before old object destruction

  `prevent_destroy`                   Configuration guard against planned
                                      destruction

  `ignore_changes`                    Ignores selected attribute changes
                                      in planning

  VPC                                 Isolated virtual network

  Subnet                              IP range within a VPC, in one AZ

  Public subnet                       Associated route table has route to
                                      IGW

  Private subnet                      No direct route to IGW

  IGW                                 VPC internet connectivity component

  Route table                         Determines traffic destinations

  Security Group                      Stateful firewall for network
                                      interfaces/resources

  Network ACL                         Stateless subnet-level traffic
                                      filter

  AMI                                 EC2 launch image

  EC2                                 Virtual server in AWS
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part 8 -- Interview Preparation Checklist

-   [ ] Explain Terraform and Infrastructure as Code in your own words.
-   [ ] Explain providers, resources, state and the Terraform workflow.
-   [ ] Write a provider and EC2 resource block without copying.
-   [ ] Explain variable types and value assignment methods.
-   [ ] Explain variables vs locals vs outputs.
-   [ ] Demonstrate `count` and `for_each`.
-   [ ] Explain implicit dependencies and `depends_on`.
-   [ ] Explain all three lifecycle arguments covered here.
-   [ ] Draw a VPC, public subnet, IGW, route table, Security Group and
    EC2 architecture.
-   [ ] Explain why a public IP alone does not guarantee internet
    access.
-   [ ] Troubleshoot SSH and HTTP connectivity.
-   [ ] Explain Security Groups vs Network ACLs.
-   [ ] Explain how to protect credentials, state and plan files.
-   [ ] Practise the coding questions from a blank file.

## Interview speaking tip

For scenario questions, answer in this order:

1.  State the likely cause or design.
2.  Explain the checks you would perform.
3.  Describe the Terraform or AWS configuration involved.
4.  Mention security, availability and cost considerations.

Do not claim that you have implemented a production design if you have
only practised it in a lab. Explain clearly what you have learned and
what you have actually built.

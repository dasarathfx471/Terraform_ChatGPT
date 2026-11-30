# Terraform Learning Notes --- Days 2, 3 and 4

> **Purpose:** GitHub-ready study notes covering Terraform providers and
> resources, input variables, outputs, locals, and resource
> meta-arguments.\
> **Practice region used in examples:** `ap-south-1` (Mumbai). Change it
> to your required AWS region.

------------------------------------------------------------------------

# Day 2 --- Terraform Providers and Resources

## 1. Terraform project structure

A simple Terraform root module can be organised like this:

``` text
terraform-day02/
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

These filenames are conventions, not special requirements. Terraform
loads all `.tf` files in the same module directory together.

-   `providers.tf`: Terraform and provider configuration.
-   `main.tf`: Main resource definitions.
-   `variables.tf`: Input variable declarations.
-   `outputs.tf`: Values to expose after Terraform operations.
-   `terraform.tfvars`: Input variable values.

## 2. The terraform block

The `terraform` block configures Terraform itself, including required
Terraform versions and provider requirements.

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

Important points:

-   `required_version` specifies compatible Terraform CLI versions.
-   `required_providers` declares the providers the configuration needs.
-   `source` identifies the provider's registry address.
-   `version` constrains which provider versions Terraform may select.
-   The example version constraint is illustrative; use a supported
    version appropriate to your project.
-   `terraform init` downloads the required provider and creates or
    updates `.terraform.lock.hcl`.

## 3. What is a provider?

A provider is a plugin that allows Terraform to communicate with an
external platform or service.

Examples include:

-   AWS provider --- manages AWS resources.
-   AzureRM provider --- manages Azure resources.
-   Google provider --- manages Google Cloud resources.
-   Kubernetes provider --- manages Kubernetes objects.

Terraform Core reads the configuration and builds an execution plan. The
provider implements the platform-specific operations needed to create,
read, update and delete resources through that platform's APIs.

## 4. Configure the AWS provider

``` hcl
provider "aws" {
  region = "ap-south-1"
}
```

The region tells the AWS provider where regional resources should be
managed.

### AWS authentication

Terraform needs AWS credentials to make API calls. Common approaches
include:

1.  AWS CLI shared credentials/configuration.
2.  Environment variables.
3.  An IAM role attached to an EC2 instance or other supported execution
    environment.
4.  Federated or assumed-role credentials.

Example using the AWS CLI:

``` bash
aws configure
aws sts get-caller-identity
```

Do not hardcode access keys or secret keys in Terraform files or commit
them to GitHub. Prefer IAM roles or a secure credential chain.

## 5. What is a resource?

A resource is a Terraform configuration block that manages an
infrastructure object, such as an EC2 instance, VPC, subnet, S3 bucket
or security group.

General syntax:

``` hcl
resource "<PROVIDER_RESOURCE_TYPE>" "<LOCAL_NAME>" {
  argument = value
}
```

Example:

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}
```

Understand the resource address:

-   `aws_instance`: resource type.
-   `web`: local name chosen by the author.
-   `aws_instance.web`: Terraform address for this resource in the
    current module.

The local name is not necessarily the AWS EC2 Name tag. The `Name` tag
is an AWS tag configured separately.

## 6. Arguments and attributes

**Arguments** are values supplied in configuration to configure a
resource.

Example:

``` hcl
instance_type = "t3.micro"
```

**Attributes** are values exposed by a resource after Terraform reads or
creates it.

Example:

``` hcl
aws_instance.web.id
aws_instance.web.public_ip
```

A resource's exported attributes can be referenced by other resources,
data sources, outputs and expressions.

## 7. Multiple resources

You can declare more than one resource in a module:

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "public-subnet"
  }
}
```

The subnet refers to the VPC ID. Terraform can therefore infer that the
VPC must be created before the subnet.

## 8. Implicit and explicit dependencies

### Implicit dependency

Terraform infers the dependency from a reference:

``` hcl
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

Because the subnet uses `aws_vpc.main.id`, Terraform knows the subnet
depends on the VPC.

### Explicit dependency

Use `depends_on` when a real dependency exists but Terraform cannot
infer it from an attribute reference:

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  depends_on = [
    aws_iam_role_policy_attachment.example
  ]
}
```

The referenced resource must exist in the configuration. Avoid adding
unnecessary dependencies; prefer normal resource references whenever
possible.

## 9. Provider aliases

Provider aliases allow one configuration to use multiple configurations
of the same provider, for example different AWS regions.

``` hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "mumbai" {
  bucket = "example-unique-bucket-mumbai"
}

resource "aws_s3_bucket" "singapore" {
  provider = aws.singapore
  bucket   = "example-unique-bucket-singapore"
}
```

Bucket names must be globally unique. These names are examples; choose
unique names before applying.

## 10. Essential Terraform commands

``` bash
terraform version       # Display Terraform version
terraform init          # Initialise the working directory and providers
terraform fmt           # Format Terraform files
terraform validate      # Validate configuration syntax and consistency
terraform plan          # Preview proposed changes
terraform apply         # Apply the plan
terraform show          # Display current state or a saved plan
terraform output        # Display root module outputs
terraform destroy       # Destroy managed infrastructure
```

Typical workflow:

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Always inspect the plan before applying changes.

## 11. Day 2 interview revision

-   A **provider** is a plugin that connects Terraform to a platform or
    service.
-   A **resource** represents an infrastructure object managed by
    Terraform.
-   The `terraform` block declares Terraform and provider requirements.
-   The `provider` block configures a provider instance.
-   Arguments configure resources; attributes are values exposed by
    resources.
-   Resource references can create implicit dependencies.
-   `depends_on` declares explicit dependencies.
-   Provider aliases support multiple provider configurations, such as
    multiple AWS regions.

------------------------------------------------------------------------

# Day 3 --- Variables, Outputs and Local Values

## 1. Why do we need variables?

Suppose the same EC2 configuration must be used in Development, QA and
Production.

The environments may require different:

-   AMI IDs.
-   EC2 instance types.
-   Environment names.
-   Project names.

Hardcoding each value makes the configuration difficult to reuse. Input
variables allow values to be supplied from outside the configuration.

## 2. Declare an input variable

``` hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  default     = "t3.micro"
}
```

Reference the variable using:

``` hcl
instance_type = var.instance_type
```

The prefix `var.` identifies an input variable.

## 3. Common variable types

### String

``` hcl
variable "environment" {
  type    = string
  default = "dev"
}
```

### Number

``` hcl
variable "instance_count" {
  type    = number
  default = 2
}
```

### Boolean

``` hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

### List

A list is ordered and can contain duplicate values.

``` hcl
variable "availability_zones" {
  type    = list(string)
  default = ["ap-south-1a", "ap-south-1b"]
}
```

Access an element by index:

``` hcl
var.availability_zones[0]
```

### Set

A set contains unique values and does not preserve list order.

``` hcl
variable "allowed_ports" {
  type    = set(number)
  default = [22, 80, 443]
}
```

### Map

A map stores values under keys. All values in a map have the same
element type.

``` hcl
variable "instance_types" {
  type = map(string)

  default = {
    dev  = "t3.micro"
    qa   = "t3.small"
    prod = "t3.medium"
  }
}
```

Access a value:

``` hcl
var.instance_types["dev"]
```

### Object

An object defines named attributes, which can have different types.

``` hcl
variable "server_config" {
  type = object({
    name          = string
    instance_type = string
    monitoring    = bool
  })

  default = {
    name          = "web"
    instance_type = "t3.micro"
    monitoring    = true
  }
}
```

## 4. Ways to assign variable values

Terraform can receive variable values through several supported input
mechanisms.

### A. Default value

``` hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

### B. Interactive prompt

If a required variable has no default and no value is supplied,
Terraform may prompt for it when running interactively.

### C. terraform.tfvars

Terraform automatically loads this conventional file from the root
module.

``` hcl
instance_type = "t3.small"
environment   = "qa"
```

### D. Custom variable file

For example, `prod.tfvars`:

``` hcl
instance_type = "t3.medium"
environment   = "prod"
```

Pass it explicitly:

``` bash
terraform plan -var-file="prod.tfvars"
terraform apply -var-file="prod.tfvars"
```

### E. Auto-loaded variable files

Terraform automatically loads files ending in `.auto.tfvars` or
`.auto.tfvars.json`.

### F. Command-line variable

``` bash
terraform plan -var="instance_type=t3.small"
```

### G. Environment variable

Terraform recognises environment variables with the `TF_VAR_` prefix.

Linux/macOS:

``` bash
export TF_VAR_instance_type="t3.small"
terraform plan
```

PowerShell:

``` powershell
$env:TF_VAR_instance_type = "t3.small"
terraform plan
```

## 5. Variable precedence

In general, values are considered from lower to higher precedence:

1.  Variable default.
2.  Environment variables such as `TF_VAR_instance_type`.
3.  `terraform.tfvars` and `terraform.tfvars.json`.
4.  Automatically loaded `*.auto.tfvars` and `*.auto.tfvars.json` files,
    in lexical filename order.
5.  Command-line `-var` and `-var-file` options, in the order supplied.

When multiple values are supplied at the same precedence level, later
values generally take precedence.

Example:

``` hcl
# variables.tf
variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

``` hcl
# terraform.tfvars
instance_type = "t3.small"
```

The tfvars value is used unless a higher-precedence input overrides it.

## 6. Sensitive variables

Use `sensitive = true` to mark values that should be redacted in
supported Terraform CLI output.

``` hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

**Important security point:** `sensitive = true` does not encrypt the
value or remove it from state and plan files. Secure the backend,
restrict access, protect saved plans and avoid committing secrets. For
production secret management, consider a suitable secrets manager.

## 7. Variable validation

Validation checks whether a supplied value meets a rule.

``` hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}
```

This prevents unsupported environment names from being accepted.

## 8. Output values

Outputs expose selected values from a module. Common examples include:

-   EC2 instance ID.
-   Public or private IP address.
-   VPC ID.
-   Load balancer DNS name.

Example:

``` hcl
output "instance_id" {
  description = "ID of the web EC2 instance"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP of the web EC2 instance"
  value       = aws_instance.web.public_ip
}
```

View outputs:

``` bash
terraform output
terraform output instance_id
```

Outputs can also be used by a parent module to consume values from a
child module.

## 9. Local values

Locals let you assign names to expressions and reuse them within a
module.

``` hcl
locals {
  common_tags = {
    Project     = "EmployeeApp"
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Use the local value in a resource:

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = merge(local.common_tags, {
    Name = "employee-app-web"
  })
}
```

The prefix `local.` identifies a local value.

## 10. Variables vs locals vs outputs

  ---------------------------------------------------------------------------
  Feature           Input variable    Local value       Output
  ----------------- ----------------- ----------------- ---------------------
  Main purpose      Receive input     Reuse calculated  Expose results
                                      expressions       

  Declaration       `variable` block  `locals` block    `output` block

  Reference         `var.name`        `local.name`      `output` name or
                                                        module output
                                                        reference

  Supplied          Yes               No, calculated in No, generated from
  externally?                         configuration     configuration/state
  ---------------------------------------------------------------------------

## 11. Complete Day 3 example

Suggested project structure:

``` text
terraform-day03/
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── locals.tf
├── main.tf
└── outputs.tf
```

`providers.tf`:

``` hcl
terraform {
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

`variables.tf`:

``` hcl
variable "ami_id" {
  type        = string
  description = "Valid AMI ID in the configured AWS region"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "environment" {
  type = string
}

variable "project_name" {
  type = string
}
```

`terraform.tfvars`:

``` hcl
ami_id        = "YOUR_VALID_AMI_ID"
instance_type = "t3.micro"
environment   = "dev"
project_name  = "employee-app"
```

`locals.tf`:

``` hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

`main.tf`:

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = merge(local.common_tags, {
    Name = "${var.project_name}-${var.environment}-web"
  })
}
```

`outputs.tf`:

``` hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}

output "private_ip" {
  value = aws_instance.web.private_ip
}
```

Replace the AMI placeholder with a valid AMI ID for the configured
region. Confirm AWS credentials, review the plan and check costs before
applying.

## 12. Day 3 interview revision

-   Variables receive inputs and make configurations reusable.
-   `var.name` references an input variable.
-   `terraform.tfvars` is automatically loaded when present.
-   `-var` and `-var-file` can override lower-precedence values.
-   `sensitive = true` redacts supported CLI output; it does not encrypt
    state.
-   Validation enforces input rules.
-   Outputs expose useful results.
-   Locals reuse expressions within a module.
-   `var.` refers to input variables; `local.` refers to local values.

------------------------------------------------------------------------

# Day 4 --- Resource Meta-Arguments

## 1. What are meta-arguments?

Meta-arguments are special arguments that control how Terraform manages
resources or modules. They can control repetition, dependencies and
lifecycle behaviour.

This day focuses on:

1.  `count`
2.  `for_each`
3.  `depends_on`
4.  `lifecycle`

## 2. count

Use `count` when you want Terraform to create a specified number of
instances of a resource or module.

Without `count`, three similar EC2 instances might require three
separate resource blocks. With `count`, one block can create all three.

``` hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

`count.index` starts at zero:

  Instance address          Index Example Name tag
  ----------------------- ------- ------------------
  `aws_instance.web[0]`         0 web-0
  `aws_instance.web[1]`         1 web-1
  `aws_instance.web[2]`         2 web-2

Reference an individual instance:

``` hcl
aws_instance.web[0].id
aws_instance.web[1].id
```

Collect all instance IDs:

``` hcl
output "instance_ids" {
  value = aws_instance.web[*].id
}
```

### count and list changes

Terraform identifies count instances by numerical index. If a list used
to generate the instances is reordered or an element is removed, values
can become associated with different indexes. That may cause unexpected
updates or replacements. Always inspect the plan.

## 3. for_each

Use `for_each` when you want each resource instance to have a meaningful
key, or when instances have different values.

### for_each with a set of strings

``` hcl
resource "aws_instance" "servers" {
  for_each = toset(["web", "app", "db"])

  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = each.key
  }
}
```

For a set of strings, `each.key` and `each.value` are the same string.

### for_each with a map

A map allows different settings for different instances:

``` hcl
resource "aws_instance" "servers" {
  for_each = {
    web = "t3.micro"
    app = "t3.small"
    db  = "t3.medium"
  }

  ami           = var.ami_id
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

Understand the expressions:

  Expression     Meaning              Example for web
  -------------- -------------------- -----------------
  `each.key`     Current map key      `web`
  `each.value`   Value for that key   `t3.micro`

Reference a resource by key:

``` hcl
aws_instance.servers["web"].id
aws_instance.servers["app"].id
aws_instance.servers["db"].id
```

For a set of strings, convert the list to a set using `toset()` if
needed. A set removes duplicates and does not preserve list order.

### What happens when a for_each key is removed?

If the `app` key is removed from the map, Terraform plans to destroy the
instance at `aws_instance.servers["app"]`. Instances with unchanged keys
keep their identities.

## 4. count vs for_each

  ------------------------------------------------------------------------
  Feature                 count                   for_each
  ----------------------- ----------------------- ------------------------
  Input                   Number                  Map or set of strings

  Identity                Numerical index         Key

  Example reference       `resource.name[0]`      `resource.name["web"]`

  Useful for              Interchangeable         Named or individually
                          instances               configured instances

  Main caution            Index shifts after list Removing a key destroys
                          changes                 that keyed instance
  ------------------------------------------------------------------------

**Interview guidance:** Use `count` for a number of interchangeable
instances. Prefer `for_each` when each instance has a meaningful
identity or distinct configuration.

## 5. depends_on

Terraform builds a dependency graph to determine the order of
operations.

### Implicit dependency

Terraform can infer a dependency from a resource reference:

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

The subnet uses the VPC ID, so Terraform knows that the VPC must be
available first.

### Explicit dependency

Sometimes a dependency exists but is not represented by a resource
attribute reference. In that case, use `depends_on`:

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  depends_on = [
    aws_iam_role_policy_attachment.example
  ]
}
```

The referenced resource must be declared in the configuration. This
example is illustrative: add such a dependency only when the instance
genuinely must wait for that attachment.

### Implicit vs explicit

  -----------------------------------------------------------------------
  Implicit dependency                 Explicit dependency
  ----------------------------------- -----------------------------------
  Inferred from references            Declared with `depends_on`

  Usually preferred                   Used when Terraform cannot infer a
                                      real dependency

  Example: subnet references VPC ID   Example: a resource must wait for a
                                      prerequisite not represented by an
                                      attribute reference
  -----------------------------------------------------------------------

Do not use `depends_on` everywhere. Unnecessary dependencies can make
the graph more restrictive and plans less precise.

## 6. lifecycle

The `lifecycle` block contains meta-arguments that influence resource
lifecycle behaviour.

The three key arguments for this lesson are:

-   `create_before_destroy`
-   `prevent_destroy`
-   `ignore_changes`

### A. create_before_destroy

When a change requires a resource replacement, this argument tells
Terraform to create the replacement before destroying the existing
object.

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true
  }
}
```

Conceptually:

``` text
Create replacement
       |
       v
Destroy old resource
```

This can help reduce downtime, but it does **not** guarantee zero
downtime. The design must allow both resources to coexist. Quotas,
unique names, IP addresses, storage attachments, traffic routing and
health checks can affect the result.

### B. prevent_destroy

Use this to make Terraform reject a plan that would destroy a resource
while the lifecycle rule remains in its configuration.

``` hcl
resource "aws_db_instance" "production" {
  # Database configuration goes here.

  lifecycle {
    prevent_destroy = true
  }
}
```

Important limitations:

-   It is a configuration guard, not a backup.
-   It does not replace cloud-provider deletion protection.
-   If the resource block is removed from configuration, the lifecycle
    rule is removed too.
-   Maintain backups and use appropriate provider-side protection and
    access controls.

### C. ignore_changes

Use this when an attribute is intentionally managed outside Terraform
and Terraform should ignore changes to that attribute during update
planning.

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "web-server"
  }

  lifecycle {
    ignore_changes = [
      tags
    ]
  }
}
```

You can target an individual map element where supported:

``` hcl
lifecycle {
  ignore_changes = [
    tags["ExternalOwner"]
  ]
}
```

Use this carefully. Ignoring changes can hide drift that you might
otherwise want Terraform to report.

## 7. Lifecycle argument summary

  -----------------------------------------------------------------------
  Argument                            Purpose
  ----------------------------------- -----------------------------------
  `create_before_destroy`             Create a replacement before
                                      destroying the existing resource

  `prevent_destroy`                   Reject planned destruction while
                                      the rule remains configured

  `ignore_changes`                    Ignore changes to selected
                                      attributes during update planning
  -----------------------------------------------------------------------

## 8. Complete Day 4 practice examples

### A. Two EC2 instances using count

``` hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "web-${count.index}"
  }
}
```

### B. EC2 instances using for_each

``` hcl
resource "aws_instance" "servers" {
  for_each = {
    web = "t3.micro"
    app = "t3.small"
  }

  ami           = var.ami_id
  instance_type = each.value

  tags = {
    Name = each.key
  }
}
```

### C. Implicit dependency: VPC and subnet

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

### D. Explicit dependency

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  depends_on = [
    aws_iam_role_policy_attachment.example
  ]
}
```

The referenced attachment must exist in the configuration. Use this only
when the dependency is genuinely needed.

### E. Lifecycle configuration

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true
  }
}
```

## 9. Day 4 interview revision

-   Meta-arguments control how Terraform manages resources.
-   `count` creates instances identified by numerical indexes.
-   `for_each` creates instances identified by map or set keys.
-   `each.key` is the current key; `each.value` is its associated value.
-   Implicit dependencies are inferred from references.
-   `depends_on` explicitly declares dependencies.
-   `create_before_destroy` changes replacement ordering.
-   `prevent_destroy` blocks planned destruction while configured.
-   `ignore_changes` ignores selected attribute changes during update
    planning.

------------------------------------------------------------------------

# Shared Practice Workflow

Use this workflow for the examples in these notes:

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
```

After checking your practice environment and confirming that the
resources are safe to remove:

``` bash
terraform destroy
```

For AWS exercises:

-   Configure credentials securely before running Terraform.
-   Use an AMI ID valid in the configured region.
-   Review resource types, instance sizes, networking and estimated
    costs.
-   Inspect every plan before applying.
-   Destroy temporary resources when finished.
-   Do not commit secrets, state files or saved plan files containing
    sensitive data to a public repository.

# GitHub Repository Suggestions

One possible repository layout:

``` text
terraform-learning/
├── README.md
├── day-02-providers-resources/
│   └── README.md
├── day-03-variables-outputs-locals/
│   └── README.md
└── day-04-meta-arguments/
    └── README.md
```

You can save this combined document as `Terraform_Day_02_03_04_Notes.md`
in the repository root, or split the relevant sections into the three
day-specific folders.

**Before pushing to GitHub:** Check that no credentials, real passwords,
private keys, state files, saved plans or sensitive `.tfvars` files are
included.

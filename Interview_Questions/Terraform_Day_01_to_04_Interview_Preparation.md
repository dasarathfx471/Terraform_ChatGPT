# Terraform Days 1--4 --- Interview Questions, Answers & Scenario-Based Preparation

**Purpose:** Consolidated interview revision notes for Terraform
fundamentals, providers and resources, variables/outputs/locals, and
resource meta-arguments.

**Level:** Beginner to intermediate\
**Practice cloud:** AWS examples use `ap-south-1` (Mumbai) unless stated
otherwise.

------------------------------------------------------------------------

# Day 1 --- Terraform Fundamentals

## A. Interview Questions and Answers

### 1. What is Terraform?

Terraform is an open-source Infrastructure as Code (IaC) tool developed
by HashiCorp. It allows teams to define, provision and manage
infrastructure using configuration files, primarily written in HashiCorp
Configuration Language (HCL).

### 2. What is Infrastructure as Code?

Infrastructure as Code is the practice of defining and managing
infrastructure through machine-readable configuration files instead of
creating and configuring resources manually.

### 3. What are the benefits of IaC?

-   Automation: reduces repetitive manual work.
-   Consistency: creates infrastructure using repeatable configuration.
-   Reusability: allows configurations to be reused.
-   Version control: infrastructure changes can be tracked in Git.
-   Collaboration: teams can review and share infrastructure code.
-   Reproducibility: similar environments can be created consistently.

### 4. What problems does manual infrastructure management create?

Manual provisioning can lead to configuration differences, human errors,
slow deployments, poor change tracking, difficulty reproducing
environments and operational inconsistency.

### 5. What is the difference between Terraform and Ansible?

Terraform is primarily used to provision and manage infrastructure
resources. Ansible is commonly used for configuration management,
software installation and operating-system/application automation. They
can complement each other: Terraform can create an EC2 instance, and
Ansible can configure software on it.

### 6. Is Terraform declarative or imperative?

Terraform is primarily declarative. You describe the desired end state,
and Terraform determines the actions required to move the managed
infrastructure toward that state.

### 7. What is the difference between declarative and imperative approaches?

-   Declarative: describe **what** the desired result should be.
-   Imperative: describe **how** to perform the steps to reach the
    result.

### 8. What language does Terraform use?

Terraform uses HashiCorp Configuration Language (HCL). JSON syntax is
also supported, but HCL is commonly used because it is more readable for
humans.

### 9. What is HCL?

HCL is a configuration language used to describe Terraform settings,
providers, resources, variables, outputs and other configuration blocks.

### 10. What is a Terraform provider?

A provider is a plugin that allows Terraform to interact with an
external platform or service, such as AWS, Azure, Google Cloud or
Kubernetes.

### 11. What is a Terraform resource?

A resource represents an infrastructure object that Terraform manages,
such as an EC2 instance, VPC, subnet, security group or S3 bucket.

### 12. Explain Terraform's high-level architecture.

1.  The user writes Terraform configuration files.
2.  Terraform Core reads and evaluates the configuration.
3.  Core builds a dependency graph and execution plan.
4.  The selected provider communicates with the target platform's APIs.
5.  Terraform records managed resource information in state.

### 13. What is Terraform state?

Terraform state is data Terraform uses to track the resources it manages
and associate configuration with real infrastructure objects. State
helps Terraform determine what exists and what changes may be required.

### 14. Why is state important?

State records resource identities and attributes that Terraform needs
for planning and managing infrastructure. Losing or mishandling state
can make resource management difficult and risky.

### 15. What is the purpose of `terraform init`?

It initialises a working directory, downloads required providers and
modules, and configures the backend when one is declared.

### 16. What is the purpose of `terraform plan`?

It compares the configuration with the known and refreshed
infrastructure information, then previews proposed actions without
applying them.

### 17. What is the purpose of `terraform apply`?

It executes the approved Terraform changes to create, update or destroy
managed infrastructure as described by the plan.

### 18. What is the purpose of `terraform destroy`?

It plans and applies the destruction of resources managed by the current
Terraform configuration and state. Review the plan carefully before
confirming.

### 19. What does `terraform fmt` do?

It formats Terraform configuration files into Terraform's canonical
style.

### 20. What does `terraform validate` do?

It checks whether the configuration is syntactically valid and
internally consistent. It does not prove that credentials, cloud
permissions, quotas or all remote resource settings are valid.

### 21. What is the difference between `terraform plan` and `terraform apply`?

`plan` previews proposed changes. `apply` performs the changes after
confirmation or by applying an approved saved plan.

### 22. What is the difference between Terraform and a shell script?

A shell script commonly describes procedural steps to execute. Terraform
configuration describes the desired infrastructure state, and Terraform
calculates the operations needed to reach it.

### 23. Does Terraform support multiple cloud providers?

Yes. Terraform can use providers for multiple platforms. A configuration
can manage resources across more than one provider, subject to provider
configuration and dependencies.

### 24. What is a `.tf` file?

A `.tf` file contains Terraform configuration written in HCL. Terraform
loads all `.tf` files in the same module directory as one module
configuration.

### 25. What files or directories are commonly generated by Terraform?

-   `.terraform/`: working directory containing downloaded
    providers/modules and other initialisation data.
-   `.terraform.lock.hcl`: records selected provider versions and
    checksums.
-   `terraform.tfstate`: local state file when using the local backend.
-   `terraform.tfstate.backup`: may be created as a local state backup.

Protect state and plan files. Do not commit sensitive state or plans to
a public repository. The provider lock file is normally committed to
version control.

## B. Day 1 Scenario-Based Questions

### Scenario 1: Your company creates AWS infrastructure manually. Deployments are slow and environments differ. What would you recommend?

**Answer:** Adopt Infrastructure as Code. Define infrastructure in
Terraform configuration, store it in version control, review changes
through plans and apply approved changes. This improves repeatability,
consistency and auditability.

### Scenario 2: A team needs identical Development and QA infrastructure.

**Answer:** Use reusable Terraform configuration with input variables
and environment-specific values. The same configuration can create
resources with different names, sizes or settings.

### Scenario 3: A manager asks whether Terraform is used to configure software inside every EC2 instance.

**Answer:** Terraform can provision the EC2 instance and can integrate
with configuration tools, but Ansible or another
configuration-management tool is commonly used for detailed
operating-system and application configuration.

### Scenario 4: You run `terraform plan`. Does it create an EC2 instance?

**Answer:** No. `terraform plan` previews the proposed actions. The
resources are created only when the plan is applied.

### Scenario 5: You run `terraform validate` successfully, but `terraform apply` fails because AWS credentials are missing.

**Answer:** Validation checks configuration structure and consistency;
it does not guarantee valid AWS authentication or permissions. Configure
credentials through a supported secure mechanism and retry.

### Scenario 6: A developer accidentally commits a state file containing sensitive information to a public repository.

**Answer:** Treat the data as exposed. Restrict or remove public access,
follow the organisation's incident-response process, rotate any exposed
credentials/secrets, and secure the state backend. Simply deleting the
latest Git commit may not remove copies from history or forks.

### Scenario 7: You need to know what Terraform will change before deploying.

**Answer:** Run `terraform plan`, inspect resource creation, updates,
replacements and deletions, and apply only after reviewing the proposed
actions.

### Scenario 8: Your team wants to track infrastructure changes and review who changed configuration.

**Answer:** Store Terraform configuration in Git, use pull requests and
reviews, and follow an approved plan/apply workflow. Protect state
separately.

## C. Day 1 Practical Command Revision

``` bash
terraform version
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform show
terraform output
terraform destroy
```

------------------------------------------------------------------------

# Day 2 --- Providers and Resources

## A. Interview Questions and Answers

### 1. What is a Terraform provider?

A provider is a plugin that allows Terraform to communicate with an
external platform or service through its APIs.

### 2. Give examples of Terraform providers.

AWS, AzureRM, Google Cloud and Kubernetes are examples.

### 3. What is the purpose of the `terraform` block?

It configures Terraform itself, including required Terraform CLI
versions, provider requirements and backend configuration.

### 4. What is `required_version`?

It specifies the Terraform CLI versions compatible with the
configuration.

``` hcl
terraform {
  required_version = ">= 1.5.0"
}
```

### 5. What is `required_providers`?

It declares which providers the configuration requires, their source
addresses and acceptable version constraints.

``` hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

The version constraint is an example; choose a supported version
appropriate to the project.

### 6. What is the difference between `required_providers` and `provider`?

`required_providers` declares provider source and version requirements.
A `provider` block configures an instance of that provider, such as the
AWS region.

### 7. How do you configure the AWS provider?

``` hcl
provider "aws" {
  region = "ap-south-1"
}
```

### 8. How does Terraform authenticate to AWS?

Terraform uses the AWS provider's supported credential chain. Common
options include AWS CLI shared credentials, environment variables, IAM
roles attached to execution environments and assumed/federated roles.

### 9. Should AWS access keys be hardcoded in Terraform files?

No. Do not hardcode access keys or secret keys in configuration or
commit them to Git. Prefer IAM roles or another secure credential
mechanism.

### 10. What is a resource in Terraform?

A resource is a block that declares an infrastructure object Terraform
should manage, such as an EC2 instance, VPC or S3 bucket.

### 11. Explain the syntax of a resource block.

``` hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

`aws_instance` is the resource type, and `web` is the local name chosen
for this resource in the module.

### 12. What is the difference between a resource type and a resource name?

The resource type identifies the provider resource, such as
`aws_instance`. The local name, such as `web`, is chosen by the
configuration author to refer to that resource inside the module.

### 13. What is the difference between arguments and attributes?

Arguments are values supplied to configure a resource. Attributes are
values exposed by the resource, such as an EC2 instance ID or public IP.

### 14. How do you reference an EC2 instance ID?

``` hcl
aws_instance.web.id
```

### 15. What is an implicit dependency?

An implicit dependency is inferred by Terraform when one resource
references an attribute of another resource.

### 16. What is an explicit dependency?

An explicit dependency is declared using `depends_on` when Terraform
cannot infer a genuine dependency from normal references.

### 17. What is a provider alias?

A provider alias allows multiple configurations of the same provider,
such as AWS configurations for different regions.

### 18. How do you use multiple AWS regions?

Declare multiple AWS provider blocks, assign an alias to the additional
provider and select it in a resource using the `provider` meta-argument.

``` hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "singapore" {
  provider = aws.singapore
  bucket   = "replace-with-a-globally-unique-name"
}
```

### 19. What does `terraform init` do with providers?

It downloads and installs the required provider plugins and creates or
updates the dependency lock file.

### 20. What is `.terraform.lock.hcl`?

It records the selected provider versions and checksums so that provider
selections can be reproduced consistently. It is normally committed to
version control.

### 21. Are `main.tf`, `providers.tf` and `variables.tf` mandatory filenames?

No. They are common organisational conventions. Terraform loads all
`.tf` files in the same module directory together.

### 22. What is the purpose of `terraform.tfvars`?

It provides input variable values. Terraform automatically loads the
conventional `terraform.tfvars` and `terraform.tfvars.json` files from
the root module.

## B. Day 2 Scenario-Based Questions

### Scenario 1: Terraform reports that AWS credentials cannot be found.

**Answer:** Configure credentials through the AWS CLI/shared
credentials, environment variables, an attached IAM role or a supported
federated/assumed-role mechanism. Verify the identity with
`aws sts get-caller-identity`.

### Scenario 2: You need to create a subnet inside a VPC.

**Answer:** Reference the VPC ID in the subnet configuration. Terraform
will infer the dependency.

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

### Scenario 3: You need to create resources in Mumbai and Singapore.

**Answer:** Configure two AWS provider instances, give one an alias, and
select the appropriate provider in each resource.

### Scenario 4: Your Terraform configuration uses an invalid AMI ID.

**Answer:** Check that the AMI exists, is available in the configured
region and is accessible to the account. Replace the placeholder or
invalid value with a valid region-specific AMI, then run plan again.

### Scenario 5: `terraform init` reports a provider requirement or version issue.

**Answer:** Review the provider source and version constraint in
`required_providers`, confirm the selected version is compatible, and
initialise again. Avoid changing provider versions casually in
production; review the lock-file changes.

### Scenario 6: You have manually created an AWS resource and want Terraform to manage it.

**Answer:** Define a matching resource block and use Terraform's import
workflow, such as an `import` block or `terraform import` where
appropriate. Then reconcile the configuration with the real resource and
review the plan. Importing associates an existing object with state; it
does not automatically generate a complete configuration.

### Scenario 7: Terraform must wait for a prerequisite resource, but there is no direct attribute reference.

**Answer:** Use `depends_on` to express the genuine dependency
explicitly. Do not add dependencies without a real requirement.

### Scenario 8: You need to know whether a resource will be replaced before applying.

**Answer:** Run `terraform plan` and inspect whether the provider marks
an argument change as requiring replacement. Do not assume every
argument change is an in-place update.

## C. Day 2 Practical Resource Example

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

variable "ami_id" {
  type = string
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
  }
}

output "instance_id" {
  value = aws_instance.web.id
}
```

Supply a valid AMI ID for the configured region and configure AWS
credentials securely before applying.

------------------------------------------------------------------------

# Day 3 --- Variables, Outputs and Locals

## A. Interview Questions and Answers

### 1. What are input variables?

Input variables allow values to be passed into Terraform configuration.
They make configuration reusable and reduce hardcoding.

### 2. How do you declare and reference a variable?

``` hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

Reference it using `var.instance_type`.

### 3. What are common Terraform variable types?

`string`, `number`, `bool`, `list`, `set`, `map` and `object`. Terraform
also supports `tuple` and other complex type constraints.

### 4. Difference between list and set?

A list is ordered and may contain duplicates. A set contains unique
values and does not preserve list order.

### 5. Difference between map and object?

A map has values of one element type, indexed by keys. An object has a
defined set of named attributes, and each attribute can have its own
type.

### 6. What happens if a variable has a default?

The variable becomes optional. Terraform uses the default if no
higher-precedence value is supplied.

### 7. What happens if a required variable has no default?

Terraform must obtain a value from another input source. It may prompt
interactively or report an unset required variable.

### 8. What is `terraform.tfvars`?

It is a conventional variable-definition file automatically loaded by
Terraform when present in the root module.

### 9. What is an auto tfvars file?

A file ending in `.auto.tfvars` or `.auto.tfvars.json` is automatically
loaded by Terraform.

### 10. How do you pass a variable using the CLI?

``` bash
terraform plan -var="instance_type=t3.small"
```

### 11. How do you pass a variable file?

``` bash
terraform plan -var-file="qa.tfvars"
```

### 12. How do you pass a variable through an environment variable?

Use the `TF_VAR_` prefix.

``` bash
export TF_VAR_instance_type="t3.small"
terraform plan
```

### 13. Explain variable precedence.

In general, from lower to higher precedence: 1. Variable default. 2.
Environment variables (`TF_VAR_...`). 3. `terraform.tfvars` and
`terraform.tfvars.json`. 4. Automatically loaded `*.auto.tfvars` and
`*.auto.tfvars.json` files, in lexical filename order. 5. CLI `-var` and
`-var-file` options, in the order supplied.

Later values at the same precedence level generally take precedence.

### 14. What is a sensitive variable?

A variable marked `sensitive = true` is redacted in supported Terraform
CLI output.

``` hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

### 15. Does `sensitive = true` encrypt a secret in state?

No. Sensitive marking redacts supported display output; the value may
still be stored in state and plan files. Secure the backend and restrict
access. Use a secrets manager for production secrets where appropriate.

### 16. What is variable validation?

Validation checks whether an input meets a condition.

``` hcl
variable "environment" {
  type = string

  validation {
    condition     = contains(["dev", "qa", "prod"], var.environment)
    error_message = "Environment must be dev, qa, or prod."
  }
}
```

### 17. What are output values?

Outputs expose selected values from a module, such as an EC2 ID, public
IP or load balancer DNS name.

### 18. How do you declare an output?

``` hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

### 19. How do you view outputs?

Use `terraform output` or `terraform output instance_id`.

### 20. What are local values?

Locals assign names to expressions so they can be reused within a
module. They are declared in a `locals` block and referenced using
`local.<name>`.

### 21. Can locals be overridden using `-var`?

No. Locals are calculated from configuration expressions. They are not
input variables.

### 22. Difference between input variables and locals?

Input variables receive values from users or automation. Locals
calculate and reuse expressions inside a module.

### 23. Difference between variables and outputs?

Variables provide inputs to a module. Outputs expose selected results
from a module.

### 24. Why avoid hardcoding?

Hardcoding reduces reusability and makes environment-specific changes
difficult. Variables allow the same configuration to be used with
different values.

### 25. Can outputs be sensitive?

Yes. Use `sensitive = true` in an output block. This redacts supported
CLI display but does not remove the value from state.

### 26. Can a parent module use a child module output?

Yes. The parent can reference it using
`module.<module_name>.<output_name>`.

## B. Day 3 Scenario-Based Questions

### Scenario 1: Dev, QA and Production use the same EC2 configuration but different instance types.

**Answer:** Declare `instance_type` as an input variable and supply
different values using environment-specific tfvars files, such as
`dev.tfvars`, `qa.tfvars` and `prod.tfvars`.

### Scenario 2: A variable defaults to `t3.micro`, but one run needs `t3.small`.

**Answer:**

``` bash
terraform plan -var="instance_type=t3.small"
```

### Scenario 3: A variable is set in its default, an environment variable and `terraform.tfvars`. Which value wins?

**Answer:** The `terraform.tfvars` value takes precedence over the
environment variable and default, assuming no higher-precedence auto
tfvars or CLI override is supplied.

### Scenario 4: You need to supply a database password without displaying it in normal Terraform CLI output.

**Answer:** Mark the variable `sensitive = true` and supply the secret
securely. Protect state and plan files because sensitive marking does
not encrypt them.

### Scenario 5: Every AWS resource needs common Project and Environment tags.

**Answer:** Define a local map and merge it into each resource's tags.

``` hcl
locals {
  common_tags = {
    Project     = "EmployeeApp"
    Environment = var.environment
  }
}
```

Use:

``` hcl
tags = merge(local.common_tags, { Name = "web-server" })
```

### Scenario 6: You need to display an EC2 public IP after apply.

**Answer:**

``` hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}
```

### Scenario 7: Only `t3.micro`, `t3.small` and `t3.medium` should be accepted.

**Answer:** Use variable validation with `contains()` to allow only
those values.

### Scenario 8: You have a list of availability zones and need the first one.

**Answer:** Use `var.availability_zones[0]`. Ensure the list contains at
least one element.

## C. Day 3 Practical Example

`variables.tf`:

``` hcl
variable "ami_id" {
  type = string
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
```

Example `terraform.tfvars`:

``` hcl
ami_id        = "YOUR_VALID_REGION_SPECIFIC_AMI_ID"
instance_type = "t3.micro"
environment   = "dev"
project_name  = "employee-app"
```

Replace the AMI placeholder with a valid AMI ID for the configured AWS
region.

------------------------------------------------------------------------

# Day 4 --- Resource Meta-Arguments

## A. Interview Questions and Answers

### 1. What are Terraform meta-arguments?

Meta-arguments are special arguments that control how Terraform manages
resources or modules, including repetition, dependencies and lifecycle
behaviour.

### 2. What is `count`?

`count` creates multiple instances of a resource or module. It takes a
number.

### 3. What is `count.index`?

It identifies each instance created with `count`. The index starts at
zero.

### 4. How do you reference a resource created using count?

Use a numerical index, for example `aws_instance.web[0].id`. To collect
IDs from all instances, use `aws_instance.web[*].id`.

### 5. What is `for_each`?

`for_each` creates multiple instances from a map or a set of strings.
Each instance is identified by a key.

### 6. What is `each.key`?

It is the current key for a `for_each` instance. For a set of strings,
it is the string itself.

### 7. What is `each.value`?

It is the value associated with the current key in a map. For a set of
strings, `each.value` equals `each.key`.

### 8. Difference between count and for_each?

`count` uses numerical indexes and is useful for interchangeable
instances. `for_each` uses keys from a map or set and is useful when
instances have meaningful identities or different configurations.

### 9. When would you prefer for_each?

Prefer it when each resource has a meaningful unique key, such as `web`,
`app` and `db`, or when each instance has different settings.

### 10. What can happen if an element is removed from the middle of a count-based list?

Terraform tracks count instances by index. Removing or reordering list
elements can shift which value is associated with an index and may cause
unnecessary changes or replacements. Review the plan carefully.

### 11. What happens when a key is removed from a for_each map?

Terraform plans to destroy the instance associated with the removed key.
Instances with unchanged keys retain their identities.

### 12. Can for_each use a list directly?

`for_each` accepts a map or a set of strings. Convert a list of unique
strings using `toset()`, or use a map. A set removes duplicates and does
not preserve list order.

### 13. What is depends_on?

It explicitly declares a dependency when Terraform cannot infer it from
references in the configuration.

### 14. What is an implicit dependency?

Terraform automatically identifies a dependency when one resource
references an attribute of another resource.

### 15. What is an explicit dependency?

A dependency declared by the author using `depends_on`.

### 16. Difference between implicit and explicit dependencies?

Implicit dependencies are inferred from resource references. Explicit
dependencies are declared using `depends_on` when a real dependency is
not otherwise visible to Terraform.

### 17. What is a lifecycle block?

It contains meta-arguments that customise certain resource lifecycle
behaviours, such as replacement ordering, destruction protection and
ignoring selected changes.

### 18. What is create_before_destroy?

It tells Terraform to create a replacement resource before destroying
the existing resource when replacement is required.

### 19. Does create_before_destroy guarantee zero downtime?

No. Downtime depends on architecture, health checks, traffic routing,
quotas, naming constraints and whether both resources can coexist.

### 20. What is prevent_destroy?

It prevents Terraform from planning destruction of a resource while the
`prevent_destroy` rule remains in its configuration.

### 21. Does prevent_destroy protect a resource if its resource block is removed?

No. Removing the resource block also removes the lifecycle rule. Use
provider-side deletion protection, backups and access controls as
additional safeguards.

### 22. What is ignore_changes?

It tells Terraform to ignore changes to specified resource attributes
when planning updates.

### 23. When would you use ignore_changes?

When an attribute is intentionally managed outside Terraform and
Terraform should not reconcile changes to it. Use it carefully because
it can hide drift.

### 24. Can depends_on be used with modules?

Yes. A module block can use `depends_on` to declare dependencies on
resources or other modules.

### 25. Should depends_on be used everywhere?

No. Prefer implicit dependencies through resource references. Use
`depends_on` only when a genuine dependency cannot be expressed through
references.

## B. Day 4 Scenario-Based Questions

### Scenario 1: Your company needs 10 identical EC2 instances.

**Answer:** Use `count = 10` if the instances are interchangeable and
index-based identity is appropriate.

### Scenario 2: You need Web, App and DB EC2 instances, each with a different instance type.

**Answer:** Use `for_each` with a map.

``` hcl
for_each = {
  web = "t3.micro"
  app = "t3.small"
  db  = "t3.medium"
}
```

Use `each.key` for the name and `each.value` for the instance type.

### Scenario 3: You remove the `app` key from the for_each map.

**Answer:** Terraform plans to destroy the instance associated with
`app`. The `web` and `db` instances retain their keys and identities.
Review the plan before applying.

### Scenario 4: A subnet must be created inside a VPC.

**Answer:** Reference the VPC ID in the subnet, for example
`vpc_id = aws_vpc.main.id`. This creates an implicit dependency.

### Scenario 5: Terraform must wait for a prerequisite resource, but there is no attribute reference connecting it to the resource being created.

**Answer:** Use `depends_on` if the dependency is genuine and necessary.

### Scenario 6: You need to replace an EC2 instance while creating the replacement first.

**Answer:** Use:

``` hcl
lifecycle {
  create_before_destroy = true
}
```

Check that both instances can coexist and that the surrounding
architecture supports the replacement.

### Scenario 7: A production database must not be accidentally destroyed by Terraform.

**Answer:** Use `prevent_destroy = true`, enable cloud-provider deletion
protection where available and maintain backups. `prevent_destroy` is
not a substitute for backups.

### Scenario 8: An external process updates a specific tag and Terraform should not revert it.

**Answer:** Consider:

``` hcl
lifecycle {
  ignore_changes = [
    tags["ExternalOwner"]
  ]
}
```

Confirm that external ownership is intentional and document it.

### Scenario 9: You have three resources with stable names and different settings.

**Answer:** Use `for_each` with a map so each instance has a meaningful
key and its own configuration.

### Scenario 10: You need three interchangeable resources and do not need stable named keys.

**Answer:** `count` may be appropriate. Consider whether future list
reordering could cause index-related changes.

## C. Day 4 Practical Examples

### Create two EC2 instances using count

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

### Create EC2 instances using for_each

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

### Create an implicit dependency

``` hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

### Create an explicit dependency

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
when the dependency is genuinely required.

------------------------------------------------------------------------

# Consolidated Revision --- Days 1 to 4

## Must-Know Definitions

  -----------------------------------------------------------------------
  Topic                               Interview-ready definition
  ----------------------------------- -----------------------------------
  Terraform                           An IaC tool used to define and
                                      manage infrastructure through
                                      configuration.

  IaC                                 Managing infrastructure using
                                      machine-readable configuration
                                      rather than manual steps.

  HCL                                 HashiCorp Configuration Language
                                      used to write Terraform
                                      configuration.

  Provider                            A plugin that allows Terraform to
                                      interact with a platform or
                                      service.

  Resource                            A configuration block representing
                                      an infrastructure object Terraform
                                      manages.

  State                               Data Terraform uses to track
                                      managed resources and their
                                      attributes.

  Variable                            An input used to make configuration
                                      reusable.

  Output                              A value exposed from a module.

  Local                               A named expression reusable within
                                      a module.

  Meta-argument                       A special argument controlling
                                      resource or module behaviour.

  count                               Creates multiple instances
                                      identified by numerical indexes.

  for_each                            Creates multiple instances
                                      identified by keys.

  depends_on                          Explicitly declares a dependency.

  lifecycle                           Controls selected resource
                                      lifecycle behaviours.
  -----------------------------------------------------------------------

## Important Command Sequence

``` bash
terraform version
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```

## Practical Completion Checklist

### Day 1

-   [ ] Explain Terraform and IaC.
-   [ ] Explain Terraform vs Ansible.
-   [ ] Explain declarative vs imperative.
-   [ ] Explain Terraform's high-level architecture.
-   [ ] Explain providers, resources and state.
-   [ ] Run the basic Terraform workflow.

### Day 2

-   [ ] Explain the `terraform` and `provider` blocks.
-   [ ] Configure AWS credentials securely.
-   [ ] Write an AWS resource block.
-   [ ] Explain arguments and attributes.
-   [ ] Explain implicit and explicit dependencies.
-   [ ] Configure provider aliases.

### Day 3

-   [ ] Declare variables and common data types.
-   [ ] Assign values through defaults, tfvars, CLI and environment
    variables.
-   [ ] Explain variable precedence.
-   [ ] Explain sensitive variables and state security.
-   [ ] Write validation rules.
-   [ ] Create outputs and locals.
-   [ ] Build an EC2 configuration using variables, locals and outputs.

### Day 4

-   [ ] Create resources using `count` and `count.index`.
-   [ ] Create resources using `for_each` with a set and map.
-   [ ] Explain `each.key` and `each.value`.
-   [ ] Explain count vs for_each.
-   [ ] Explain implicit and explicit dependencies.
-   [ ] Use `depends_on` appropriately.
-   [ ] Explain `create_before_destroy`.
-   [ ] Explain `prevent_destroy` and its limitations.
-   [ ] Explain `ignore_changes` and its risks.

------------------------------------------------------------------------

# Practical Safety and GitHub Notes

1.  Run `terraform fmt`, `terraform validate` and `terraform plan`
    before applying.
2.  Review plans carefully, especially proposed replacements and
    deletions.
3.  Use an AMI ID valid for the configured AWS region.
4.  Configure AWS credentials through a secure mechanism; never hardcode
    access keys.
5.  Do not commit secrets, state files or saved plans containing
    sensitive values to a public repository.
6.  `sensitive = true` redacts supported CLI output; it does not encrypt
    state or plan files.
7.  `prevent_destroy` is not a backup or a complete cloud
    deletion-protection strategy.
8.  `create_before_destroy` does not guarantee zero downtime.
9.  Use `ignore_changes` only when external management of an attribute
    is intentional.
10. Destroy temporary practice infrastructure after confirming it is
    safe to remove, to avoid unnecessary cloud charges.

## Suggested GitHub Repository Structure

``` text
terraform-learning/
├── README.md
├── day-01-fundamentals/
│   └── README.md
├── day-02-providers-resources/
│   └── README.md
├── day-03-variables-outputs-locals/
│   └── README.md
└── day-04-meta-arguments/
    └── README.md
```

You can keep this consolidated file as
`Terraform_Day_01_to_04_Interview_Preparation.md`, or split the sections
into the four day-specific folders.

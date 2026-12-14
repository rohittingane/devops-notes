# 🌍 Terraform Master Cheat Sheet (Beginner to Capstone)

> Study notes covering TerraWeek (Days 61-67): intro, providers/resources/dependencies, variables/outputs/data/expressions, state and backends, modules, EKS, and workspaces with a multi-environment capstone.
> Every term is explained word by word, with small HCL examples you can type and run.

---

## 📑 Table of Contents

1. [What is Terraform?](#-1-what-is-terraform)
2. [Install and Setup](#-2-install-and-setup)
3. [HCL Language Basics](#-3-hcl-language-basics)
4. [The Core Workflow](#-4-the-core-workflow)
5. [Providers and Resources](#-5-providers-and-resources)
6. [Dependencies and Lifecycle](#-6-dependencies-and-lifecycle)
7. [Variables](#-7-variables)
8. [Outputs](#-8-outputs)
9. [Data Sources](#-9-data-sources)
10. [Locals, Expressions and Functions](#-10-locals-expressions-and-functions)
11. [Loops: count, for_each, dynamic](#-11-loops-count-for_each-dynamic)
12. [State Management](#-12-state-management)
13. [Remote Backend (S3 + DynamoDB)](#-13-remote-backend-s3--dynamodb)
14. [Import, State Surgery and Drift](#-14-import-state-surgery-and-drift)
15. [Modules](#-15-modules)
16. [EKS Cluster with Modules](#-16-eks-cluster-with-modules)
17. [Workspaces and Multi-Environment](#-17-workspaces-and-multi-environment)
18. [Best Practices](#-18-best-practices)
19. [Common Errors and Fixes](#-19-common-errors-and-fixes)
20. [Day-by-Day Concept Map](#-20-day-by-day-concept-map)

---

## 📘 1. What is Terraform?

### Infrastructure as Code (IaC)

| Word | Meaning |
|------|---------|
| **Infrastructure** | Servers, networks, databases, load balancers, clusters: the "things" your app runs on |
| **as Code** | You describe them in text files instead of clicking in a web console |
| **IaC** | Text files that can be versioned in Git, reviewed, repeated, and shared |

**Why it matters**

- Clicking in the console is slow, hard to repeat, and nobody remembers what was clicked.
- Code gives you history (Git), review (pull requests), and repeatability (same file, same result).
- You can delete and rebuild an entire environment with one command.

### Terraform in one paragraph

Terraform is a tool by HashiCorp. You write what you **want** (for example "one VPC and one server"). Terraform compares it with what **exists**, then makes the cloud match your description.

| Word | Meaning |
|------|---------|
| **Declarative** | You describe the end result, not the steps. Terraform works out the steps. |
| **Cloud-agnostic** | Works with AWS, Azure, GCP, Kubernetes, GitHub and many more through plugins called providers. |
| **Desired state** | What your `.tf` files say should exist. |
| **Current state** | What Terraform recorded as existing (the state file). |
| **Plan** | The difference between desired and current state. |

### Terraform vs other tools

| Tool | Style | Scope | One-line difference |
|------|-------|-------|---------------------|
| **Terraform** | Declarative | Any cloud | Provisions infra, has state, many providers |
| **CloudFormation** | Declarative | AWS only | Same idea but locked to AWS |
| **Ansible** | Mostly procedural | Config management | Best at configuring software on servers, not creating cloud infra |
| **Pulumi** | Declarative engine | Any cloud | Same goal, but you write in Python/TypeScript/Go |

---

## 🔧 2. Install and Setup

```bash
# macOS
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Windows
choco install terraform

# Verify (any OS)
terraform -version
```

### Give Terraform access to AWS

```bash
aws configure                 # enter Access Key ID, Secret Key, region, output format
aws sts get-caller-identity   # prove the credentials work (shows account ID and ARN)
```

| Word | Meaning |
|------|---------|
| **IAM user** | A cloud identity for a person or program |
| **Access key** | A username/password pair for programs (ID + secret) |
| **Region** | A geographic AWS location, such as `ap-south-1` |
| **ARN** | Amazon Resource Name, the unique address of any AWS thing |

> ⚠️ Never put access keys inside `.tf` files or Git. Use `aws configure`, environment variables, or IAM roles.

### Handy cost warning

Resources cost money while they exist. Always finish a lab with `terraform destroy`.

---

## 🧱 3. HCL Language Basics

HCL = **HashiCorp Configuration Language**. Files end in `.tf`.

### Anatomy of a block

```hcl
resource "aws_s3_bucket" "logs" {      # block type, label 1, label 2
  bucket = "my-unique-bucket-name"     # argument: name = value
}
```

| Part | Meaning |
|------|---------|
| `resource` | **Block type**. Says what kind of thing this is. |
| `"aws_s3_bucket"` | **Resource type**. Provider prefix (`aws`) plus the thing (`s3_bucket`). |
| `"logs"` | **Local name**. Your nickname, used for references. Unique per type. |
| `{ ... }` | Body of the block |
| `bucket = "..."` | **Argument**: an input you set |
| Attribute | A value you can read after creation, such as `.id` or `.arn` |

### Block types you will meet

| Block | Purpose |
|-------|---------|
| `terraform` | Settings: required version, providers, backend |
| `provider` | Configure a plugin (region, credentials) |
| `resource` | Create and manage a thing |
| `data` | Read something that already exists |
| `variable` | An input |
| `output` | A value printed or exported |
| `locals` | Named internal values |
| `module` | Call a reusable folder of code |

### Data types

| Type | Example |
|------|---------|
| `string` | `"hello"` |
| `number` | `3`, `2.5` |
| `bool` | `true`, `false` |
| `list` | `["a", "b"]` (ordered, index from 0) |
| `map` | `{ env = "dev", team = "ops" }` (key to value) |
| `set` | Like a list but unique, unordered |
| `object` | Map with a fixed shape and mixed types |

### Comments and references

```hcl
# single-line comment
// also single-line
/* multi-line
   comment */

# Reference format:  <type>.<local_name>.<attribute>
aws_vpc.main.id
var.region               # an input variable
local.name_prefix        # a local value
data.aws_ami.al2.id      # a data source
module.vpc.vpc_id        # a module output
```

### String interpolation

```hcl
name = "${var.project}-${var.env}-server"   # becomes e.g. "demo-dev-server"
```

### Typical file layout

| File | Holds |
|------|-------|
| `providers.tf` | `terraform` and `provider` blocks |
| `main.tf` | Main resources |
| `variables.tf` | Input variables |
| `outputs.tf` | Outputs |
| `locals.tf` | Local values |
| `terraform.tfvars` | Variable values |

Terraform reads **all** `.tf` files in a folder together. The file names are only for humans.

---

## 🔁 4. The Core Workflow

```
 write  ->  init  ->  plan  ->  apply  ->  (change code)  ->  plan  ->  apply  ->  destroy
```

| Step | Command | Plain-English meaning |
|------|---------|----------------------|
| 1 | `terraform init` | Download providers and modules, set up the backend |
| 2 | `terraform fmt` | Tidy the formatting |
| 3 | `terraform validate` | Check syntax and internal logic (no cloud calls) |
| 4 | `terraform plan` | Preview changes; nothing is changed |
| 5 | `terraform apply` | Make the changes (asks `yes`) |
| 6 | `terraform destroy` | Delete everything this config manages |

### Your first config: S3 bucket and EC2

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "demo" {
  bucket = "terraweek-yourname-2026"   # must be globally unique
}

resource "aws_instance" "demo" {
  ami           = "ami-xxxxxxxx"       # region specific
  instance_type = "t2.micro"

  tags = {
    Name = "TerraWeek-Day1"
  }
}
```

### Reading plan symbols

| Symbol | Meaning |
|--------|---------|
| `+` | Will be **created** |
| `-` | Will be **destroyed** |
| `~` | Will be **changed in place** |
| `-/+` | Will be **destroyed and recreated** (replacement) |
| `<=` | Will be **read** (data source) |

A tag change is usually `~` (in place). Changing something like an AMI is usually `-/+`.

### What `init` creates

| Item | What it is |
|------|-----------|
| `.terraform/` | Downloaded provider plugins and modules. Do not commit. |
| `.terraform.lock.hcl` | Records exact provider versions and checksums so teammates get the same ones. |

### How Terraform knows what to create

Apply does **not** blindly create things. It reads the state file, sees the bucket already recorded, and so only plans the new instance. State is the bridge between your code and reality.

### Useful flags

```bash
terraform plan -out=tfplan           # save the plan
terraform apply tfplan               # apply exactly that plan
terraform apply -auto-approve        # skip the yes prompt (CI only, be careful)
terraform destroy -target=aws_instance.demo   # destroy one thing
terraform plan -destroy              # preview a destroy
```

---

## 🔌 5. Providers and Resources

### Provider

A **provider** is a plugin that teaches Terraform how to talk to one platform's API.

```hcl
terraform {
  required_version = ">= 1.5.0"       # Terraform CLI version rule

  required_providers {
    aws = {
      source  = "hashicorp/aws"       # registry address: namespace/name
      version = "~> 5.0"              # version rule
    }
  }
}

provider "aws" {
  region = var.region
}
```

### Version constraints

| Constraint | Meaning | Allowed examples |
|-----------|---------|------------------|
| `= 5.0.0` | Exactly this version | 5.0.0 only |
| `>= 5.0` | This or anything newer | 5.0, 5.9, 6.2, 7.0 |
| `~> 5.0` | Pessimistic: stay in major 5 | 5.0, 5.9 (not 6.0) |
| `~> 5.1.0` | Only patch updates | 5.1.0, 5.1.9 (not 5.2) |
| `>= 5.0, < 6.0` | A range | 5.x only |

The lock file then freezes the exact version picked. Upgrade deliberately with `terraform init -upgrade`.

### Multiple provider configs (alias)

```hcl
provider "aws" {
  region = "us-east-1"
  alias  = "virginia"
}

resource "aws_s3_bucket" "x" {
  provider = aws.virginia
  bucket   = "bucket-in-virginia"
}
```

### Building a network stack

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"                 # 65,536 addresses
  tags = { Name = "TerraWeek-VPC" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id  # reference creates a dependency
  cidr_block              = "10.0.1.0/24"    # 256 addresses
  map_public_ip_on_launch = true
  tags = { Name = "TerraWeek-Public-Subnet" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"                 # all internet traffic
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name   = "web-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"                       # all protocols
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "main" {
  ami                         = "ami-xxxxxxxx"
  instance_type               = "t2.micro"
  subnet_id                   = aws_subnet.public.id
  vpc_security_group_ids      = [aws_security_group.web.id]
  associate_public_ip_address = true
  tags = { Name = "TerraWeek-Server" }
}
```

| Word | Meaning |
|------|---------|
| **VPC** | Your private virtual network in AWS |
| **CIDR** | Notation for an IP range: `10.0.0.0/16` |
| **Subnet** | A slice of the VPC |
| **Internet Gateway (IGW)** | The door from the VPC to the internet |
| **Route table** | Rules saying where traffic goes |
| **Security group** | A virtual firewall for instances |
| **Ingress / Egress** | Inbound / outbound traffic rules |
| **AMI** | The machine image (OS template) an instance boots from |

> Tip: if SSH fails, check the security group, public IP, route table and internet gateway, in that order.

---

## 🔗 6. Dependencies and Lifecycle

### Implicit dependency (automatic)

When one resource **references** another, Terraform builds an order for you.

```hcl
vpc_id = aws_vpc.main.id     # subnet waits for VPC
```

Create order: parents first. Destroy order: reverse (children first).

### Explicit dependency (`depends_on`)

Use when there is **no reference** but order still matters.

```hcl
resource "aws_s3_bucket" "logs" {
  bucket     = "my-app-logs-2026"
  depends_on = [aws_instance.main]
}
```

Real uses: an IAM policy must be attached before an app starts using it; a database must be ready before a seed script runs.

### Dependency graph

```bash
terraform graph                      # prints DOT text
terraform graph | dot -Tpng > graph.png   # needs Graphviz
```

### Lifecycle block

```hcl
resource "aws_instance" "main" {
  # ...
  lifecycle {
    create_before_destroy = true
    prevent_destroy       = false
    ignore_changes        = [tags]
  }
}
```

| Argument | What it does | When to use |
|----------|--------------|-------------|
| `create_before_destroy` | Builds the replacement first, then deletes the old one | Avoid downtime when a replacement is forced |
| `prevent_destroy` | Makes any plan that destroys it fail | Protect databases and critical buckets |
| `ignore_changes` | Ignores listed attributes when comparing | Something else edits them (auto-scaling, tags added by other tools) |
| `replace_triggered_by` | Forces replacement when another thing changes | Roll servers when a config resource changes |

---

## 🎛️ 7. Variables

A **variable** is an input, like a function parameter.

```hcl
variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

variable "project_name" {
  type = string           # no default: Terraform will ask for it
}

variable "allowed_ports" {
  type    = list(number)
  default = [22, 80, 443]
}

variable "extra_tags" {
  type    = map(string)
  default = {}
}

variable "environment" {
  type    = string
  default = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "environment must be dev, staging or prod."
  }
}

variable "db_password" {
  type      = string
  sensitive = true        # hidden in plan/apply output
}
```

Use it: `var.region`.

| Argument | Meaning |
|----------|---------|
| `type` | Allowed data type |
| `default` | Value if none supplied (makes it optional) |
| `description` | Human help text |
| `validation` | Custom rule with error message |
| `sensitive` | Hide the value in output |
| `nullable` | Whether `null` is accepted |

### Setting values

```hcl
# terraform.tfvars  (loaded automatically)
project_name  = "terraweek"
environment   = "dev"
instance_type = "t2.micro"
```

```bash
terraform plan                              # uses terraform.tfvars
terraform plan -var-file="prod.tfvars"      # another file
terraform plan -var="instance_type=t2.nano" # single value
export TF_VAR_environment="staging"         # environment variable
```

### Precedence (lowest to highest, later wins)

| Order | Source |
|-------|--------|
| 1 (lowest) | `default` in the variable block |
| 2 | Environment variables `TF_VAR_name` |
| 3 | `terraform.tfvars` |
| 4 | `terraform.tfvars.json` |
| 5 | `*.auto.tfvars` (alphabetical) |
| 6 (highest) | `-var` and `-var-file` on the command line (in the order given) |

> Note: `terraform.tfvars` beats an env var. Passing `-var-file` explicitly does not stop `terraform.tfvars` from also loading; the CLI flag simply wins on conflicts.

---

## 📤 8. Outputs

An **output** prints a value after apply and lets modules hand values to their callers.

```hcl
output "instance_public_ip" {
  description = "Public IP of the web server"
  value       = aws_instance.main.public_ip
}

output "db_endpoint" {
  value     = aws_db_instance.main.endpoint
  sensitive = true
}
```

```bash
terraform output                       # all outputs
terraform output instance_public_ip    # one output
terraform output -raw instance_public_ip   # no quotes, ideal for scripts
terraform output -json                 # JSON for tools
```

---

## 🔎 9. Data Sources

A **data source** reads something that **already exists**. It never creates anything.

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

data "aws_availability_zones" "available" {
  state = "available"
}

# use them
ami               = data.aws_ami.amazon_linux.id
availability_zone = data.aws_availability_zones.available.names[0]
```

| | `resource` | `data` |
|--|-----------|--------|
| Creates things | Yes | No (read only) |
| Can be destroyed | Yes | No |
| Reference | `aws_vpc.main.id` | `data.aws_ami.x.id` |
| Use for | Things Terraform owns | Looking up existing things or the latest AMI |

---

## 🧮 10. Locals, Expressions and Functions

### Locals

A **local** is a named value computed once and reused. Not an input; callers cannot override it.

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_instance" "main" {
  # ...
  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-server"
  })
}
```

### variable vs local vs output vs data

| Item | Direction | Purpose |
|------|-----------|---------|
| `variable` | In | Value supplied from outside |
| `local` | Internal | Computed helper value |
| `output` | Out | Value shown or passed up |
| `data` | In (from cloud) | Read existing remote info |

### Conditional expression

```hcl
instance_type = var.environment == "prod" ? "t3.small" : "t2.micro"
#               condition                  ? if true   : if false
```

### For expressions

```hcl
upper_names = [for n in var.names : upper(n)]
name_map    = { for n in var.names : n => length(n) }
only_long   = [for n in var.names : n if length(n) > 3]
```

### Splat

```hcl
aws_instance.web[*].id     # list of all ids when using count
```

### Common functions (try them in `terraform console`)

| Function | Example | Result |
|----------|---------|--------|
| `upper` / `lower` | `upper("terraweek")` | `"TERRAWEEK"` |
| `join` | `join("-", ["terra","week"])` | `"terra-week"` |
| `split` | `split(",", "a,b")` | `["a","b"]` |
| `format` | `format("arn:aws:s3:::%s", "b")` | `"arn:aws:s3:::b"` |
| `length` | `length(["a","b"])` | `2` |
| `lookup` | `lookup({dev="t2.micro"}, "dev")` | `"t2.micro"` |
| `merge` | `merge({a=1},{b=2})` | `{a=1,b=2}` |
| `toset` | `toset(["a","b","a"])` | unique set |
| `element` | `element(["a","b"], 1)` | `"b"` |
| `contains` | `contains(["a"], "a")` | `true` |
| `cidrsubnet` | `cidrsubnet("10.0.0.0/16", 8, 1)` | `"10.0.1.0/24"` |
| `file` | `file("user_data.sh")` | file contents |
| `coalesce` | `coalesce("", "x")` | `"x"` |

`terraform console` is an interactive playground: type an expression, see the result.

---

## 🔂 11. Loops: count, for_each, dynamic

### `count` (N copies by number)

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
  tags = { Name = "web-${count.index}" }   # 0, 1, 2
}
# address: aws_instance.web[0]
```

### `for_each` (one per item, stable keys)

```hcl
resource "aws_s3_bucket" "b" {
  for_each = toset(["logs", "assets", "backup"])
  bucket   = "terraweek-${each.key}-2026"
}
# address: aws_s3_bucket.b["logs"]
```

Prefer `for_each` over `count` when items may be added or removed in the middle; `count` shifts index numbers and can recreate resources.

### `dynamic` blocks (repeat a nested block)

```hcl
resource "aws_security_group" "web" {
  name   = "web"
  vpc_id = var.vpc_id

  dynamic "ingress" {
    for_each = var.ingress_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

| Word | Meaning |
|------|---------|
| `dynamic "ingress"` | Generate many `ingress` blocks |
| `for_each` | The list to loop over |
| `content { }` | The body of each generated block |
| `ingress.value` | Current item (the iterator is named after the block) |

---

## 🗂️ 12. State Management

### What is state?

The **state file** (`terraform.tfstate`) is JSON that maps each resource in your code to the real object in the cloud.

| It stores | Why |
|-----------|-----|
| Resource IDs and all attributes | So plan can compare with the real thing |
| Dependencies | To know destroy order |
| `serial` | Counter that rises on every state change (version of the state) |
| `lineage` | ID tying a state history together |
| Secrets in plain text (possible!) | Reason to protect it |

### State rules

- Never edit it by hand. Use `terraform state` commands.
- Never commit it to Git (may contain secrets, and causes merge conflicts).
- Use a remote backend for any team work.

### Inspecting state

```bash
terraform show                          # human-readable whole state
terraform state list                    # every tracked resource address
terraform state show aws_instance.main  # all attributes of one resource
terraform output                        # outputs stored in state
```

### Gitignore

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfstate.d/
crash.log
*.tfvars        # only if they hold secrets
```

Commit `.terraform.lock.hcl` in normal projects so everyone uses identical provider versions. (The capstone notes ignore it; either choice works, but be consistent.)

---

## ☁️ 13. Remote Backend (S3 + DynamoDB)

A **backend** decides where state is stored. Default is `local`. A remote backend gives safety, sharing and locking.

| Feature | Local | S3 + DynamoDB |
|---------|-------|---------------|
| Shared by team | No | Yes |
| Locking | No | Yes |
| Versioned history | No | Yes (S3 versioning) |
| Encrypted at rest | No | Yes |

### Create the backend infrastructure first

```bash
aws s3api create-bucket --bucket terraweek-state-NAME --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1

aws s3api put-bucket-versioning --bucket terraweek-state-NAME \
  --versioning-configuration Status=Enabled

aws dynamodb create-table --table-name terraweek-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST --region ap-south-1
```

### Configure it

```hcl
terraform {
  backend "s3" {
    bucket         = "terraweek-state-NAME"
    key            = "dev/terraform.tfstate"   # path inside the bucket
    region         = "ap-south-1"
    dynamodb_table = "terraweek-state-lock"    # lock table
    encrypt        = true
  }
}
```

Backend blocks cannot use variables; values must be literal (or supplied with `-backend-config`).

```bash
terraform init                  # offers to copy local state to S3: answer yes
terraform init -migrate-state   # force migration
terraform init -reconfigure     # switch backend without migrating
```

> Newer Terraform versions can lock directly in S3 (`use_lockfile = true`) without DynamoDB. The DynamoDB way is still widely used and is what these notes practised.

### Locking

While one person runs apply, a lock record (key `LockID`) is written. A second run fails with a lock error and shows a Lock ID. This stops two people corrupting state.

```bash
terraform force-unlock <LOCK_ID>   # only if sure nobody else is running
```

---

## 🧰 14. Import, State Surgery and Drift

### Import (adopt an existing resource)

```hcl
resource "aws_s3_bucket" "imported" {
  bucket = "terraweek-import-test-name"
}
```

```bash
terraform import aws_s3_bucket.imported terraweek-import-test-name
terraform plan        # aim for "No changes"; fix the code until true
```

Import only writes **state**. You must write the matching code yourself. Newer Terraform also has an `import { to = ..., id = ... }` block and `-generate-config-out` to draft code.

### State surgery

| Command | Use when |
|---------|----------|
| `terraform state mv A B` | You renamed a resource or moved it into a module and do not want it recreated |
| `terraform state rm A` | Stop managing something without deleting it in the cloud |
| `terraform state pull` | Download raw state (read-only look) |
| `terraform state push` | Upload state (dangerous) |

After `state mv`, update the `.tf` name too. Modern alternative: a `moved { from = ... to = ... }` block.

### Drift

**Drift** = reality changed outside Terraform (someone edited in the console).

```bash
terraform plan                    # shows the difference
terraform apply                   # option A: force reality back to the code
# option B: edit the code to accept the change
terraform apply -refresh-only     # just update state to match reality
```

Prevention: restrict console write access, change infra only through CI/CD, run regular `plan` checks.

---

## 📦 15. Modules

A **module** is a folder of `.tf` files you can call like a function: write once, reuse many times.

| Term | Meaning |
|------|---------|
| **Root module** | The folder where you run terraform commands |
| **Child module** | A module called by another via a `module` block |
| **Module inputs** | Its `variable` blocks |
| **Module outputs** | Its `output` blocks (the only way to read its internals) |

### Layout

```
terraform-modules/
  main.tf  variables.tf  outputs.tf  providers.tf
  modules/
    ec2-instance/   (main.tf, variables.tf, outputs.tf)
    security-group/ (main.tf, variables.tf, outputs.tf)
```

### Child module: EC2

```hcl
# modules/ec2-instance/variables.tf
variable "ami_id"             { type = string }
variable "instance_type"      { 
  type    = string
  default = "t2.micro"
}
variable "subnet_id"          { type = string }
variable "security_group_ids" { type = list(string) }
variable "instance_name"      { type = string }
variable "tags" {
  type    = map(string)
  default = {}
}

# modules/ec2-instance/main.tf
resource "aws_instance" "this" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids
  tags                   = merge(var.tags, { Name = var.instance_name })
}

# modules/ec2-instance/outputs.tf
output "instance_id" { value = aws_instance.this.id }
output "public_ip"   { value = aws_instance.this.public_ip }
output "private_ip"  { value = aws_instance.this.private_ip }
```

### Calling modules (same module, two servers)

```hcl
module "web_sg" {
  source        = "./modules/security-group"
  vpc_id        = aws_vpc.main.id
  sg_name       = "terraweek-web-sg"
  ingress_ports = [22, 80, 443]
  tags          = local.common_tags
}

module "web_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  subnet_id          = aws_subnet.public.id
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-web"
  tags               = local.common_tags
}

module "api_server" {
  source             = "./modules/ec2-instance"   # same code, new name
  ami_id             = data.aws_ami.amazon_linux.id
  subnet_id          = aws_subnet.public.id
  security_group_ids = [module.web_sg.sg_id]
  instance_name      = "terraweek-api"
  tags               = local.common_tags
}

output "web_server_ip" {
  value = module.web_server.public_ip     # module.<name>.<output>
}
```

### Registry module

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"   # <namespace>/<name>/<provider>
  version = "~> 5.0"

  name = "terraweek-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]

  enable_nat_gateway   = false
  enable_dns_hostnames = true
}
```

Then use `module.vpc.vpc_id` and `module.vpc.public_subnets[0]`.

### Source types

| Source | Example |
|--------|---------|
| Local path | `./modules/ec2-instance` |
| Registry | `terraform-aws-modules/vpc/aws` |
| Git | `git::https://github.com/org/repo.git?ref=v1.2.0` |

### Module facts

- Run `terraform init` again after adding or changing a module source.
- Registry modules download to `.terraform/modules/`.
- State addresses carry a prefix: `module.vpc.aws_vpc.this[0]`.
- Version pinning: `"5.1.0"` exact, `"~> 5.0"` any 5.x, `">= 5.0, < 6.0"` range.
- `terraform init -upgrade` checks for newer allowed versions.

### Five module best practices

1. Pin versions of registry modules.
2. One concern per module.
3. Everything configurable through variables.
4. Always output what callers might need.
5. Add a README with inputs and outputs.

---

## ☸️ 16. EKS Cluster with Modules

**EKS** = Elastic Kubernetes Service, AWS-managed Kubernetes. Two registry modules do almost all the work.

### Project layout

```
terraform-eks/
  providers.tf  vpc.tf  eks.tf  variables.tf  outputs.tf  terraform.tfvars
  k8s/nginx-deployment.yaml
```

### VPC for EKS

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "${var.cluster_name}-vpc"
  cidr = var.vpc_cidr

  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.3.0/24", "10.0.4.0/24"]

  enable_nat_gateway   = true
  single_nat_gateway   = true     # one NAT = cheaper
  enable_dns_hostnames = true

  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}
```

| Idea | Reason |
|------|--------|
| Private subnets | Worker nodes live here, not directly reachable from the internet |
| Public subnets | Hold internet-facing load balancers and the NAT gateway |
| NAT gateway | Lets private nodes reach out (pull images) without being exposed |
| Multiple AZs | Survive a data-centre failure |
| Subnet tags | Tell Kubernetes which subnets to use for public vs internal load balancers |

### EKS cluster

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = var.cluster_name
  cluster_version = var.cluster_version

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = true

  eks_managed_node_groups = {
    terraweek_nodes = {
      ami_type       = "AL2_x86_64"
      instance_types = [var.node_instance_type]
      min_size       = 1
      max_size       = 3
      desired_size   = var.node_desired_count
    }
  }

  tags = { Environment = "dev", ManagedBy = "Terraform" }
}
```

> The AL2 AMI type is being phased out on newer Kubernetes versions; check the module docs and use an AL2023 type if apply complains.

### Connect and use

```bash
terraform init && terraform plan     # 30+ resources
terraform apply                      # 10-15 minutes
aws eks update-kubeconfig --name terraweek-eks --region ap-south-1
kubectl get nodes
kubectl apply -f k8s/nginx-deployment.yaml
kubectl get svc nginx-service -w     # wait for the load balancer address
```

### Destroy safely (order matters)

```bash
kubectl delete -f k8s/nginx-deployment.yaml   # removes the AWS load balancer first
terraform destroy                             # then everything else
```

A leftover load balancer or network interface blocks VPC deletion. Afterwards check: no EKS clusters, no node instances, no NAT gateways, no Elastic IPs. NAT gateways bill hourly, so never leave them running.

---

## 🧪 17. Workspaces and Multi-Environment

A **workspace** is a separate state inside the same configuration folder. Same code, different state, so dev/staging/prod can coexist.

```bash
terraform workspace show            # current (starts as "default")
terraform workspace new dev
terraform workspace list
terraform workspace select dev
terraform workspace delete dev      # must not be the current one
```

| Question | Answer |
|----------|--------|
| What does `terraform.workspace` return? | The current workspace name as a string |
| Where is state stored locally? | `terraform.tfstate.d/<workspace>/terraform.tfstate` |
| Where in S3? | `env:/<workspace>/<key>` |
| Workspaces vs folders per env? | Workspaces share one codebase (less duplication, easier to forget which one you are on). Folders give stronger separation and room for different code per env. |

### Workspace-aware config

```hcl
locals {
  environment = terraform.workspace
  name_prefix = "${var.project_name}-${local.environment}"
  common_tags = {
    Project     = var.project_name
    Environment = local.environment
    ManagedBy   = "Terraform"
  }
}
```

### Per-environment values

```hcl
# dev.tfvars
vpc_cidr      = "10.0.0.0/16"
subnet_cidr   = "10.0.1.0/24"
instance_type = "t2.micro"
ingress_ports = [22, 80]

# prod.tfvars
vpc_cidr      = "10.2.0.0/16"
subnet_cidr   = "10.2.1.0/24"
instance_type = "t3.small"
ingress_ports = [80, 443]      # no SSH in prod
```

### Deploy loop

```bash
terraform workspace select dev
terraform plan  -var-file="dev.tfvars"
terraform apply -var-file="dev.tfvars"
```

Repeat for `staging` and `prod`. Always run `terraform workspace show` before apply.

### Capstone structure

```
terraweek-capstone/
  main.tf  variables.tf  outputs.tf  providers.tf  locals.tf
  dev.tfvars  staging.tfvars  prod.tfvars  .gitignore
  modules/
    vpc/  security-group/  ec2-instance/   (each: main.tf variables.tf outputs.tf)
```

### Clean up (reverse order)

```bash
terraform workspace select prod && terraform destroy -var-file="prod.tfvars"
terraform workspace select staging && terraform destroy -var-file="staging.tfvars"
terraform workspace select dev && terraform destroy -var-file="dev.tfvars"
terraform workspace select default
terraform workspace delete dev staging prod    # delete one at a time if your version requires
```

---

## ✅ 18. Best Practices

| Area | Rule |
|------|------|
| File structure | Split providers, variables, outputs, locals, main |
| State | Remote backend, locking, versioning, encryption |
| Variables | No hardcoding; tfvars per environment; `validation` blocks |
| Modules | One job each; inputs and outputs defined; pin registry versions |
| Workspaces | Use for environment isolation; read `terraform.workspace` |
| Security | Ignore state and secret tfvars in Git; restrict backend access; mark secrets `sensitive` |
| Commands | `fmt` and `validate` before commit; `plan` before every `apply` |
| Tagging | Project, Environment, ManagedBy on everything |
| Naming | `<project>-<environment>-<resource>` |
| Cost | Destroy non-prod when idle |
| Changes | Prefer CI/CD pipelines over laptops for apply |

---

## 🛠️ 19. Common Errors and Fixes

| Error / symptom | Likely cause | Fix |
|-----------------|--------------|-----|
| `No valid credential sources found` | AWS not configured | `aws configure`, check `aws sts get-caller-identity` |
| `BucketAlreadyExists` | S3 names are global | Add something unique to the name |
| `InvalidAMIID.NotFound` | AMI IDs are per region | Use a data source or the AMI for your region |
| `InvalidParameterCombination` / Free Tier error | Instance type not free-tier eligible | Choose an eligible type (e.g. `t3.micro` or `t2.micro` per region) |
| `Error acquiring the state lock` | Another run active or stale lock | Wait, or `terraform force-unlock <ID>` if sure |
| `Backend configuration changed` | Backend block edited | `terraform init -reconfigure` or `-migrate-state` |
| `Module not installed` | New module added | `terraform init` |
| `No value for required variable` | Variable lacks default | Provide via tfvars, `-var` or `TF_VAR_` |
| Plan wants to recreate renamed resource | Name changed in code only | `terraform state mv` or a `moved` block |
| `terraform destroy` hangs on VPC | Leftover load balancer / ENI | Delete those first (for EKS, delete k8s Services) |
| `Unauthorized` from kubectl | Stale kubeconfig | Re-run `aws eks update-kubeconfig` |

---

## 🗓️ 20. Day-by-Day Concept Map

| Day | Topic | Key concepts |
|-----|-------|--------------|
| 61 | Intro | IaC, HCL, init/plan/apply/destroy, state basics |
| 62 | Providers and dependencies | Provider versions, VPC stack, implicit/explicit dependencies, lifecycle |
| 63 | Dynamic configs | Variables, tfvars, outputs, data sources, locals, functions, conditionals |
| 64 | State | S3 backend, locking, import, state mv/rm, drift |
| 65 | Modules | Custom modules, dynamic blocks, registry modules, versioning |
| 66 | EKS | VPC + EKS registry modules, kubectl, safe destroy |
| 67 | Capstone | Workspaces, multi-environment, best practices |

---

*End of cheat sheet. Companion file: `Terraform-Commands-Table.md`.*

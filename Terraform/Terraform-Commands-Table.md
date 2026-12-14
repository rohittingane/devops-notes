# ⚡ Terraform Commands Quick Reference

> Companion to `Terraform-Master-Cheat-Sheet.md`. Format: **Command | What it does | Example**.

---

## 📘 1. Core Workflow

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform -version` | Show installed Terraform version | `terraform -version` |
| `terraform init` | Download providers/modules, configure backend | `terraform init` |
| `terraform init -upgrade` | Re-check and upgrade provider/module versions | `terraform init -upgrade` |
| `terraform init -migrate-state` | Move state to a newly configured backend | `terraform init -migrate-state` |
| `terraform init -reconfigure` | Use new backend settings without migrating | `terraform init -reconfigure` |
| `terraform fmt` | Auto-format `.tf` files | `terraform fmt -recursive` |
| `terraform validate` | Check syntax and consistency (no cloud calls) | `terraform validate` |
| `terraform plan` | Preview changes, change nothing | `terraform plan` |
| `terraform plan -out` | Save a plan to a file | `terraform plan -out=tfplan` |
| `terraform apply` | Create/update resources (asks to confirm) | `terraform apply` |
| `terraform apply <planfile>` | Apply exactly a saved plan | `terraform apply tfplan` |
| `terraform apply -auto-approve` | Apply without the yes prompt (CI use) | `terraform apply -auto-approve` |
| `terraform destroy` | Delete everything this config manages | `terraform destroy` |
| `terraform plan -destroy` | Preview a destroy | `terraform plan -destroy` |
| `terraform get` | Download modules only | `terraform get` |
| `terraform providers` | List providers the config needs | `terraform providers` |
| `terraform graph` | Print dependency graph in DOT format | `terraform graph \| dot -Tpng > graph.png` |
| `terraform console` | Interactive expression playground | `terraform console` then `cidrsubnet("10.0.0.0/16", 8, 1)` |

---

## 🎯 2. Useful Flags

| Flag | What it does | Example |
|------|--------------|---------|
| `-var` | Set one variable | `terraform plan -var="instance_type=t2.nano"` |
| `-var-file` | Load variables from a file | `terraform apply -var-file="prod.tfvars"` |
| `-target` | Limit the action to one resource | `terraform apply -target=aws_instance.main` |
| `-replace` | Force a resource to be recreated | `terraform apply -replace=aws_instance.main` |
| `-refresh-only` | Update state from reality, change nothing | `terraform apply -refresh-only` |
| `-lock=false` | Skip state locking (risky) | `terraform plan -lock=false` |
| `-input=false` | Never prompt (automation) | `terraform plan -input=false` |
| `-no-color` | Plain output for logs | `terraform plan -no-color` |
| `-parallelism=N` | Limit concurrent operations | `terraform apply -parallelism=5` |
| `-backend-config` | Supply backend values at init | `terraform init -backend-config="key=dev/tf.tfstate"` |

---

## 🗂️ 3. State Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform show` | Human-readable view of state (or a plan file) | `terraform show` |
| `terraform state list` | List all tracked resource addresses | `terraform state list` |
| `terraform state show` | All attributes of one resource | `terraform state show aws_instance.main` |
| `terraform state mv` | Rename/move a resource in state | `terraform state mv aws_s3_bucket.old aws_s3_bucket.new` |
| `terraform state rm` | Stop tracking a resource (cloud copy stays) | `terraform state rm aws_s3_bucket.logs` |
| `terraform state pull` | Print raw remote state JSON | `terraform state pull > backup.json` |
| `terraform state push` | Upload a state file (dangerous) | `terraform state push backup.json` |
| `terraform import` | Bring an existing resource under management | `terraform import aws_s3_bucket.imported my-bucket-name` |
| `terraform force-unlock` | Remove a stuck state lock | `terraform force-unlock 1a2b3c4d-...` |
| `terraform refresh` | Older command to sync state with reality | `terraform refresh` |
| `terraform taint` / `untaint` | Older way to mark for recreation (prefer `-replace`) | `terraform taint aws_instance.main` |

---

## 📤 4. Output Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform output` | Show all outputs | `terraform output` |
| `terraform output <name>` | Show one output | `terraform output instance_public_ip` |
| `terraform output -raw` | Plain value, no quotes (scripts) | `ssh ec2-user@$(terraform output -raw instance_public_ip)` |
| `terraform output -json` | Outputs as JSON | `terraform output -json \| jq` |

---

## 🧪 5. Workspace Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform workspace show` | Print current workspace | `terraform workspace show` |
| `terraform workspace list` | List all workspaces (current has `*`) | `terraform workspace list` |
| `terraform workspace new` | Create and switch to a workspace | `terraform workspace new dev` |
| `terraform workspace select` | Switch workspace | `terraform workspace select prod` |
| `terraform workspace delete` | Delete an empty, non-current workspace | `terraform workspace delete dev` |

---

## 🔧 6. Environment Variables

| Variable | What it does | Example |
|----------|--------------|---------|
| `TF_VAR_<name>` | Set an input variable | `export TF_VAR_environment="staging"` |
| `TF_LOG` | Turn on debug logging (`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`) | `export TF_LOG=DEBUG` |
| `TF_LOG_PATH` | Write logs to a file | `export TF_LOG_PATH=tf.log` |
| `TF_WORKSPACE` | Select workspace without a command | `export TF_WORKSPACE=dev` |
| `TF_INPUT` | `0` disables prompts | `export TF_INPUT=0` |
| `AWS_PROFILE` | Pick an AWS CLI profile | `export AWS_PROFILE=dev` |
| `AWS_REGION` | Set region for the AWS provider | `export AWS_REGION=ap-south-1` |

---

## ☁️ 7. Companion AWS and kubectl Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `aws configure` | Save credentials locally | `aws configure` |
| `aws sts get-caller-identity` | Confirm who you are logged in as | `aws sts get-caller-identity` |
| `aws s3api create-bucket` | Create the state bucket | `aws s3api create-bucket --bucket my-state --region ap-south-1 --create-bucket-configuration LocationConstraint=ap-south-1` |
| `aws s3api put-bucket-versioning` | Turn on versioning for state history | `aws s3api put-bucket-versioning --bucket my-state --versioning-configuration Status=Enabled` |
| `aws dynamodb create-table` | Create the lock table (key `LockID`) | `aws dynamodb create-table --table-name tf-lock --attribute-definitions AttributeName=LockID,AttributeType=S --key-schema AttributeName=LockID,KeyType=HASH --billing-mode PAY_PER_REQUEST` |
| `aws eks update-kubeconfig` | Point kubectl at your EKS cluster | `aws eks update-kubeconfig --name terraweek-eks --region ap-south-1` |
| `kubectl get nodes` | Check cluster nodes are Ready | `kubectl get nodes` |
| `kubectl apply -f` | Deploy manifests | `kubectl apply -f k8s/nginx-deployment.yaml` |
| `kubectl delete -f` | Remove them (do before `terraform destroy`) | `kubectl delete -f k8s/nginx-deployment.yaml` |

---

## 🧩 8. Block Syntax Table

| Block | Syntax | Purpose | Example |
|-------|--------|---------|---------|
| `terraform` | `terraform { ... }` | Version rules, providers, backend | `terraform { required_version = ">= 1.5" }` |
| `required_providers` | inside `terraform` | Declare provider source and version | `aws = { source = "hashicorp/aws", version = "~> 5.0" }` |
| `backend` | `backend "<type>" { ... }` | Where state is stored | `backend "s3" { bucket = "my-state" key = "dev/tf.tfstate" region = "ap-south-1" }` |
| `provider` | `provider "<name>" { ... }` | Configure a provider | `provider "aws" { region = var.region }` |
| `resource` | `resource "<type>" "<name>" { ... }` | Create and manage a thing | `resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16" }` |
| `data` | `data "<type>" "<name>" { ... }` | Read existing info | `data "aws_availability_zones" "available" {}` |
| `variable` | `variable "<name>" { ... }` | Input value | `variable "region" { type = string default = "ap-south-1" }` |
| `output` | `output "<name>" { value = ... }` | Export a value | `output "vpc_id" { value = aws_vpc.main.id }` |
| `locals` | `locals { name = value }` | Internal named values | `locals { prefix = "${var.project}-${var.env}" }` |
| `module` | `module "<name>" { source = "..." }` | Call reusable code | `module "web" { source = "./modules/ec2-instance" }` |
| `lifecycle` | inside a resource | Control create/destroy behaviour | `lifecycle { prevent_destroy = true }` |
| `depends_on` | argument in a resource/module | Force explicit ordering | `depends_on = [aws_instance.main]` |
| `count` | argument | N copies of a resource | `count = 3` then `count.index` |
| `for_each` | argument | One copy per item | `for_each = toset(["a","b"])` then `each.key` |
| `dynamic` | `dynamic "<block>" { for_each content {} }` | Generate repeated nested blocks | `dynamic "ingress" { for_each = var.ports content { from_port = ingress.value } }` |
| `provisioner` | inside a resource | Run a script on create (last resort) | `provisioner "local-exec" { command = "echo done" }` |
| `moved` | `moved { from = ... to = ... }` | Rename without recreating | `moved { from = aws_s3_bucket.a to = aws_s3_bucket.b }` |
| `import` | `import { to = ... id = ... }` | Declarative import | `import { to = aws_s3_bucket.x id = "my-bucket" }` |
| `validation` | inside `variable` | Custom input rule | `validation { condition = length(var.x) > 3 error_message = "Too short" }` |

---

## 🔗 9. Reference Syntax

| What you reference | Syntax | Example |
|--------------------|--------|---------|
| Resource attribute | `<type>.<name>.<attr>` | `aws_vpc.main.id` |
| Counted resource | `<type>.<name>[i].<attr>` | `aws_instance.web[0].id` |
| for_each resource | `<type>.<name>["key"].<attr>` | `aws_s3_bucket.b["logs"].arn` |
| Variable | `var.<name>` | `var.region` |
| Local | `local.<name>` | `local.name_prefix` |
| Data source | `data.<type>.<name>.<attr>` | `data.aws_ami.amazon_linux.id` |
| Module output | `module.<name>.<output>` | `module.vpc.vpc_id` |
| Current workspace | `terraform.workspace` | `"${var.project}-${terraform.workspace}"` |
| Count index | `count.index` | `"web-${count.index}"` |
| for_each item | `each.key` / `each.value` | `each.value.cidr` |
| String template | `"${...}"` | `"${var.project}-vpc"` |
| Conditional | `cond ? a : b` | `var.env == "prod" ? "t3.small" : "t2.micro"` |
| Splat | `<list>[*].attr` | `aws_instance.web[*].id` |

---

## 🧮 10. Handy Functions

| Function | What it does | Example |
|----------|--------------|---------|
| `upper(s)` / `lower(s)` | Change case | `upper("terraweek")` gives `"TERRAWEEK"` |
| `join(sep, list)` | List to string | `join("-", ["a","b"])` gives `"a-b"` |
| `split(sep, s)` | String to list | `split(",", "a,b")` |
| `format(fmt, ...)` | Printf-style string | `format("arn:aws:s3:::%s", "bucket")` |
| `length(x)` | Count items or characters | `length(["a","b","c"])` gives `3` |
| `lookup(map, key, default)` | Get map value | `lookup({dev="t2.micro"}, "dev")` |
| `merge(m1, m2)` | Combine maps | `merge(local.common_tags, {Name="x"})` |
| `toset(list)` | Remove duplicates | `toset(["a","b","a"])` |
| `element(list, i)` | Pick by index (wraps around) | `element(["a","b"], 1)` |
| `contains(list, v)` | Membership check | `contains(["dev","prod"], var.env)` |
| `cidrsubnet(cidr, bits, n)` | Carve a subnet | `cidrsubnet("10.0.0.0/16", 8, 1)` gives `"10.0.1.0/24"` |
| `file(path)` | Read file text | `file("user_data.sh")` |
| `coalesce(a, b)` | First non-empty value | `coalesce(var.name, "default")` |
| `tostring` / `tonumber` | Convert types | `tonumber("5")` |

---

## 🔼 11. Variable Precedence (low to high)

| Order | Source | Example |
|-------|--------|---------|
| 1 | `default` in `variable` block | `default = "dev"` |
| 2 | `TF_VAR_*` environment variable | `export TF_VAR_environment=staging` |
| 3 | `terraform.tfvars` | `environment = "dev"` |
| 4 | `terraform.tfvars.json` | `{"environment":"dev"}` |
| 5 | `*.auto.tfvars` | `prod.auto.tfvars` |
| 6 | `-var-file` / `-var` (CLI, later wins) | `-var="environment=prod"` |

---

## 🔍 12. Plan Symbols

| Symbol | Meaning |
|--------|---------|
| `+` | Create |
| `-` | Destroy |
| `~` | Update in place |
| `-/+` | Destroy and recreate |
| `<=` | Read (data source) |

---

## 🚑 13. Troubleshooting Commands

| Situation | Command | Example |
|-----------|---------|---------|
| Lock stuck | `terraform force-unlock` | `terraform force-unlock <LOCK_ID>` |
| Need debug detail | `TF_LOG` | `TF_LOG=DEBUG terraform plan` |
| State out of sync | `apply -refresh-only` | `terraform apply -refresh-only` |
| Rename without recreate | `state mv` | `terraform state mv a.b a.c` |
| Existing resource not in state | `import` | `terraform import aws_s3_bucket.x name` |
| Force one resource rebuild | `-replace` | `terraform apply -replace=aws_instance.main` |
| Checksum / provider mismatch | re-init | `terraform init -upgrade` |
| Which workspace am I in? | `workspace show` | `terraform workspace show` |

---

*Companion file: `Terraform-Master-Cheat-Sheet.md`.*

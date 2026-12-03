# AWS Three-Tier Architecture — Terraform Practical (Complete Step-by-Step)

> **Important:** Is version mein VPC/Subnet ke baad koi shortcut nahi hai. Har module ke liye full file contents, root connection, actual values, commands aur verification isi step mein diye gaye hain. Original ZIP ke module code ko base banaya gaya hai. Root module calls original source ke dependency flow ke mutabik hain.

## Practical rule

Har step ko complete karne ke baad hi next step par jao. `resources` ek hi Terraform root working directory rahega aur usi ka state use hoga. Har module ke `variables.tf` mein module inputs hote hain; root `resources/variables.tf` mein sirf user-configurable values; root `terraform.tfvars` mein unki actual values. VPC/Subnet/SG jaise IDs ko manually copy nahi karna — previous module ke outputs se connect karna hai.

## Architecture build order

1. Root setup + Provider
2. VPC
3. Six Subnets
4. Internet Gateway
5. NAT Gateway
6. Route Tables
7. Security Groups
8. RDS
9. EC2 (Jump + 2 App servers)
10. ALB

## Step 0 — Root project setup

Project root mein ye structure banao:

```text
TerraformProject/
├── modules/
└── resources/
    ├── main.tf
    ├── variables.tf
    ├── terraform.tfvars
    ├── outputs.tf
    └── providers.tf
```

**Code explanation — Step 0 — Root project setup**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `TerraformProject/` | Project ka folder/file location dikhata hai; ye Terraform command ya resource nahi hai. |
| `├── modules/` | Project ka folder/file location dikhata hai; ye Terraform command ya resource nahi hai. |
| `└── resources/` | Project ka folder/file location dikhata hai; ye Terraform command ya resource nahi hai. |
| `├── main.tf` | Is location par project ki related Terraform file rakhi jayegi. |
| `├── variables.tf` | Is location par project ki related Terraform file rakhi jayegi. |
| `├── terraform.tfvars` | Is location par project ki related Terraform file rakhi jayegi. |
| `├── outputs.tf` | Is location par project ki related Terraform file rakhi jayegi. |
| `└── providers.tf` | Is location par project ki related Terraform file rakhi jayegi. |


`resources/providers.tf`:

### `resources/providers.tf`

```hcl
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

**Code explanation — resources/providers.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform {` | Terraform CLI configuration block; yahan Terraform aur provider ki requirements define hoti hain. |
| `required_providers {` | Batata hai ki configuration ko kaunse providers chahiye. |
| `aws = {` | AWS provider ki source aur version requirements ko ek entry mein group karta hai. |
| `source  = "hashicorp/aws"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `version = "~> 6.0"` | Provider ka compatible version range set karta hai. |
| `provider "aws" {` | AWS provider configuration block; Terraform AWS API ko kis configuration se call karega, ye set karta hai. |
| `region = "ap-south-1"` | AWS resources kis region mein create honge, ye select karta hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/main.tf`, `variables.tf`, `terraform.tfvars`, `outputs.tf` abhi empty rakho. Provider file ka kaam AWS provider aur region configure karna hai. ZIP ke purane `terraform.tfstate`, `terraform.tfstate.backup` aur `.terraform` ko fresh practice mein copy mat karna.

Root `.gitignore` mein ye add karo:


### `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
crash.*.log
*.tfvars
!example.tfvars
.terraformrc
terraform.rc
```

**Code explanation — .gitignore**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `.terraform/` | Downloaded providers aur local Terraform working files ko Git commit se exclude karta hai. |
| `*.tfstate` | Terraform state aur state backups ko Git mein commit hone se rokta hai; state mein sensitive values ho sakti hain. |
| `*.tfstate.*` | Terraform state aur state backups ko Git mein commit hone se rokta hai; state mein sensitive values ho sakti hain. |
| `*.tfplan` | Saved plan files ko repository se exclude karta hai. |
| `crash.log` | Terraform crash log files ko Git se exclude karta hai. |
| `crash.*.log` | Terraform crash log files ko Git se exclude karta hai. |
| `*.tfvars` | Actual input values wali tfvars files ko Git se exclude karta hai, kyunki unmein secrets ho sakte hain. |
| `!example.tfvars` | Pichhle rule ka exception: safe sample tfvars file ko Git mein allow karta hai. |
| `.terraformrc` | Machine-specific Terraform CLI configuration ko Git se exclude karta hai. |
| `terraform.rc` | Machine-specific Terraform CLI configuration ko Git se exclude karta hai. |



AWS credentials configure hone ke baad `resources` folder mein:

```powershell
terraform init
terraform validate
```

**Command explanation — terraform init / validate**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform init` | Required providers aur modules download karke Terraform working directory initialize karta hai. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |

Abhi koi AWS resource create nahi hoga.


## Step 1 — VPC module

**Is step ka purpose:** VPC is the isolated network boundary; all subnets and network resources will be created inside this VPC.


### A. Module folder aur files banao


### `modules/vpc/main.tf`

```hcl
resource "aws_vpc" "project_vpc" {
  cidr_block = var.vpc_cidr

  tags = {
    name = var.vpc_name
  }
}
```

**Code explanation — modules/vpc/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_vpc" "project_vpc" {` | `aws_vpc` resource declaration: AWS mein VPC network create karta hai. `project_vpc` is module ke andar iska Terraform local reference name hai. |
| `cidr_block = var.vpc_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.vpc_cidr` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `name = var.vpc_name` | AWS resource ka name set karta hai. Iski actual value module ke input `var.vpc_name` se read hoti hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/vpc/variables.tf`

```hcl
variable "vpc_name" {
  description = "Name of the VPC"
  type = string
}

variable "vpc_cidr" {
  description = "CIDR block of the VPC"
  type = string  
}
```

**Code explanation — modules/vpc/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_name" {` | `vpc_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "vpc_cidr" {` | `vpc_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR block of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/vpc/outputs.tf`

```hcl
output "vpc_id" {
  description = "Id of the VPC"
  value = aws_vpc.project_vpc.id
}
```

**Code explanation — modules/vpc/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "vpc_id" {` | `vpc_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_vpc.project_vpc.id` | Output mein `aws_vpc.project_vpc.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "vpc_name" {
  description = "Name of the project VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block of the project VPC"
  type        = string
}
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_name" {` | `vpc_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the project VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "vpc_cidr" {` | `vpc_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR block of the project VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "vpc" {
  source   = "../modules/vpc"
  vpc_name = var.vpc_name
  vpc_cidr = var.vpc_cidr
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "vpc" {` | Child module `vpc` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source   = "../modules/vpc"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `vpc_name = var.vpc_name` | `var.vpc_name` se is module ka input variable read karke `vpc_name` setting mein pass karta hai. |
| `vpc_cidr = var.vpc_cidr` | `var.vpc_cidr` se is module ka input variable read karke `vpc_cidr` setting mein pass karta hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
vpc_name = "awsProject-vpc"
vpc_cidr = "20.0.0.0/20"
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `vpc_name = "awsProject-vpc"` | `vpc_name` setting ki value `"awsProject-vpc"` set karta hai; ye resource/module ki required configuration hai. |
| `vpc_cidr = "20.0.0.0/20"` | `vpc_cidr` setting ki value `"20.0.0.0/20"` set karta hai; ye resource/module ki required configuration hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "vpc_id" {
  description = "ID of the project VPC"
  value       = module.vpc.vpc_id
}
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "vpc_id" {` | `vpc_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the project VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = module.vpc.vpc_id` | Output block mein resource/module ki kaunsi exact property return karni hai, ye select karta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



VPC stage ke baad AWS Console → VPC → Your VPCs mein `awsProject-vpc` aur CIDR `20.0.0.0/20` verify karo. `terraform output vpc_id` se ID dekho. Is ID ko manually next step mein paste nahi karna.


## Step 2 — Subnet module — 6 subnets

**Is step ka purpose:** Create two public web subnets, two private application subnets and two private database subnets across two Availability Zones.


### A. Module folder aur files banao


### `modules/subnet/variables.tf`

```hcl
variable "vpc_id" {
    description = "Id of the VPC"
    type = string  
}

variable "web_pub_sub1_name" {
    description = "Name of public subnet 1"
    type = string  
}

variable "web_pub_sub1_cidr" {
    description = "CIDR of public subnet 1"
    type = string  
}

variable "web_pub_sub1_az" {
    description = "Name of public subnet 1"
    type = string  
}

variable "web_pub_sub2_name" {
    description = "Name of public subnet 1"
    type = string  
}

variable "web_pub_sub2_cidr" {
    description = "Name of public subnet 1"
    type = string  
}

variable "web_pub_sub2_az" {
    description = "Name of public subnet 1"
    type = string  
}

variable "app_pvt_sub1_name" {
    description = "Name of public subnet 1"
    type = string  
}
variable "app_pvt_sub1_cidr" {
    description = "Name of public subnet 1"
    type = string  
}
variable "app_pvt_sub1_az" {
    description = "Name of public subnet 1"
    type = string  
}
variable "app_pvt_sub2_name" {
    description = "Name of public subnet 1"
    type = string  
}
variable "app_pvt_sub2_cidr" {
    description = "Name of public subnet 1"
    type = string  
}
variable "app_pvt_sub2_az" {
    description = "Name of public subnet 1"
    type = string  
}

variable "db_pvt_sub1_name" {
    description = "Name of public subnet 1"
    type = string  
}
variable "db_pvt_sub1_cidr" {
    description = "Name of public subnet 1"
    type = string  
}
variable "db_pvt_sub1_az" {
    description = "Name of public subnet 1"
    type = string  
}
variable "db_pvt_sub2_name" {
    description = "Name of public subnet 1"
    type = string  
}
variable "db_pvt_sub2_cidr" {
    description = "Name of public subnet 1"
    type = string  
}
variable "db_pvt_sub2_az" {
    description = "Name of public subnet 1"
    type = string  
}
```

**Code explanation — modules/subnet/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Id of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub1_name" {` | `web_pub_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub1_cidr" {` | `web_pub_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub1_az" {` | `web_pub_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_name" {` | `web_pub_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_cidr" {` | `web_pub_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_az" {` | `web_pub_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_name" {` | `app_pvt_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_cidr" {` | `app_pvt_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_az" {` | `app_pvt_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_name" {` | `app_pvt_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_cidr" {` | `app_pvt_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_az" {` | `app_pvt_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_name" {` | `db_pvt_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_cidr" {` | `db_pvt_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_az" {` | `db_pvt_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_name" {` | `db_pvt_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_cidr" {` | `db_pvt_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_az" {` | `db_pvt_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/subnet/main.tf`

```hcl
resource "aws_subnet" "web_pub_sub1" {
    vpc_id = var.vpc_id
    cidr_block = var.web_pub_sub1_cidr
    availability_zone = var.web_pub_sub1_az

    tags = {
        Name = var.web_pub_sub1_name
    }
}

resource "aws_subnet" "web_pub_sub2" {
    vpc_id = var.vpc_id
    cidr_block = var.web_pub_sub2_cidr
    availability_zone = var.web_pub_sub2_az

    tags = {
        Name = var.web_pub_sub2_name
    }
}

resource "aws_subnet" "app_pvt_sub1" {
    vpc_id = var.vpc_id
    cidr_block = var.app_pvt_sub1_cidr
    availability_zone = var.app_pvt_sub1_az

    tags = {
        Name = var.app_pvt_sub1_name
    }
}

resource "aws_subnet" "app_pvt_sub2" {
    vpc_id = var.vpc_id
    cidr_block = var.app_pvt_sub2_cidr
    availability_zone = var.app_pvt_sub2_az

    tags = {
        Name = var.app_pvt_sub2_name
    }
}

resource "aws_subnet" "db_pvt_sub1" {
    vpc_id = var.vpc_id
    cidr_block = var.db_pvt_sub1_cidr
    availability_zone = var.db_pvt_sub1_az

    tags = {
        Name = var.db_pvt_sub1_name
    }
}

resource "aws_subnet" "db_pvt_sub2" {
    vpc_id = var.vpc_id
    cidr_block = var.db_pvt_sub2_cidr
    availability_zone = var.db_pvt_sub2_az

    tags = {
        Name = var.db_pvt_sub2_name
    }
}
```

**Code explanation — modules/subnet/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_subnet" "web_pub_sub1" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `web_pub_sub1` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.web_pub_sub1_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.web_pub_sub1_cidr` se read hoti hai. |
| `availability_zone = var.web_pub_sub1_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.web_pub_sub1_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.web_pub_sub1_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.web_pub_sub1_name` se read hoti hai. |
| `resource "aws_subnet" "web_pub_sub2" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `web_pub_sub2` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.web_pub_sub2_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.web_pub_sub2_cidr` se read hoti hai. |
| `availability_zone = var.web_pub_sub2_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.web_pub_sub2_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.web_pub_sub2_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.web_pub_sub2_name` se read hoti hai. |
| `resource "aws_subnet" "app_pvt_sub1" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `app_pvt_sub1` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.app_pvt_sub1_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.app_pvt_sub1_cidr` se read hoti hai. |
| `availability_zone = var.app_pvt_sub1_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.app_pvt_sub1_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.app_pvt_sub1_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.app_pvt_sub1_name` se read hoti hai. |
| `resource "aws_subnet" "app_pvt_sub2" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `app_pvt_sub2` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.app_pvt_sub2_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.app_pvt_sub2_cidr` se read hoti hai. |
| `availability_zone = var.app_pvt_sub2_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.app_pvt_sub2_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.app_pvt_sub2_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.app_pvt_sub2_name` se read hoti hai. |
| `resource "aws_subnet" "db_pvt_sub1" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `db_pvt_sub1` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.db_pvt_sub1_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.db_pvt_sub1_cidr` se read hoti hai. |
| `availability_zone = var.db_pvt_sub1_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.db_pvt_sub1_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.db_pvt_sub1_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.db_pvt_sub1_name` se read hoti hai. |
| `resource "aws_subnet" "db_pvt_sub2" {` | `aws_subnet` resource declaration: VPC ke andar subnet create karta hai. `db_pvt_sub2` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `cidr_block = var.db_pvt_sub2_cidr` | VPC/subnet ka IP address range define karta hai. Iski actual value module ke input `var.db_pvt_sub2_cidr` se read hoti hai. |
| `availability_zone = var.db_pvt_sub2_az` | Subnet ko kis Availability Zone mein place karna hai, ye choose karta hai. Iski actual value module ke input `var.db_pvt_sub2_az` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.db_pvt_sub2_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.db_pvt_sub2_name` se read hoti hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/subnet/outputs.tf`

```hcl
output "web_pub_sub1_id" {
    description = "Id of public subnet 1"
    value = aws_subnet.web_pub_sub1.id
}

output "web_pub_sub2_id" {
    description = "Id of public subnet 2"
    value = aws_subnet.web_pub_sub2.id
}

output "app_pvt_sub1_id" {
  description = "Id of app private subnet 1"
  value = aws_subnet.app_pvt_sub1.id
}

output "app_pvt_sub2_id" {
  description = "Id of app private subnet 2"
  value = aws_subnet.app_pvt_sub2.id
}

output "db_pvt_sub1_id" {
    description = "Id of db private subnet 1"
    value = aws_subnet.db_pvt_sub1.id
}

output "db_pvt_sub2_id" {
    description = "Id of db private subnet 2"
    value = aws_subnet.db_pvt_sub2.id
}
```

**Code explanation — modules/subnet/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "web_pub_sub1_id" {` | `web_pub_sub1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.web_pub_sub1.id` | Output mein `aws_subnet.web_pub_sub1.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "web_pub_sub2_id" {` | `web_pub_sub2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.web_pub_sub2.id` | Output mein `aws_subnet.web_pub_sub2.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_pvt_sub1_id" {` | `app_pvt_sub1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of app private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.app_pvt_sub1.id` | Output mein `aws_subnet.app_pvt_sub1.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_pvt_sub2_id" {` | `app_pvt_sub2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of app private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.app_pvt_sub2.id` | Output mein `aws_subnet.app_pvt_sub2.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_pvt_sub1_id" {` | `db_pvt_sub1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of db private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.db_pvt_sub1.id` | Output mein `aws_subnet.db_pvt_sub1.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_pvt_sub2_id" {` | `db_pvt_sub2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of db private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_subnet.db_pvt_sub2.id` | Output mein `aws_subnet.db_pvt_sub2.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "web_pub_sub1_name" {
  description = "Name of public subnet 1"
  type        = string
}

variable "web_pub_sub1_cidr" {
  description = "CIDR of public subnet 1"
  type        = string
}

variable "web_pub_sub1_az" {
  description = "Availability Zone of public subnet 1"
  type        = string
}

variable "web_pub_sub2_name" {
  description = "Name of public subnet 2"
  type        = string
}

variable "web_pub_sub2_cidr" {
  description = "CIDR of public subnet 2"
  type        = string
}

variable "web_pub_sub2_az" {
  description = "Availability Zone of public subnet 2"
  type        = string
}

variable "app_pvt_sub1_name" {
  description = "Name of app private subnet 1"
  type        = string
}

variable "app_pvt_sub1_cidr" {
  description = "CIDR of app private subnet 1"
  type        = string
}

variable "app_pvt_sub1_az" {
  description = "Availability Zone of app private subnet 1"
  type        = string
}

variable "app_pvt_sub2_name" {
  description = "Name of app private subnet 2"
  type        = string
}

variable "app_pvt_sub2_cidr" {
  description = "CIDR of app private subnet 2"
  type        = string
}

variable "app_pvt_sub2_az" {
  description = "Availability Zone of app private subnet 2"
  type        = string
}

variable "db_pvt_sub1_name" {
  description = "Name of DB private subnet 1"
  type        = string
}

variable "db_pvt_sub1_cidr" {
  description = "CIDR of DB private subnet 1"
  type        = string
}

variable "db_pvt_sub1_az" {
  description = "Availability Zone of DB private subnet 1"
  type        = string
}

variable "db_pvt_sub2_name" {
  description = "Name of DB private subnet 2"
  type        = string
}

variable "db_pvt_sub2_cidr" {
  description = "CIDR of DB private subnet 2"
  type        = string
}

variable "db_pvt_sub2_az" {
  description = "Availability Zone of DB private subnet 2"
  type        = string
}
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "web_pub_sub1_name" {` | `web_pub_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub1_cidr" {` | `web_pub_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub1_az" {` | `web_pub_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_name" {` | `web_pub_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_cidr" {` | `web_pub_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_pub_sub2_az" {` | `web_pub_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_name" {` | `app_pvt_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of app private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_cidr" {` | `app_pvt_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of app private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub1_az" {` | `app_pvt_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of app private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_name" {` | `app_pvt_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of app private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_cidr" {` | `app_pvt_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of app private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_pvt_sub2_az" {` | `app_pvt_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of app private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_name" {` | `db_pvt_sub1_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of DB private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_cidr" {` | `db_pvt_sub1_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of DB private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub1_az" {` | `db_pvt_sub1_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of DB private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_name" {` | `db_pvt_sub2_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of DB private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_cidr" {` | `db_pvt_sub2_cidr` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "CIDR of DB private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_pvt_sub2_az" {` | `db_pvt_sub2_az` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Availability Zone of DB private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "subnet" {
  source = "../modules/subnet"
  vpc_id = module.vpc.vpc_id

  web_pub_sub1_name = var.web_pub_sub1_name
  web_pub_sub1_cidr = var.web_pub_sub1_cidr
  web_pub_sub1_az   = var.web_pub_sub1_az
  web_pub_sub2_name = var.web_pub_sub2_name
  web_pub_sub2_cidr = var.web_pub_sub2_cidr
  web_pub_sub2_az   = var.web_pub_sub2_az

  app_pvt_sub1_name = var.app_pvt_sub1_name
  app_pvt_sub1_cidr = var.app_pvt_sub1_cidr
  app_pvt_sub1_az   = var.app_pvt_sub1_az
  app_pvt_sub2_name = var.app_pvt_sub2_name
  app_pvt_sub2_cidr = var.app_pvt_sub2_cidr
  app_pvt_sub2_az   = var.app_pvt_sub2_az

  db_pvt_sub1_name = var.db_pvt_sub1_name
  db_pvt_sub1_cidr = var.db_pvt_sub1_cidr
  db_pvt_sub1_az   = var.db_pvt_sub1_az
  db_pvt_sub2_name = var.db_pvt_sub2_name
  db_pvt_sub2_cidr = var.db_pvt_sub2_cidr
  db_pvt_sub2_az   = var.db_pvt_sub2_az
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "subnet" {` | Child module `subnet` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/subnet"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `vpc_id = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| `web_pub_sub1_name = var.web_pub_sub1_name` | `var.web_pub_sub1_name` se is module ka input variable read karke `web_pub_sub1_name` setting mein pass karta hai. |
| `web_pub_sub1_cidr = var.web_pub_sub1_cidr` | `var.web_pub_sub1_cidr` se is module ka input variable read karke `web_pub_sub1_cidr` setting mein pass karta hai. |
| `web_pub_sub1_az   = var.web_pub_sub1_az` | `var.web_pub_sub1_az` se is module ka input variable read karke `web_pub_sub1_az` setting mein pass karta hai. |
| `web_pub_sub2_name = var.web_pub_sub2_name` | `var.web_pub_sub2_name` se is module ka input variable read karke `web_pub_sub2_name` setting mein pass karta hai. |
| `web_pub_sub2_cidr = var.web_pub_sub2_cidr` | `var.web_pub_sub2_cidr` se is module ka input variable read karke `web_pub_sub2_cidr` setting mein pass karta hai. |
| `web_pub_sub2_az   = var.web_pub_sub2_az` | `var.web_pub_sub2_az` se is module ka input variable read karke `web_pub_sub2_az` setting mein pass karta hai. |
| `app_pvt_sub1_name = var.app_pvt_sub1_name` | `var.app_pvt_sub1_name` se is module ka input variable read karke `app_pvt_sub1_name` setting mein pass karta hai. |
| `app_pvt_sub1_cidr = var.app_pvt_sub1_cidr` | `var.app_pvt_sub1_cidr` se is module ka input variable read karke `app_pvt_sub1_cidr` setting mein pass karta hai. |
| `app_pvt_sub1_az   = var.app_pvt_sub1_az` | `var.app_pvt_sub1_az` se is module ka input variable read karke `app_pvt_sub1_az` setting mein pass karta hai. |
| `app_pvt_sub2_name = var.app_pvt_sub2_name` | `var.app_pvt_sub2_name` se is module ka input variable read karke `app_pvt_sub2_name` setting mein pass karta hai. |
| `app_pvt_sub2_cidr = var.app_pvt_sub2_cidr` | `var.app_pvt_sub2_cidr` se is module ka input variable read karke `app_pvt_sub2_cidr` setting mein pass karta hai. |
| `app_pvt_sub2_az   = var.app_pvt_sub2_az` | `var.app_pvt_sub2_az` se is module ka input variable read karke `app_pvt_sub2_az` setting mein pass karta hai. |
| `db_pvt_sub1_name = var.db_pvt_sub1_name` | `var.db_pvt_sub1_name` se is module ka input variable read karke `db_pvt_sub1_name` setting mein pass karta hai. |
| `db_pvt_sub1_cidr = var.db_pvt_sub1_cidr` | `var.db_pvt_sub1_cidr` se is module ka input variable read karke `db_pvt_sub1_cidr` setting mein pass karta hai. |
| `db_pvt_sub1_az   = var.db_pvt_sub1_az` | `var.db_pvt_sub1_az` se is module ka input variable read karke `db_pvt_sub1_az` setting mein pass karta hai. |
| `db_pvt_sub2_name = var.db_pvt_sub2_name` | `var.db_pvt_sub2_name` se is module ka input variable read karke `db_pvt_sub2_name` setting mein pass karta hai. |
| `db_pvt_sub2_cidr = var.db_pvt_sub2_cidr` | `var.db_pvt_sub2_cidr` se is module ka input variable read karke `db_pvt_sub2_cidr` setting mein pass karta hai. |
| `db_pvt_sub2_az   = var.db_pvt_sub2_az` | `var.db_pvt_sub2_az` se is module ka input variable read karke `db_pvt_sub2_az` setting mein pass karta hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
web_pub_sub1_name = "web-pub-sub1"
web_pub_sub1_cidr = "20.0.1.0/24"
web_pub_sub1_az = "ap-south-1a"
web_pub_sub2_name = "web-pub-sub2"
web_pub_sub2_cidr = "20.0.2.0/24"
web_pub_sub2_az = "ap-south-1b"
app_pvt_sub1_name = "app-pvt-sub1"
app_pvt_sub1_cidr = "20.0.3.0/24"
app_pvt_sub1_az = "ap-south-1a"
app_pvt_sub2_name = "app-pvt-sub2"
app_pvt_sub2_cidr = "20.0.4.0/24"
app_pvt_sub2_az = "ap-south-1b"
db_pvt_sub1_name = "db-pvt-sub1"
db_pvt_sub1_cidr = "20.0.5.0/24"
db_pvt_sub1_az = "ap-south-1a"
db_pvt_sub2_name = "db-pvt-sub2"
db_pvt_sub2_cidr = "20.0.6.0/24"
db_pvt_sub2_az = "ap-south-1b"
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `web_pub_sub1_name = "web-pub-sub1"` | `web_pub_sub1_name` setting ki value `"web-pub-sub1"` set karta hai; ye resource/module ki required configuration hai. |
| `web_pub_sub1_cidr = "20.0.1.0/24"` | `web_pub_sub1_cidr` setting ki value `"20.0.1.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `web_pub_sub1_az = "ap-south-1a"` | `web_pub_sub1_az` setting ki value `"ap-south-1a"` set karta hai; ye resource/module ki required configuration hai. |
| `web_pub_sub2_name = "web-pub-sub2"` | `web_pub_sub2_name` setting ki value `"web-pub-sub2"` set karta hai; ye resource/module ki required configuration hai. |
| `web_pub_sub2_cidr = "20.0.2.0/24"` | `web_pub_sub2_cidr` setting ki value `"20.0.2.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `web_pub_sub2_az = "ap-south-1b"` | `web_pub_sub2_az` setting ki value `"ap-south-1b"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub1_name = "app-pvt-sub1"` | `app_pvt_sub1_name` setting ki value `"app-pvt-sub1"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub1_cidr = "20.0.3.0/24"` | `app_pvt_sub1_cidr` setting ki value `"20.0.3.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub1_az = "ap-south-1a"` | `app_pvt_sub1_az` setting ki value `"ap-south-1a"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub2_name = "app-pvt-sub2"` | `app_pvt_sub2_name` setting ki value `"app-pvt-sub2"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub2_cidr = "20.0.4.0/24"` | `app_pvt_sub2_cidr` setting ki value `"20.0.4.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `app_pvt_sub2_az = "ap-south-1b"` | `app_pvt_sub2_az` setting ki value `"ap-south-1b"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub1_name = "db-pvt-sub1"` | `db_pvt_sub1_name` setting ki value `"db-pvt-sub1"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub1_cidr = "20.0.5.0/24"` | `db_pvt_sub1_cidr` setting ki value `"20.0.5.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub1_az = "ap-south-1a"` | `db_pvt_sub1_az` setting ki value `"ap-south-1a"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub2_name = "db-pvt-sub2"` | `db_pvt_sub2_name` setting ki value `"db-pvt-sub2"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub2_cidr = "20.0.6.0/24"` | `db_pvt_sub2_cidr` setting ki value `"20.0.6.0/24"` set karta hai; ye resource/module ki required configuration hai. |
| `db_pvt_sub2_az = "ap-south-1b"` | `db_pvt_sub2_az` setting ki value `"ap-south-1b"` set karta hai; ye resource/module ki required configuration hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "public_subnet_1_id" { value = module.subnet.web_pub_sub1_id }
output "public_subnet_2_id" { value = module.subnet.web_pub_sub2_id }
output "app_subnet_1_id" { value = module.subnet.app_pvt_sub1_id }
output "app_subnet_2_id" { value = module.subnet.app_pvt_sub2_id }
output "db_subnet_1_id" { value = module.subnet.db_pvt_sub1_id }
output "db_subnet_2_id" { value = module.subnet.db_pvt_sub2_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "public_subnet_1_id" { value = module.subnet.web_pub_sub1_id }` | `public_subnet_1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "public_subnet_2_id" { value = module.subnet.web_pub_sub2_id }` | `public_subnet_2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_subnet_1_id" { value = module.subnet.app_pvt_sub1_id }` | `app_subnet_1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_subnet_2_id" { value = module.subnet.app_pvt_sub2_id }` | `app_subnet_2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "db_subnet_1_id" { value = module.subnet.db_pvt_sub1_id }` | `db_subnet_1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "db_subnet_2_id" { value = module.subnet.db_pvt_sub2_id }` | `db_subnet_2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Console → VPC → Subnets mein 6 subnets verify karo. CIDR/AZ names upar ke values se match hone chahiye. Note: subnet ka public/private behavior route table aur public-IP setting se decide hota hai; sirf naam se nahi.


## Step 3 — Internet Gateway

**Is step ka purpose:** IGW VPC ko internet gateway route provide karta hai; public route table later default route ko is IGW se connect karegi.


### A. Module folder aur files banao


### `modules/igw/variables.tf`

```hcl
variable "vpc_id" {
    description = "Id of the VPC"
    type = string
}

variable "igw_name" {
    description = "Name of the Internet Gateway" 
    type = string 
}
```

**Code explanation — modules/igw/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Id of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "igw_name" {` | `igw_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the Internet Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/igw/main.tf`

```hcl
resource "aws_internet_gateway" "internet_gateway" {
    vpc_id = var.vpc_id

    tags = {
        Name = var.igw_name
    }  
}
```

**Code explanation — modules/igw/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_internet_gateway" "internet_gateway" {` | `aws_internet_gateway` resource declaration: VPC ke saath Internet Gateway attach karta hai. `internet_gateway` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.igw_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.igw_name` se read hoti hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/igw/outputs.tf`

```hcl
output "igw_id" {
    description = "Id of the Internet Gateway"
    value = aws_internet_gateway.internet_gateway.id
}
```

**Code explanation — modules/igw/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "igw_id" {` | `igw_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of the Internet Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_internet_gateway.internet_gateway.id` | Output mein `aws_internet_gateway.internet_gateway.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "igw_name" {
  description = "Name of the Internet Gateway"
  type        = string
}
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "igw_name" {` | `igw_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the Internet Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "igw" {
  source   = "../modules/igw"
  vpc_id   = module.vpc.vpc_id
  igw_name = var.igw_name
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "igw" {` | Child module `igw` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source   = "../modules/igw"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `vpc_id   = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| `igw_name = var.igw_name` | `var.igw_name` se is module ka input variable read karke `igw_name` setting mein pass karta hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
igw_name = "my-igw"
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `igw_name = "my-igw"` | `igw_name` setting ki value `"my-igw"` set karta hai; ye resource/module ki required configuration hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "igw_id" { value = module.igw.igw_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "igw_id" { value = module.igw.igw_id }` | `igw_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Console → VPC → Internet Gateways mein `my-igw` select karke attached VPC verify karo. `module.igw` ko VPC ID `module.vpc.vpc_id` se mila hai.


## Step 4 — NAT Gateway

**Is step ka purpose:** NAT Gateway private application instances ko outbound internet access deta hai; it is created in a public subnet and uses an Elastic IP.


### A. Module folder aur files banao


### `modules/nat/variable.tf`

```hcl
variable "public_subnet_id" {
    description = "Id of the public subnet where NAT Gateway will be created"
    type = string
}

variable "nat_name" {
    description = "Name of NAT Gateway"
    type = string  
}
```

**Code explanation — modules/nat/variable.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "public_subnet_id" {` | `public_subnet_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Id of the public subnet where NAT Gateway will be created"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "nat_name" {` | `nat_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of NAT Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/nat/main.tf`

```hcl
resource "aws_eip" "nat" {
    domain = "vpc"

    tags = {
        Name = "${var.nat_name}-eip"
    }  
}

resource "aws_nat_gateway" "nat_gateway" {
    allocation_id = aws_eip.nat.id
    subnet_id = var.public_subnet_id

    tags = {
      Name = var.nat_name
    }

    depends_on = [ aws_eip.nat ]
}
```

**Code explanation — modules/nat/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_eip" "nat" {` | `aws_eip` resource declaration: NAT ke liye static public Elastic IP allocate karta hai. `nat` is module ke andar iska Terraform local reference name hai. |
| `domain = "vpc"` | Elastic IP ko VPC domain ke liye allocate karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "${var.nat_name}-eip"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_nat_gateway" "nat_gateway" {` | `aws_nat_gateway` resource declaration: Public subnet mein NAT Gateway create karta hai. `nat_gateway` is module ke andar iska Terraform local reference name hai. |
| `allocation_id = aws_eip.nat.id` | NAT Gateway ko allocated Elastic IP se associate karta hai. |
| `subnet_id = var.public_subnet_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.public_subnet_id` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.nat_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.nat_name` se read hoti hai. |
| `depends_on = [ aws_eip.nat ]` | Explicit dependency set karta hai; Terraform ko batata hai ki listed resource pehle ready hona chahiye. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/nat/outputs.tf`

```hcl
output "nat_gateway_id" {
    description = "Id of the NAT Gateway"
    value = aws_nat_gateway.nat_gateway.id  
}

output "nat_eip_id" {
  description = "Allocation ID of the NAT Gateway Elastic IP"
  value = aws_eip.nat.id
}
```

**Code explanation — modules/nat/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "nat_gateway_id" {` | `nat_gateway_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Id of the NAT Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_nat_gateway.nat_gateway.id` | Output mein `aws_nat_gateway.nat_gateway.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "nat_eip_id" {` | `nat_eip_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Allocation ID of the NAT Gateway Elastic IP"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value = aws_eip.nat.id` | Output mein `aws_eip.nat.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "nat_name" {
  description = "Name of NAT Gateway"
  type        = string
}
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "nat_name" {` | `nat_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of NAT Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "nat" {
  source           = "../modules/nat"
  public_subnet_id = module.subnet.web_pub_sub1_id
  nat_name         = var.nat_name
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "nat" {` | Child module `nat` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source           = "../modules/nat"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `public_subnet_id = module.subnet.web_pub_sub1_id` | NAT Gateway ko public subnet mein place karne ke liye subnet ID deta hai. Value previous module ke output `module.subnet.web_pub_sub1_id` se aati hai. |
| `nat_name         = var.nat_name` | `var.nat_name` se is module ka input variable read karke `nat_name` setting mein pass karta hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
nat_name = "my-nat"
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `nat_name = "my-nat"` | `nat_name` setting ki value `"my-nat"` set karta hai; ye resource/module ki required configuration hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "nat_gateway_id" { value = module.nat.nat_gateway_id }
output "nat_eip_id" { value = module.nat.nat_eip_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "nat_gateway_id" { value = module.nat.nat_gateway_id }` | `nat_gateway_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "nat_eip_id" { value = module.nat.nat_eip_id }` | `nat_eip_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Console → VPC → NAT Gateways mein status `Available`, subnet `web-pub-sub1` aur Elastic IP verify karo. NAT Gateway aur Elastic IP charges generate kar sakte hain; lab complete hone par destroy karo.


## Step 5 — Route Tables

**Is step ka purpose:** Route tables control traffic paths: public subnet traffic uses IGW; app and DB private subnet traffic uses NAT in the original source design.


### A. Module folder aur files banao


### `modules/route-table/variable.tf`

```hcl
variable "vpc_id" {
  description = "ID of the VPC"
  type        = string
}

variable "web_subnet_1_id" {
  description = "ID of public subnet 1"
  type        = string
}

variable "web_subnet_2_id" {
  description = "ID of public subnet 2"
  type        = string
}

variable "app_subnet_1_id" {
  description = "ID of app private subnet 1"
  type        = string
}

variable "app_subnet_2_id" {
  description = "ID of app private subnet 2"
  type        = string
}

variable "db_subnet_1_id" {
  description = "ID of DB private subnet 1"
  type        = string
}

variable "db_subnet_2_id" {
  description = "ID of DB private subnet 2"
  type        = string
}

variable "igw_id" {
  description = "ID of the Internet Gateway"
  type        = string
}

variable "nat_gateway_id" {
  description = "ID of the NAT Gateway"
  type        = string
}
```

**Code explanation — modules/route-table/variable.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_subnet_1_id" {` | `web_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "web_subnet_2_id" {` | `web_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_subnet_1_id" {` | `app_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of app private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_subnet_2_id" {` | `app_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of app private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_subnet_1_id" {` | `db_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of DB private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_subnet_2_id" {` | `db_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of DB private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "igw_id" {` | `igw_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of the Internet Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "nat_gateway_id" {` | `nat_gateway_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of the NAT Gateway"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/route-table/maint.tf`

```hcl
resource "aws_route_table" "web" {
    vpc_id = var.vpc_id

    route {
        cidr_block = "0.0.0.0/0"
        gateway_id = var.igw_id
    }

    tags = {
      Name = "route-web"
    }
}

resource "aws_route_table" "app" {
    vpc_id = var.vpc_id

    route {
        cidr_block = "0.0.0.0/0"
        nat_gateway_id = var.nat_gateway_id
    }

    tags = {
      Name = "route-app"
    }
}

resource "aws_route_table" "db" {
    vpc_id = var.vpc_id

    route {
        cidr_block = "0.0.0.0/0"
        nat_gateway_id = var.nat_gateway_id
    }

    tags = {
      Name = "route-db"
    }
}

resource "aws_route_table_association" "web_subnet_1" {
  subnet_id      = var.web_subnet_1_id
  route_table_id = aws_route_table.web.id
}

resource "aws_route_table_association" "web_subnet_2" {
  subnet_id      = var.web_subnet_2_id
  route_table_id = aws_route_table.web.id
}

resource "aws_route_table_association" "app_subnet_1" {
  subnet_id      = var.app_subnet_1_id
  route_table_id = aws_route_table.app.id
}

resource "aws_route_table_association" "app_subnet_2" {
  subnet_id      = var.app_subnet_2_id
  route_table_id = aws_route_table.app.id
}

resource "aws_route_table_association" "db_subnet_1" {
  subnet_id      = var.db_subnet_1_id
  route_table_id = aws_route_table.db.id
}

resource "aws_route_table_association" "db_subnet_2" {
  subnet_id      = var.db_subnet_2_id
  route_table_id = aws_route_table.db.id
}
```

**Code explanation — modules/route-table/maint.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_route_table" "web" {` | `aws_route_table` resource declaration: Subnet traffic ke routes define karne ke liye route table create karta hai. `web` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `route {` | Route block; destination network aur us tak pahunchne wala gateway/target define karta hai. |
| `cidr_block = "0.0.0.0/0"` | VPC/subnet ka IP address range define karta hai. |
| `gateway_id = var.igw_id` | Route ka target Internet Gateway set karta hai. Iski actual value module ke input `var.igw_id` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "route-web"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_route_table" "app" {` | `aws_route_table` resource declaration: Subnet traffic ke routes define karne ke liye route table create karta hai. `app` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `route {` | Route block; destination network aur us tak pahunchne wala gateway/target define karta hai. |
| `cidr_block = "0.0.0.0/0"` | VPC/subnet ka IP address range define karta hai. |
| `nat_gateway_id = var.nat_gateway_id` | Private subnet ke outbound route ka target NAT Gateway set karta hai. Iski actual value module ke input `var.nat_gateway_id` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "route-app"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_route_table" "db" {` | `aws_route_table` resource declaration: Subnet traffic ke routes define karne ke liye route table create karta hai. `db` is module ke andar iska Terraform local reference name hai. |
| `vpc_id = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `route {` | Route block; destination network aur us tak pahunchne wala gateway/target define karta hai. |
| `cidr_block = "0.0.0.0/0"` | VPC/subnet ka IP address range define karta hai. |
| `nat_gateway_id = var.nat_gateway_id` | Private subnet ke outbound route ka target NAT Gateway set karta hai. Iski actual value module ke input `var.nat_gateway_id` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "route-db"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_route_table_association" "web_subnet_1" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `web_subnet_1` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.web_subnet_1_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.web_subnet_1_id` se read hoti hai. |
| `route_table_id = aws_route_table.web.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| `resource "aws_route_table_association" "web_subnet_2" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `web_subnet_2` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.web_subnet_2_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.web_subnet_2_id` se read hoti hai. |
| `route_table_id = aws_route_table.web.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| `resource "aws_route_table_association" "app_subnet_1" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `app_subnet_1` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.app_subnet_1_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.app_subnet_1_id` se read hoti hai. |
| `route_table_id = aws_route_table.app.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| `resource "aws_route_table_association" "app_subnet_2" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `app_subnet_2` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.app_subnet_2_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.app_subnet_2_id` se read hoti hai. |
| `route_table_id = aws_route_table.app.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| `resource "aws_route_table_association" "db_subnet_1" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `db_subnet_1` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.db_subnet_1_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.db_subnet_1_id` se read hoti hai. |
| `route_table_id = aws_route_table.db.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| `resource "aws_route_table_association" "db_subnet_2" {` | `aws_route_table_association` resource declaration: Route table ko selected subnet ke saath associate karta hai. `db_subnet_2` is module ke andar iska Terraform local reference name hai. |
| `subnet_id      = var.db_subnet_2_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.db_subnet_2_id` se read hoti hai. |
| `route_table_id = aws_route_table.db.id` | Kaunsi route table ko route/association attach karni hai, uski ID deta hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/route-table/output.tf`

```hcl
output "web_route_table_id" {
  description = "ID of the public route table"
  value       = aws_route_table.web.id
}

output "app_route_table_id" {
  description = "ID of the app private route table"
  value       = aws_route_table.app.id
}

output "db_route_table_id" {
  description = "ID of the DB private route table"
  value       = aws_route_table.db.id
}
```

**Code explanation — modules/route-table/output.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "web_route_table_id" {` | `web_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the public route table"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_route_table.web.id` | Output mein `aws_route_table.web.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_route_table_id" {` | `app_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the app private route table"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_route_table.app.id` | Output mein `aws_route_table.app.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_route_table_id" {` | `db_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the DB private route table"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_route_table.db.id` | Output mein `aws_route_table.db.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


Is stage ke liye koi naya root input variable nahi chahiye.


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "route_table" {
  source = "../modules/route-table"
  vpc_id = module.vpc.vpc_id

  web_subnet_1_id = module.subnet.web_pub_sub1_id
  web_subnet_2_id = module.subnet.web_pub_sub2_id
  app_subnet_1_id = module.subnet.app_pvt_sub1_id
  app_subnet_2_id = module.subnet.app_pvt_sub2_id
  db_subnet_1_id  = module.subnet.db_pvt_sub1_id
  db_subnet_2_id  = module.subnet.db_pvt_sub2_id

  igw_id         = module.igw.igw_id
  nat_gateway_id = module.nat.nat_gateway_id
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "route_table" {` | Child module `route_table` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/route-table"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `vpc_id = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| `web_subnet_1_id = module.subnet.web_pub_sub1_id` | Pehle subnet module se pehle public subnet ki ID receive karta hai. Value previous module ke output `module.subnet.web_pub_sub1_id` se aati hai. |
| `web_subnet_2_id = module.subnet.web_pub_sub2_id` | Pehle subnet module se doosre public subnet ki ID receive karta hai. Value previous module ke output `module.subnet.web_pub_sub2_id` se aati hai. |
| `app_subnet_1_id = module.subnet.app_pvt_sub1_id` | Pehle subnet module se pehle application private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.app_pvt_sub1_id` se aati hai. |
| `app_subnet_2_id = module.subnet.app_pvt_sub2_id` | Pehle subnet module se doosre application private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.app_pvt_sub2_id` se aati hai. |
| `db_subnet_1_id  = module.subnet.db_pvt_sub1_id` | Pehle subnet module se pehle database private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.db_pvt_sub1_id` se aati hai. |
| `db_subnet_2_id  = module.subnet.db_pvt_sub2_id` | Pehle subnet module se doosre database private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.db_pvt_sub2_id` se aati hai. |
| `igw_id         = module.igw.igw_id` | Pehle wale module ka output read karke `igw_id` setting mein pass karta hai; isse modules ke beech ID/value flow hoti hai. |
| `nat_gateway_id = module.nat.nat_gateway_id` | Private subnet ke outbound route ka target NAT Gateway set karta hai. Value previous module ke output `module.nat.nat_gateway_id` se aati hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "web_route_table_id" { value = module.route_table.web_route_table_id }
output "app_route_table_id" { value = module.route_table.app_route_table_id }
output "db_route_table_id" { value = module.route_table.db_route_table_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "web_route_table_id" { value = module.route_table.web_route_table_id }` | `web_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_route_table_id" { value = module.route_table.app_route_table_id }` | `app_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "db_route_table_id" { value = module.route_table.db_route_table_id }` | `db_route_table_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Console → VPC → Route Tables mein 3 route tables aur 6 subnet associations verify karo. Public route table mein `0.0.0.0/0 → igw-...`; app aur DB tables mein `0.0.0.0/0 → nat-...` hona chahiye. Source design DB subnet ko bhi NAT route deta hai; production design mein DB subnet ko aam taur par internet egress ki zaroorat nahi hoti, isliye is behavior ko samajhkar hi deploy karo.


## Step 6 — Security Groups

**Is step ka purpose:** Create separate security groups for Jump host, ALB and application servers. This step uses the original source rules; SSH is open to the internet in that source and should be restricted before real deployment.


### A. Module folder aur files banao


### `modules/security-group/variables.tf`

```hcl
variable "vpc_id" {
    description = "Id of the VPC"
}
```

**Code explanation — modules/security-group/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Id of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/security-group/main.tf`

```hcl
resource "aws_security_group" "jump" {
  name        = "jump-sg"
  description = "Security group for jump server"
  vpc_id      = var.vpc_id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "jump-sg"
  }
}


resource "aws_security_group" "alb" {
  name        = "alb-sg"
  description = "Security group for Application Load Balancer"
  vpc_id      = var.vpc_id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "alb-sg"
  }
}


resource "aws_security_group" "app" {
  name        = "app-sg"
  description = "Security group for application servers"
  vpc_id      = var.vpc_id

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description     = "Traffic from ALB"
    from_port       = 0
    to_port         = 0
    protocol        = "-1"
    security_groups = [aws_security_group.alb.id]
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

**Code explanation — modules/security-group/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_security_group" "jump" {` | `aws_security_group` resource declaration: AWS network firewall/security group create karta hai. `jump` is module ke andar iska Terraform local reference name hai. |
| `name        = "jump-sg"` | AWS resource ka name set karta hai. |
| `description = "Security group for jump server"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `vpc_id      = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description = "SSH"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port   = 22` | Security Group rule ka starting port set karta hai. |
| `to_port     = 22` | Security Group rule ka ending port set karta hai. |
| `protocol    = "tcp"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description = "HTTP"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port   = 80` | Security Group rule ka starting port set karta hai. |
| `to_port     = 80` | Security Group rule ka ending port set karta hai. |
| `protocol    = "tcp"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `egress {` | Security Group rule block: outbound traffic allow/deny rules define karta hai. |
| `from_port   = 0` | Security Group rule ka starting port set karta hai. |
| `to_port     = 0` | Security Group rule ka ending port set karta hai. |
| `protocol    = "-1"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "jump-sg"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_security_group" "alb" {` | `aws_security_group` resource declaration: AWS network firewall/security group create karta hai. `alb` is module ke andar iska Terraform local reference name hai. |
| `name        = "alb-sg"` | AWS resource ka name set karta hai. |
| `description = "Security group for Application Load Balancer"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `vpc_id      = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description = "HTTP"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port   = 80` | Security Group rule ka starting port set karta hai. |
| `to_port     = 80` | Security Group rule ka ending port set karta hai. |
| `protocol    = "tcp"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `egress {` | Security Group rule block: outbound traffic allow/deny rules define karta hai. |
| `from_port   = 0` | Security Group rule ka starting port set karta hai. |
| `to_port     = 0` | Security Group rule ka ending port set karta hai. |
| `protocol    = "-1"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "alb-sg"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_security_group" "app" {` | `aws_security_group` resource declaration: AWS network firewall/security group create karta hai. `app` is module ke andar iska Terraform local reference name hai. |
| `name        = "app-sg"` | AWS resource ka name set karta hai. |
| `description = "Security group for application servers"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `vpc_id      = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description = "SSH"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port   = 22` | Security Group rule ka starting port set karta hai. |
| `to_port     = 22` | Security Group rule ka ending port set karta hai. |
| `protocol    = "tcp"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description     = "Traffic from ALB"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port       = 0` | Security Group rule ka starting port set karta hai. |
| `to_port         = 0` | Security Group rule ka ending port set karta hai. |
| `protocol        = "-1"` | Listener/target traffic ka protocol set karta hai. |
| `security_groups = [aws_security_group.alb.id]` | ALB/EC2 resource ke saath attach hone wale Security Group IDs ki list set karta hai. |
| `egress {` | Security Group rule block: outbound traffic allow/deny rules define karta hai. |
| `from_port   = 0` | Security Group rule ka starting port set karta hai. |
| `to_port     = 0` | Security Group rule ka ending port set karta hai. |
| `protocol    = "-1"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "app-sg"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/security-group/outputs.tf`

```hcl
output "jump_sg_id" {
  description = "ID of the jump server security group"
  value       = aws_security_group.jump.id
}

output "alb_sg_id" {
  description = "ID of the ALB security group"
  value       = aws_security_group.alb.id
}

output "app_sg_id" {
  description = "ID of the application server security group"
  value       = aws_security_group.app.id
}
```

**Code explanation — modules/security-group/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "jump_sg_id" {` | `jump_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the jump server security group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_security_group.jump.id` | Output mein `aws_security_group.jump.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "alb_sg_id" {` | `alb_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the ALB security group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_security_group.alb.id` | Output mein `aws_security_group.alb.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_sg_id" {` | `app_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the application server security group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_security_group.app.id` | Output mein `aws_security_group.app.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


Is stage ke liye koi naya root input variable nahi chahiye.


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "security_group" {
  source = "../modules/security-group"
  vpc_id = module.vpc.vpc_id
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "security_group" {` | Child module `security_group` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/security-group"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `vpc_id = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "jump_sg_id" { value = module.security_group.jump_sg_id }
output "alb_sg_id" { value = module.security_group.alb_sg_id }
output "app_sg_id" { value = module.security_group.app_sg_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "jump_sg_id" { value = module.security_group.jump_sg_id }` | `jump_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "alb_sg_id" { value = module.security_group.alb_sg_id }` | `alb_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_sg_id" { value = module.security_group.app_sg_id }` | `app_sg_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Console → EC2 → Security Groups mein `jump-sg`, `alb-sg`, `app-sg` verify karo. Original source mein Jump SSH aur App SSH `0.0.0.0/0` se allowed hai; real AWS account mein trusted IP `/32` aur app SSH ko Jump SG se restrict karna safer hai.


## Step 7 — RDS MySQL

**Is step ka purpose:** RDS creates a private MySQL database in the two DB subnets. Its DB security group accepts MySQL only from the application security group.


### A. Module folder aur files banao


### `modules/rds/variables.tf`

```hcl
variable "db_identifier" {
  description = "Identifier of the RDS database"
  type        = string
}

variable "db_name" {
  description = "Name of the application database"
  type        = string
}

variable "db_username" {
  description = "Master username for the database"
  type        = string
}

variable "db_password" {
  description = "Master password for the database"
  type        = string
  sensitive   = true
}

variable "db_subnet_1_id" {
  description = "ID of DB private subnet 1"
  type        = string
}

variable "db_subnet_2_id" {
  description = "ID of DB private subnet 2"
  type        = string
}

variable "vpc_id" {
  description = "ID of the VPC"
  type        = string
}

variable "app_sg_id" {
  description = "Security group ID of the application servers"
  type        = string
}
```

**Code explanation — modules/rds/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "db_identifier" {` | `db_identifier` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Identifier of the RDS database"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_name" {` | `db_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the application database"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_username" {` | `db_username` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Master username for the database"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_password" {` | `db_password` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Master password for the database"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `sensitive   = true` | Terraform output/value ko terminal par hide karta hai; value phir bhi state mein ho sakti hai. |
| `variable "db_subnet_1_id" {` | `db_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of DB private subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_subnet_2_id" {` | `db_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of DB private subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_sg_id" {` | `app_sg_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Security group ID of the application servers"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/rds/main.tf`

```hcl
resource "aws_security_group" "db" {
  name        = "db-sg"
  description = "Security group for RDS database"
  vpc_id      = var.vpc_id

  ingress {
    description     = "MySQL from application servers"
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [var.app_sg_id]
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

resource "aws_db_subnet_group" "db_subnet_group" {
  name = "db-subnetgroup"

  subnet_ids = [
    var.db_subnet_1_id,
    var.db_subnet_2_id
  ]

  tags = {
    Name = "db-subnetgroup"
  }
}

resource "aws_db_instance" "db_instance" {
  identifier = var.db_identifier

  engine         = "mysql"
  instance_class = "db.t3.micro"

  allocated_storage = 20
  storage_type      = "gp3"

  db_name  = var.db_name
  username = var.db_username
  password = var.db_password

  db_subnet_group_name = aws_db_subnet_group.db_subnet_group.name

  vpc_security_group_ids = [
    aws_security_group.db.id
  ]

  publicly_accessible = false

  skip_final_snapshot = true

  tags = {
    Name = var.db_identifier
  }
}
```

**Code explanation — modules/rds/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_security_group" "db" {` | `aws_security_group` resource declaration: AWS network firewall/security group create karta hai. `db` is module ke andar iska Terraform local reference name hai. |
| `name        = "db-sg"` | AWS resource ka name set karta hai. |
| `description = "Security group for RDS database"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `vpc_id      = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `ingress {` | Security Group rule block: inbound traffic allow/deny rules define karta hai. |
| `description     = "MySQL from application servers"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `from_port       = 3306` | Security Group rule ka starting port set karta hai. |
| `to_port         = 3306` | Security Group rule ka ending port set karta hai. |
| `protocol        = "tcp"` | Listener/target traffic ka protocol set karta hai. |
| `security_groups = [var.app_sg_id]` | ALB/EC2 resource ke saath attach hone wale Security Group IDs ki list set karta hai. |
| `egress {` | Security Group rule block: outbound traffic allow/deny rules define karta hai. |
| `from_port   = 0` | Security Group rule ka starting port set karta hai. |
| `to_port     = 0` | Security Group rule ka ending port set karta hai. |
| `protocol    = "-1"` | Listener/target traffic ka protocol set karta hai. |
| `cidr_blocks = ["0.0.0.0/0"]` | Traffic ko allow karne wale source/destination IP ranges set karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "db-sg"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_db_subnet_group" "db_subnet_group" {` | `aws_db_subnet_group` resource declaration: RDS ko use karne ke liye DB subnets ka group banata hai. `db_subnet_group` is module ke andar iska Terraform local reference name hai. |
| `name = "db-subnetgroup"` | AWS resource ka name set karta hai. |
| `subnet_ids = [` | `subnet_ids` ke liye multiple values ki list deta hai. |
| `var.db_subnet_1_id,` | Root/module input variable `var.db_subnet_1_id` ki value list ya argument mein pass karta hai. |
| `var.db_subnet_2_id` | Root/module input variable `var.db_subnet_2_id` ki value list ya argument mein pass karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "db-subnetgroup"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_db_instance" "db_instance" {` | `aws_db_instance` resource declaration: Amazon RDS database instance create karta hai. `db_instance` is module ke andar iska Terraform local reference name hai. |
| `identifier = var.db_identifier` | AWS Console/API mein RDS instance ka unique identifier set karta hai. Iski actual value module ke input `var.db_identifier` se read hoti hai. |
| `engine         = "mysql"` | RDS database engine select karta hai, jaise MySQL. |
| `instance_class = "db.t3.micro"` | RDS instance ka compute size select karta hai. |
| `allocated_storage = 20` | RDS ke initial storage ka size GB mein set karta hai. |
| `storage_type      = "gp3"` | RDS storage type choose karta hai. |
| `db_name  = var.db_name` | Create hone wale initial database ka naam set karta hai. Iski actual value module ke input `var.db_name` se read hoti hai. |
| `username = var.db_username` | Database ka master username set karta hai. Iski actual value module ke input `var.db_username` se read hoti hai. |
| `password = var.db_password` | Database master password set karta hai; is value ko secret rakhna zaroori hai. Iski actual value module ke input `var.db_password` se read hoti hai. |
| `db_subnet_group_name = aws_db_subnet_group.db_subnet_group.name` | RDS ko DB subnet group ke saath associate karta hai. |
| `vpc_security_group_ids = [` | EC2 instance ke saath attach hone wale Security Group IDs set karta hai. |
| `aws_security_group.db.id` | Pehle declare kiye AWS resource `aws_security_group.db.id` ki property ko reference karta hai. |
| `publicly_accessible = false` | Database ko public endpoint access dena hai ya nahi, ye set karta hai. |
| `skip_final_snapshot = true` | RDS delete ke waqt final snapshot behavior set karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.db_identifier` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.db_identifier` se read hoti hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/rds/outputs.tf`

```hcl
output "db_instance_id" {
  description = "ID of the RDS instance"
  value       = aws_db_instance.db_instance.id
}

output "db_endpoint" {
  description = "Endpoint of the RDS instance"
  value       = aws_db_instance.db_instance.address
}

output "db_port" {
  description = "Port of the RDS instance"
  value       = aws_db_instance.db_instance.port
}

output "db_security_group_id" {
  description = "ID of the database security group"
  value       = aws_security_group.db.id
}
```

**Code explanation — modules/rds/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "db_instance_id" {` | `db_instance_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the RDS instance"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_db_instance.db_instance.id` | Output mein `aws_db_instance.db_instance.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_endpoint" {` | `db_endpoint` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Endpoint of the RDS instance"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_db_instance.db_instance.address` | Output mein `aws_db_instance.db_instance.address` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_port" {` | `db_port` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Port of the RDS instance"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_db_instance.db_instance.port` | Output mein `aws_db_instance.db_instance.port` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "db_security_group_id" {` | `db_security_group_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the database security group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_security_group.db.id` | Output mein `aws_security_group.db.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "db_identifier" {
  type = string
}
variable "db_name" {
  type = string
}
variable "db_username" {
  type = string
}
variable "db_password" {
  type = string
  sensitive = true
}
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "db_identifier" {` | `db_identifier` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_name" {` | `db_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_username" {` | `db_username` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_password" {` | `db_password` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `type = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `sensitive = true` | Terraform output/value ko terminal par hide karta hai; value phir bhi state mein ho sakti hai. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "rds" {
  source = "../modules/rds"
  db_identifier = var.db_identifier
  db_name       = var.db_name
  db_username   = var.db_username
  db_password   = var.db_password
  vpc_id        = module.vpc.vpc_id
  db_subnet_1_id = module.subnet.db_pvt_sub1_id
  db_subnet_2_id = module.subnet.db_pvt_sub2_id
  app_sg_id      = module.security_group.app_sg_id
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "rds" {` | Child module `rds` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/rds"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `db_identifier = var.db_identifier` | RDS instance ka AWS identifier set karta hai. Iski actual value module ke input `var.db_identifier` se read hoti hai. |
| `db_name       = var.db_name` | Create hone wale initial database ka naam set karta hai. Iski actual value module ke input `var.db_name` se read hoti hai. |
| `db_username   = var.db_username` | Database login username input ko resource/module tak pass karta hai. Iski actual value module ke input `var.db_username` se read hoti hai. |
| `db_password   = var.db_password` | Database password input ko resource/module tak pass karta hai; ise secret ke roop mein protect karna chahiye. Iski actual value module ke input `var.db_password` se read hoti hai. |
| `vpc_id        = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| `db_subnet_1_id = module.subnet.db_pvt_sub1_id` | Pehle subnet module se pehle database private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.db_pvt_sub1_id` se aati hai. |
| `db_subnet_2_id = module.subnet.db_pvt_sub2_id` | Pehle subnet module se doosre database private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.db_pvt_sub2_id` se aati hai. |
| `app_sg_id      = module.security_group.app_sg_id` | Application EC2/RDS ke liye required application Security Group ID pass karta hai. Value previous module ke output `module.security_group.app_sg_id` se aati hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
db_identifier = "mydb-project"
db_name       = "projectdb"
db_username   = "admin"
# db_password yahan mat likho; environment variable se do.
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `db_identifier = "mydb-project"` | RDS instance ka AWS identifier set karta hai. |
| `db_name       = "projectdb"` | Create hone wale initial database ka naam set karta hai. |
| `db_username   = "admin"` | Database login username input ko resource/module tak pass karta hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "db_endpoint" { value = module.rds.db_endpoint }
output "db_port" { value = module.rds.db_port }
output "db_instance_id" { value = module.rds.db_instance_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "db_endpoint" { value = module.rds.db_endpoint }` | `db_endpoint` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "db_port" { value = module.rds.db_port }` | `db_port` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "db_instance_id" { value = module.rds.db_instance_id }` | `db_instance_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Password PowerShell mein set karo: `$env:TF_VAR_db_password = "Use-A-Strong-Unique-Password"` (apna unique password use karo; chat/Git mein share mat karo). `terraform plan` ke baad apply karo. RDS Console mein status `Available`, Public access `No`, DB subnet group aur DB SG verify karo. Source config `skip_final_snapshot = true` rakhta hai; destroy par final snapshot nahi banega. RDS charges apply honge.


## Step 8 — EC2 instances — Jump + 2 App servers

**Is step ka purpose:** Launch one public Jump server and two private application servers. App server user-data templates receive the RDS endpoint.


### A. Module folder aur files banao


### `modules/ec2/variables.tf`

```hcl
variable "ami_id" {
description = "AMI ID for Ubuntu EC2 instances"
  type        = string
}

variable "key_name" {
  description = "EC2 key pair name"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
}

variable "jump_subnet_id" {
  description = "Public subnet ID for the jump server"
  type        = string
}

variable "app_subnet_1_id" {
  description = "Private app subnet 1 ID"
  type        = string
}

variable "app_subnet_2_id" {
  description = "Private app subnet 2 ID"
  type        = string
}

variable "jump_sg_id" {
  description = "Security group ID for the jump server"
  type        = string
}

variable "app_sg_id" {
  description = "Security group ID for application servers"
  type        = string
}

variable "db_endpoint" {
  description = "RDS database endpoint"
  type        = string
}
```

**Code explanation — modules/ec2/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "ami_id" {` | `ami_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "AMI ID for Ubuntu EC2 instances"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "key_name" {` | `key_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "EC2 key pair name"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "instance_type" {` | `instance_type` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "EC2 instance type"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "jump_subnet_id" {` | `jump_subnet_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Public subnet ID for the jump server"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_subnet_1_id" {` | `app_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Private app subnet 1 ID"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_subnet_2_id" {` | `app_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Private app subnet 2 ID"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "jump_sg_id" {` | `jump_sg_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Security group ID for the jump server"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_sg_id" {` | `app_sg_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Security group ID for application servers"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "db_endpoint" {` | `db_endpoint` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "RDS database endpoint"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/ec2/main.tf`

```hcl
resource "aws_instance" "jump_server" {
  ami                         = var.ami_id
  instance_type               = var.instance_type
  key_name                    = var.key_name
  subnet_id                   = var.jump_subnet_id
  vpc_security_group_ids      = [var.jump_sg_id]
  associate_public_ip_address = true

  user_data = file("${path.module}/user-data/bastion.sh")

  tags = {
    Name = "jump-server"
  }
}


resource "aws_instance" "app_server1" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  key_name               = var.key_name
  subnet_id              = var.app_subnet_1_id
  vpc_security_group_ids = [var.app_sg_id]

  user_data = templatefile("${path.module}/user-data/app-server1.sh", {
  db_endpoint = var.db_endpoint
})

  tags = {
    Name = "app-server1"
  }
}


resource "aws_instance" "app_server2" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  key_name               = var.key_name
  subnet_id              = var.app_subnet_2_id
  vpc_security_group_ids = [var.app_sg_id]

  user_data = templatefile("${path.module}/user-data/app-server2.sh", {
  db_endpoint = var.db_endpoint
})

  tags = {
    Name = "app-server2"
  }
}
```

**Code explanation — modules/ec2/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_instance" "jump_server" {` | `aws_instance` resource declaration: EC2 virtual machine create karta hai. `jump_server` is module ke andar iska Terraform local reference name hai. |
| `ami                         = var.ami_id` | EC2 launch karne ke liye operating system image select karta hai. Iski actual value module ke input `var.ami_id` se read hoti hai. |
| `instance_type               = var.instance_type` | EC2 virtual machine ka CPU/RAM size select karta hai. Iski actual value module ke input `var.instance_type` se read hoti hai. |
| `key_name                    = var.key_name` | EC2 par SSH login ke liye existing key pair select karta hai. Iski actual value module ke input `var.key_name` se read hoti hai. |
| `subnet_id                   = var.jump_subnet_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.jump_subnet_id` se read hoti hai. |
| `vpc_security_group_ids      = [var.jump_sg_id]` | EC2 instance ke saath attach hone wale Security Group IDs set karta hai. |
| `associate_public_ip_address = true` | EC2 ko public IPv4 assign karna hai ya nahi, ye set karta hai. |
| `user_data = file("${path.module}/user-data/bastion.sh")` | EC2 first boot par run hone wali startup script attach karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "jump-server"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_instance" "app_server1" {` | `aws_instance` resource declaration: EC2 virtual machine create karta hai. `app_server1` is module ke andar iska Terraform local reference name hai. |
| `ami                    = var.ami_id` | EC2 launch karne ke liye operating system image select karta hai. Iski actual value module ke input `var.ami_id` se read hoti hai. |
| `instance_type          = var.instance_type` | EC2 virtual machine ka CPU/RAM size select karta hai. Iski actual value module ke input `var.instance_type` se read hoti hai. |
| `key_name               = var.key_name` | EC2 par SSH login ke liye existing key pair select karta hai. Iski actual value module ke input `var.key_name` se read hoti hai. |
| `subnet_id              = var.app_subnet_1_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.app_subnet_1_id` se read hoti hai. |
| `vpc_security_group_ids = [var.app_sg_id]` | EC2 instance ke saath attach hone wale Security Group IDs set karta hai. |
| `user_data = templatefile("${path.module}/user-data/app-server1.sh", {` | EC2 first boot par run hone wali startup script attach karta hai. |
| `db_endpoint = var.db_endpoint` | RDS module se database endpoint output karta hai, jise application configuration use kar sakti hai. Iski actual value module ke input `var.db_endpoint` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "app-server1"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| `resource "aws_instance" "app_server2" {` | `aws_instance` resource declaration: EC2 virtual machine create karta hai. `app_server2` is module ke andar iska Terraform local reference name hai. |
| `ami                    = var.ami_id` | EC2 launch karne ke liye operating system image select karta hai. Iski actual value module ke input `var.ami_id` se read hoti hai. |
| `instance_type          = var.instance_type` | EC2 virtual machine ka CPU/RAM size select karta hai. Iski actual value module ke input `var.instance_type` se read hoti hai. |
| `key_name               = var.key_name` | EC2 par SSH login ke liye existing key pair select karta hai. Iski actual value module ke input `var.key_name` se read hoti hai. |
| `subnet_id              = var.app_subnet_2_id` | Resource ko kis subnet mein create karna hai, us subnet ki ID deta hai. Iski actual value module ke input `var.app_subnet_2_id` se read hoti hai. |
| `vpc_security_group_ids = [var.app_sg_id]` | EC2 instance ke saath attach hone wale Security Group IDs set karta hai. |
| `user_data = templatefile("${path.module}/user-data/app-server2.sh", {` | EC2 first boot par run hone wali startup script attach karta hai. |
| `db_endpoint = var.db_endpoint` | RDS module se database endpoint output karta hai, jise application configuration use kar sakti hai. Iski actual value module ke input `var.db_endpoint` se read hoti hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = "app-server2"` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/ec2/outputs.tf`

```hcl
output "jump_server_id" {
  description = "ID of the jump server"
  value       = aws_instance.jump_server.id
}

output "jump_server_public_ip" {
  description = "Public IP of the jump server"
  value       = aws_instance.jump_server.public_ip
}

output "app_server1_id" {
  description = "ID of application server 1"
  value       = aws_instance.app_server1.id
}

output "app_server2_id" {
  description = "ID of application server 2"
  value       = aws_instance.app_server2.id
}
```

**Code explanation — modules/ec2/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "jump_server_id" {` | `jump_server_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the jump server"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_instance.jump_server.id` | Output mein `aws_instance.jump_server.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "jump_server_public_ip" {` | `jump_server_public_ip` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "Public IP of the jump server"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_instance.jump_server.public_ip` | Output mein `aws_instance.jump_server.public_ip` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_server1_id" {` | `app_server1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of application server 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_instance.app_server1.id` | Output mein `aws_instance.app_server1.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "app_server2_id" {` | `app_server2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of application server 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_instance.app_server2.id` | Output mein `aws_instance.app_server2.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### `modules/ec2/user-data/bastion.sh`

```bash
#!/bin/bash

set -e

apt-get update -y
apt-get install -y openssh-client
```

**Code explanation — modules/ec2/user-data/bastion.sh**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `set -e` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `apt-get update -y` | Ubuntu package manager se packages install/update karta hai. |
| `apt-get install -y openssh-client` | Ubuntu package manager se packages install/update karta hai. |


### `modules/ec2/user-data/app-server1.sh`

```bash
#!/bin/bash

set -e

export DEBIAN_FRONTEND=noninteractive

apt-get update -y

echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" | debconf-set-selections
echo "phpmyadmin phpmyadmin/dbconfig-install boolean false" | debconf-set-selections

apt-get install -y apache2 php php-mysql php-fpm php-mbstring php-xml php-curl php-zip phpmyadmin

a2enmod proxy_fcgi setenvif
a2enconf php8.3-fpm

systemctl enable apache2
systemctl enable php8.3-fpm

systemctl start php8.3-fpm
systemctl start apache2

rm -f /var/www/html/index.html

cat > /var/www/html/index.php <<'EOF'
<?php
echo "PHP server 1";
?>
EOF

chown -R www-data:www-data /var/www/html

systemctl restart php8.3-fpm
systemctl restart apache2

cat > /var/www/html/db-test.php <<EOF
<?php
\$host = "${db_endpoint}";
\$username = "admin";

echo "Application Server 1<br>";
echo "RDS Endpoint: " . \$host;
?>
EOF

cat > /etc/phpmyadmin/config.inc.php <<EOF
<?php

\$cfg['blowfish_secret'] = 'terraform-project-secret-key';

\$i = 1;

\$cfg['Servers'][\$i]['auth_type'] = 'cookie';
\$cfg['Servers'][\$i]['host'] = '${db_endpoint}';
\$cfg['Servers'][\$i]['connect_type'] = 'tcp';
\$cfg['Servers'][\$i]['compress'] = false;
\$cfg['Servers'][\$i]['AllowNoPassword'] = false;

?>
EOF

systemctl restart apache2
```

**Code explanation — modules/ec2/user-data/app-server1.sh**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `set -e` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `export DEBIAN_FRONTEND=noninteractive` | Environment variable set karta hai, jise aage ke commands/processes read kar sakte hain. |
| `apt-get update -y` | Ubuntu package manager se packages install/update karta hai. |
| `echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" \| debconf-set-selections` | Terminal ya file mein text/configuration write karta hai. |
| `echo "phpmyadmin phpmyadmin/dbconfig-install boolean false" \| debconf-set-selections` | Terminal ya file mein text/configuration write karta hai. |
| `apt-get install -y apache2 php php-mysql php-fpm php-mbstring php-xml php-curl php-zip phpmyadmin` | Ubuntu package manager se packages install/update karta hai. |
| `a2enmod proxy_fcgi setenvif` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `a2enconf php8.3-fpm` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `systemctl enable apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl enable php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl start php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl start apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `rm -f /var/www/html/index.html` | File/directory delete karta hai. |
| `cat > /var/www/html/index.php <<'EOF'` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `echo "PHP server 1";` | Terminal ya file mein text/configuration write karta hai. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `chown -R www-data:www-data /var/www/html` | File/directory ka owner ya group set karta hai. |
| `systemctl restart php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl restart apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `cat > /var/www/html/db-test.php <<EOF` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `\$host = "${db_endpoint}";` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$username = "admin";` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `echo "Application Server 1<br>";` | Terminal ya file mein text/configuration write karta hai. |
| `echo "RDS Endpoint: " . \$host;` | Terminal ya file mein text/configuration write karta hai. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `cat > /etc/phpmyadmin/config.inc.php <<EOF` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `\$cfg['blowfish_secret'] = 'terraform-project-secret-key';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$i = 1;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['auth_type'] = 'cookie';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['host'] = '${db_endpoint}';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['connect_type'] = 'tcp';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['compress'] = false;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['AllowNoPassword'] = false;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `systemctl restart apache2` | Linux service ko start/enable/restart ya status check karta hai. |


### `modules/ec2/user-data/app-server2.sh`

```bash
#!/bin/bash

set -e

export DEBIAN_FRONTEND=noninteractive

apt-get update -y

echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" | debconf-set-selections
echo "phpmyadmin phpmyadmin/dbconfig-install boolean false" | debconf-set-selections

apt-get install -y apache2 php php-mysql php-fpm php-mbstring php-xml php-curl php-zip phpmyadmin

a2enmod proxy_fcgi setenvif
a2enconf php8.3-fpm

systemctl enable apache2
systemctl enable php8.3-fpm

systemctl start php8.3-fpm
systemctl start apache2

rm -f /var/www/html/index.html

cat > /var/www/html/index.php <<'EOF'
<?php
echo "PHP server 2";
?>
EOF

chown -R www-data:www-data /var/www/html

systemctl restart php8.3-fpm
systemctl restart apache2

cat > /var/www/html/db-test.php <<EOF
<?php
\$host = "${db_endpoint}";
\$username = "admin";

echo "Application Server 2<br>";
echo "RDS Endpoint: " . \$host;
?>
EOF

cat > /etc/phpmyadmin/config.inc.php <<EOF
<?php

\$cfg['blowfish_secret'] = 'terraform-project-secret-key';

\$i = 1;

\$cfg['Servers'][\$i]['auth_type'] = 'cookie';
\$cfg['Servers'][\$i]['host'] = '${db_endpoint}';
\$cfg['Servers'][\$i]['connect_type'] = 'tcp';
\$cfg['Servers'][\$i]['compress'] = false;
\$cfg['Servers'][\$i]['AllowNoPassword'] = false;

?>
EOF

systemctl restart apache2
```

**Code explanation — modules/ec2/user-data/app-server2.sh**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `set -e` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `export DEBIAN_FRONTEND=noninteractive` | Environment variable set karta hai, jise aage ke commands/processes read kar sakte hain. |
| `apt-get update -y` | Ubuntu package manager se packages install/update karta hai. |
| `echo "phpmyadmin phpmyadmin/reconfigure-webserver multiselect apache2" \| debconf-set-selections` | Terminal ya file mein text/configuration write karta hai. |
| `echo "phpmyadmin phpmyadmin/dbconfig-install boolean false" \| debconf-set-selections` | Terminal ya file mein text/configuration write karta hai. |
| `apt-get install -y apache2 php php-mysql php-fpm php-mbstring php-xml php-curl php-zip phpmyadmin` | Ubuntu package manager se packages install/update karta hai. |
| `a2enmod proxy_fcgi setenvif` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `a2enconf php8.3-fpm` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `systemctl enable apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl enable php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl start php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl start apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `rm -f /var/www/html/index.html` | File/directory delete karta hai. |
| `cat > /var/www/html/index.php <<'EOF'` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `echo "PHP server 2";` | Terminal ya file mein text/configuration write karta hai. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `chown -R www-data:www-data /var/www/html` | File/directory ka owner ya group set karta hai. |
| `systemctl restart php8.3-fpm` | Linux service ko start/enable/restart ya status check karta hai. |
| `systemctl restart apache2` | Linux service ko start/enable/restart ya status check karta hai. |
| `cat > /var/www/html/db-test.php <<EOF` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `\$host = "${db_endpoint}";` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$username = "admin";` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `echo "Application Server 2<br>";` | Terminal ya file mein text/configuration write karta hai. |
| `echo "RDS Endpoint: " . \$host;` | Terminal ya file mein text/configuration write karta hai. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `cat > /etc/phpmyadmin/config.inc.php <<EOF` | File ka content terminal par dikhata hai ya heredoc ke saath file write karta hai. |
| `<?php` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `\$cfg['blowfish_secret'] = 'terraform-project-secret-key';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$i = 1;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['auth_type'] = 'cookie';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['host'] = '${db_endpoint}';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['connect_type'] = 'tcp';` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['compress'] = false;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `\$cfg['Servers'][\$i]['AllowNoPassword'] = false;` | Shell variable ko value assign karta hai, jise script ke agle commands use karte hain. |
| `?>` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `EOF` | Application/server setup ka ye command ya statement is line par required configuration/action perform karta hai. |
| `systemctl restart apache2` | Linux service ko start/enable/restart ya status check karta hai. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "ami_id" { type = string }
variable "key_name" { type = string }
variable "instance_type" { type = string }
```

**Code explanation — resources/variables.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "ami_id" { type = string }` | `ami_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `variable "key_name" { type = string }` | `key_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `variable "instance_type" { type = string }` | `instance_type` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "ec2" {
  source = "../modules/ec2"
  ami_id        = var.ami_id
  key_name      = var.key_name
  instance_type = var.instance_type
  jump_subnet_id  = module.subnet.web_pub_sub1_id
  app_subnet_1_id = module.subnet.app_pvt_sub1_id
  app_subnet_2_id = module.subnet.app_pvt_sub2_id
  jump_sg_id = module.security_group.jump_sg_id
  app_sg_id  = module.security_group.app_sg_id
  db_endpoint = module.rds.db_endpoint
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "ec2" {` | Child module `ec2` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/ec2"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `ami_id        = var.ami_id` | EC2 launch karne ke liye selected AMI ID deta hai. Iski actual value module ke input `var.ami_id` se read hoti hai. |
| `key_name      = var.key_name` | EC2 par SSH login ke liye existing key pair select karta hai. Iski actual value module ke input `var.key_name` se read hoti hai. |
| `instance_type = var.instance_type` | EC2 virtual machine ka CPU/RAM size select karta hai. Iski actual value module ke input `var.instance_type` se read hoti hai. |
| `jump_subnet_id  = module.subnet.web_pub_sub1_id` | Jump/Bastion EC2 ko kis subnet mein launch karna hai, uski ID deta hai. Value previous module ke output `module.subnet.web_pub_sub1_id` se aati hai. |
| `app_subnet_1_id = module.subnet.app_pvt_sub1_id` | Pehle subnet module se pehle application private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.app_pvt_sub1_id` se aati hai. |
| `app_subnet_2_id = module.subnet.app_pvt_sub2_id` | Pehle subnet module se doosre application private subnet ki ID receive karta hai. Value previous module ke output `module.subnet.app_pvt_sub2_id` se aati hai. |
| `jump_sg_id = module.security_group.jump_sg_id` | Jump EC2 ke saath attach hone wale Jump Security Group ki ID deta hai. Value previous module ke output `module.security_group.jump_sg_id` se aati hai. |
| `app_sg_id  = module.security_group.app_sg_id` | Application EC2/RDS ke liye required application Security Group ID pass karta hai. Value previous module ke output `module.security_group.app_sg_id` se aati hai. |
| `db_endpoint = module.rds.db_endpoint` | RDS module se database endpoint output karta hai, jise application configuration use kar sakti hai. Value previous module ke output `module.rds.db_endpoint` se aati hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
ami_id        = "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
key_name      = "projectkey"
instance_type = "t3.micro"
```

**Code explanation — resources/terraform.tfvars — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `ami_id        = "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"` | EC2 launch karne ke liye selected AMI ID deta hai. |
| `key_name      = "projectkey"` | EC2 par SSH login ke liye existing key pair select karta hai. |
| `instance_type = "t3.micro"` | EC2 virtual machine ka CPU/RAM size select karta hai. |
| **Overall flow** | Is configuration ke inputs/attributes upar ke block ke andar set hote hain; Terraform inhe provider/API operation ke liye use karta hai. |


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "jump_server_public_ip" { value = module.ec2.jump_server_public_ip }
output "jump_server_id" { value = module.ec2.jump_server_id }
output "app_server1_id" { value = module.ec2.app_server1_id }
output "app_server2_id" { value = module.ec2.app_server2_id }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "jump_server_public_ip" { value = module.ec2.jump_server_public_ip }` | `jump_server_public_ip` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "jump_server_id" { value = module.ec2.jump_server_id }` | `jump_server_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_server1_id" { value = module.ec2.app_server1_id }` | `app_server1_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "app_server2_id" { value = module.ec2.app_server2_id }` | `app_server2_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



Pehle EC2 → Key Pairs mein `projectkey` naam ka key pair create/download karo (region ap-south-1). Apply ke baad 3 instances `Running` aur 2/2 status checks verify karo. App servers private subnets mein hone chahiye. EC2 → instance → System Log / SSH se cloud-init/user-data errors inspect kar sakte ho. Source user-data scripts ko exact original form mein rakha gaya hai; production use se pehle embedded secrets/configuration ko secure karna zaroori hai.


## Step 9 — Application Load Balancer

**Is step ka purpose:** ALB receives public HTTP traffic and forwards it to the two app EC2 instances through a target group.


### A. Module folder aur files banao


### `modules/alb/variables.tf`

```hcl
variable "alb_name" {
  description = "Name of the Application Load Balancer"
  type        = string
}

variable "target_group_name" {
  description = "Name of the target group"
  type        = string
}

variable "vpc_id" {
  description = "ID of the VPC"
  type        = string
}

variable "public_subnet_1_id" {
  description = "ID of public subnet 1"
  type        = string
}

variable "public_subnet_2_id" {
  description = "ID of public subnet 2"
  type        = string
}

variable "alb_sg_id" {
  description = "Security group ID for the ALB"
  type        = string
}

variable "app_server1_id" {
  description = "ID of application server 1"
  type        = string
}

variable "app_server2_id" {
  description = "ID of application server 2"
  type        = string
}
```

**Code explanation — modules/alb/variables.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `variable "alb_name" {` | `alb_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the Application Load Balancer"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "target_group_name" {` | `target_group_name` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Name of the target group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "vpc_id" {` | `vpc_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of the VPC"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "public_subnet_1_id" {` | `public_subnet_1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of public subnet 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "public_subnet_2_id" {` | `public_subnet_2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of public subnet 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "alb_sg_id" {` | `alb_sg_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "Security group ID for the ALB"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_server1_id" {` | `app_server1_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of application server 1"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| `variable "app_server2_id" {` | `app_server2_id` naam ka input declare karta hai, taaki is module ko value bahar se di ja sake. |
| `description = "ID of application server 2"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `type        = string` | Is input variable ki expected data type set karta hai, jaise string, number, bool ya list. |
| **Overall flow** | Ye file sirf input ka naam/type declare karti hai. Actual value root `terraform.tfvars` se aati hai; module call us value ko yahan pass karta hai. |


### `modules/alb/main.tf`

```hcl
resource "aws_lb_target_group" "app" {
  name     = var.target_group_name
  port     = 80
  protocol = "HTTP"
  vpc_id   = var.vpc_id

  target_type = "instance"

  health_check {
    protocol = "HTTP"
    path     = "/"
  }

  stickiness {
    type = "lb_cookie"
  }
}

resource "aws_lb_target_group_attachment" "app_server1" {
  target_group_arn = aws_lb_target_group.app.arn
  target_id        = var.app_server1_id
  port             = 80
}

resource "aws_lb_target_group_attachment" "app_server2" {
  target_group_arn = aws_lb_target_group.app.arn
  target_id        = var.app_server2_id
  port             = 80
}

resource "aws_lb" "this" {
  name               = var.alb_name
  internal           = false
  load_balancer_type = "application"

  security_groups = [var.alb_sg_id]

  subnets = [
    var.public_subnet_1_id,
    var.public_subnet_2_id
  ]

  tags = {
    Name = var.alb_name
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

**Code explanation — modules/alb/main.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `resource "aws_lb_target_group" "app" {` | `aws_lb_target_group` resource declaration: ALB ke peeche application targets ka group banata hai. `app` is module ke andar iska Terraform local reference name hai. |
| `name     = var.target_group_name` | AWS resource ka name set karta hai. Iski actual value module ke input `var.target_group_name` se read hoti hai. |
| `port     = 80` | Listener/target group ka port set karta hai. |
| `protocol = "HTTP"` | Listener/target traffic ka protocol set karta hai. |
| `vpc_id   = var.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Iski actual value module ke input `var.vpc_id` se read hoti hai. |
| `target_type = "instance"` | ALB target group mein register hone wale target ka type set karta hai, jaise instance. |
| `health_check {` | Target server healthy hai ya nahi, check karne ki settings define karta hai. |
| `protocol = "HTTP"` | Listener/target traffic ka protocol set karta hai. |
| `path     = "/"` | Health check/request ka URL path set karta hai. |
| `stickiness {` | `stickiness` nested configuration block start karta hai; iske andar is feature ki settings di jaati hain. |
| `type = "lb_cookie"` | Target group stickiness ke liye load balancer cookie use karne ka type select karta hai. |
| `resource "aws_lb_target_group_attachment" "app_server1" {` | `aws_lb_target_group_attachment` resource declaration: EC2 instance ko ALB target group mein register karta hai. `app_server1` is module ke andar iska Terraform local reference name hai. |
| `target_group_arn = aws_lb_target_group.app.arn` | Listener/attachment ko target group ke saath connect karta hai. |
| `target_id        = var.app_server1_id` | ALB target group mein register hone wale EC2 instance ki ID deta hai. Iski actual value module ke input `var.app_server1_id` se read hoti hai. |
| `port             = 80` | Listener/target group ka port set karta hai. |
| `resource "aws_lb_target_group_attachment" "app_server2" {` | `aws_lb_target_group_attachment` resource declaration: EC2 instance ko ALB target group mein register karta hai. `app_server2` is module ke andar iska Terraform local reference name hai. |
| `target_group_arn = aws_lb_target_group.app.arn` | Listener/attachment ko target group ke saath connect karta hai. |
| `target_id        = var.app_server2_id` | ALB target group mein register hone wale EC2 instance ki ID deta hai. Iski actual value module ke input `var.app_server2_id` se read hoti hai. |
| `port             = 80` | Listener/target group ka port set karta hai. |
| `resource "aws_lb" "this" {` | `aws_lb` resource declaration: Application Load Balancer create karta hai. `this` is module ke andar iska Terraform local reference name hai. |
| `name               = var.alb_name` | AWS resource ka name set karta hai. Iski actual value module ke input `var.alb_name` se read hoti hai. |
| `internal           = false` | Load Balancer ko internal/private banana hai ya internet-facing, ye select karta hai. |
| `load_balancer_type = "application"` | Load Balancer ka type select karta hai, jaise application. |
| `security_groups = [var.alb_sg_id]` | ALB/EC2 resource ke saath attach hone wale Security Group IDs ki list set karta hai. |
| `subnets = [` | Load Balancer ko kin subnets/AZs mein place karna hai, unki IDs deta hai. |
| `var.public_subnet_1_id,` | Root/module input variable `var.public_subnet_1_id` ki value list ya argument mein pass karta hai. |
| `var.public_subnet_2_id` | Root/module input variable `var.public_subnet_2_id` ki value list ya argument mein pass karta hai. |
| `tags = {` | AWS resource ke Name/metadata tags define karne ke liye map start karta hai. |
| `Name = var.alb_name` | AWS Console mein resource ko pehchanne ke liye Name tag set karta hai. Iski actual value module ke input `var.alb_name` se read hoti hai. |
| `resource "aws_lb_listener" "http" {` | `aws_lb_listener` resource declaration: ALB par incoming port/protocol listener configure karta hai. `http` is module ke andar iska Terraform local reference name hai. |
| `load_balancer_arn = aws_lb.this.arn` | Listener ko kis ALB ke saath attach karna hai, uska ARN deta hai. |
| `port              = 80` | Listener/target group ka port set karta hai. |
| `protocol          = "HTTP"` | Listener/target traffic ka protocol set karta hai. |
| `default_action {` | ALB listener par request aane ke baad kya action lena hai, ye define karta hai. |
| `type             = "forward"` | ALB listener ka action `forward` set karta hai, yani incoming request target group ko bheji jayegi. |
| `target_group_arn = aws_lb_target_group.app.arn` | Listener/attachment ko target group ke saath connect karta hai. |
| **Overall flow** | Module input (`var...`) → is resource block ki settings → Terraform AWS provider ke through AWS resource create/configure karta hai. |


### `modules/alb/outputs.tf`

```hcl
output "alb_id" {
  description = "ID of the Application Load Balancer"
  value       = aws_lb.this.id
}

output "alb_arn" {
  description = "ARN of the Application Load Balancer"
  value       = aws_lb.this.arn
}

output "alb_dns_name" {
  description = "DNS name of the Application Load Balancer"
  value       = aws_lb.this.dns_name
}

output "target_group_arn" {
  description = "ARN of the application target group"
  value       = aws_lb_target_group.app.arn
}
```

**Code explanation — modules/alb/outputs.tf**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "alb_id" {` | `alb_id` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ID of the Application Load Balancer"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_lb.this.id` | Output mein `aws_lb.this.id` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "alb_arn" {` | `alb_arn` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ARN of the Application Load Balancer"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_lb.this.arn` | Output mein `aws_lb.this.arn` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "alb_dns_name" {` | `alb_dns_name` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "DNS name of the Application Load Balancer"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_lb.this.dns_name` | Output mein `aws_lb.this.dns_name` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| `output "target_group_arn" {` | `target_group_arn` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `description = "ARN of the application target group"` | Is variable/output/rule ka purpose readable note mein batata hai; AWS behavior change nahi karta. |
| `value       = aws_lb_target_group.app.arn` | Output mein `aws_lb_target_group.app.arn` resource ki AWS-generated property return karta hai; yahan `.id` resource ID deta hai. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


Is stage ke liye koi naya root input variable nahi chahiye.


`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "alb" {
  source = "../modules/alb"
  alb_name          = "project-alb"
  target_group_name = "app-tg"
  vpc_id = module.vpc.vpc_id
  public_subnet_1_id = module.subnet.web_pub_sub1_id
  public_subnet_2_id = module.subnet.web_pub_sub2_id
  alb_sg_id = module.security_group.alb_sg_id
  app_server1_id = module.ec2.app_server1_id
  app_server2_id = module.ec2.app_server2_id
}
```

**Code explanation — resources/main.tf — module call**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `module "alb" {` | Child module `alb` ko call karta hai; is module ka code execute karke uske resources root configuration ka hissa bante hain. |
| `source = "../modules/alb"` | Child module ka folder/path batata hai jahan module ka Terraform code rakha hai. |
| `alb_name          = "project-alb"` | Application Load Balancer ka naam set karta hai. |
| `target_group_name = "app-tg"` | ALB target group ka naam set karta hai. |
| `vpc_id = module.vpc.vpc_id` | Resource ko kis VPC ke andar create/attach karna hai, us VPC ki ID deta hai. Value previous module ke output `module.vpc.vpc_id` se aati hai. |
| `public_subnet_1_id = module.subnet.web_pub_sub1_id` | ALB ko pehle public subnet mein place karne ke liye subnet ID deta hai. Value previous module ke output `module.subnet.web_pub_sub1_id` se aati hai. |
| `public_subnet_2_id = module.subnet.web_pub_sub2_id` | ALB ko doosre public subnet mein place karne ke liye subnet ID deta hai. Value previous module ke output `module.subnet.web_pub_sub2_id` se aati hai. |
| `alb_sg_id = module.security_group.alb_sg_id` | Application Load Balancer ke saath attach hone wale Security Group ki ID deta hai. Value previous module ke output `module.security_group.alb_sg_id` se aati hai. |
| `app_server1_id = module.ec2.app_server1_id` | Pehle wale module ka output read karke `app_server1_id` setting mein pass karta hai; isse modules ke beech ID/value flow hoti hai. |
| `app_server2_id = module.ec2.app_server2_id` | Pehle wale module ka output read karke `app_server2_id` setting mein pass karta hai; isse modules ke beech ID/value flow hoti hai. |
| **Overall flow** | Root `terraform.tfvars` ki actual value → root variable → module call argument → child module variable → child resource. `module.previous.output` wali line par previous module ki generated ID/value directly aati hai. |


Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "alb_dns_name" { value = module.alb.alb_dns_name }
output "target_group_arn" { value = module.alb.target_group_arn }
```

**Code explanation — resources/outputs.tf — is stage mein add karo**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `output "alb_dns_name" { value = module.alb.alb_dns_name }` | `alb_dns_name` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| `output "target_group_arn" { value = module.alb.target_group_arn }` | `target_group_arn` naam ka output declare karta hai, taaki resource/module ki value bahar available ho. |
| **Overall flow** | Child module ke resource se selected value → module output → root `module.<name>.<output>` reference → next dependent module ya root output. |


### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `cd resources` | Working directory ko `resources` mein set karta hai, taaki Terraform isi root folder ki files padhe. |
| `terraform fmt -recursive` | Terraform files ko standard formatting mein set karta hai; AWS resources create/update nahi karta. |
| `terraform validate` | Configuration syntax aur references check karta hai; AWS resources create nahi karta. |
| `terraform plan` | AWS mein hone wale proposed changes ka preview banata hai. |


Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```

**Code explanation — C. Run aur verify**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform apply` | Plan ke changes AWS par apply karke resources create/update karta hai. |
| `terraform output` | Root configuration ke declared outputs ki current values dikhata hai. |



EC2 → Load Balancers mein ALB state `Active` verify karo. Target Groups → `app-tg` → Targets mein dono app instances `Healthy` hone chahiye. `terraform output alb_dns_name` se DNS copy karke browser mein `http://<ALB-DNS>` open karo. Original source HTTP listener (port 80) use karta hai, HTTPS nahi.


## Final verification checklist

- [ ] VPC `20.0.0.0/20` created
- [ ] 6 subnets in ap-south-1a and ap-south-1b
- [ ] IGW attached
- [ ] NAT Gateway Available
- [ ] 3 route tables and 6 associations
- [ ] Jump, ALB and App security groups
- [ ] RDS Available and not publicly accessible
- [ ] Jump + 2 App EC2 instances running
- [ ] ALB Active and both targets Healthy
- [ ] ALB DNS responds in browser

## Important source-code notes

This guide preserves the original ZIP module code rather than silently replacing its architecture. The original security-group rules expose SSH from `0.0.0.0/0`; restrict before real deployment. The DB route table sends default traffic to NAT in the original design. RDS uses `skip_final_snapshot = true` and does not enable Multi-AZ or deletion protection in the source. The app scripts should be reviewed for hard-coded credentials/configuration and tested for actual DB connectivity; printing an endpoint is not proof of a database query.

## Cleanup

After practice, from `resources` run:

```powershell
terraform destroy
```

**Code explanation — Cleanup**
| Code ki line / part | Ye kya kar raha hai? |
|---|---|
| `terraform destroy` | Is command ko isi practical step ka operation perform karne ke liye run kiya ja raha hai. |


Review the destroy plan and type `yes` only after confirming the resources belong to this lab. Check EC2, RDS, NAT Gateways and Elastic IPs in ap-south-1 afterward.

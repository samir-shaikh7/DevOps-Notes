# AWS Three-Tier Web Application using Terraform

## Complete Beginner-Friendly Practical Guide

> **Project goal:** Blank folder se start karke AWS par Terraform modules ke through three-tier web application infrastructure banana, har file ka purpose samajhna, deploy/test karna aur end mein resources safely destroy karna.
>
> **Learning style:** Pehle folder/file create karo, phir us file ka code paste karo, phir code ka kaam samjho, phir next file par jao. Saare folders ek saath create nahi karne.

---

> **README v2 – source audit + improvement guide**
>
> Is document mein pehle original ZIP ke source-code ke according beginner practical diya gaya hai. Iske baad **Part T onward** mein source audit, security corrections, application/database testing, state protection aur company-style workflow add kiya gaya hai.
>
> **Do implementation tracks ko mix mat karo:**
> - **Original track:** video/source project ko samajhne aur uska behavior reproduce karne ke liye.
> - **Improved track:** security aur reliability issues ko fix karne ke liye. Is track ke code changes ko original source ka hissa mat samajhna.
>
> Is project ko deploy karne se pehle Part T (safety checklist) padho. ZIP ke historical Terraform state backup mein database password ho sakta hai. Fresh build mein old state files copy mat karna.

---

# 1. Project ko pehle samjho

## 1.1 Project kya banata hai?

Is project mein AWS par teen layers banengi:

| Layer | Resources | Responsibility |
|---|---|---|
| Web tier | Application Load Balancer (ALB), public subnets | Internet se HTTP request receive karna aur application servers tak bhejna |
| Application tier | 2 private EC2 instances, Apache, PHP, phpMyAdmin | Web application serve karna |
| Database tier | Private Amazon RDS MySQL | Application ka database host karna |

Iske alawa VPC, 6 subnets, Internet Gateway, NAT Gateway, Elastic IP, route tables aur security groups create honge.

## 1.2 Request ka flow

```text
User Browser
    |
    | HTTP request (port 80)
    v
Internet-facing Application Load Balancer
    |
    +-------------------------+
    |                         |
    v                         v
Private App Subnet 1      Private App Subnet 2
    |                         |
    v                         v
App Server 1              App Server 2
Apache + PHP              Apache + PHP
    |                         |
    +------------+------------+
                 |
                 | MySQL (port 3306)
                 v
          Private RDS MySQL
```

- User ALB ke DNS name par request bhejta hai.
- ALB registered aur healthy application instance ko request forward karta hai.
- EC2 par Apache/PHP response banata hai.
- Database access ki zarurat hone par application RDS endpoint se MySQL port 3306 par connect karti hai.
- Response ALB ke through browser ko milta hai.

**Important:** Project ke current PHP `db-test.php` script mein RDS endpoint print hota hai; woh actual database query/connection test nahi karta. phpMyAdmin RDS endpoint ke saath configure hota hai.

## 1.3 Resources ka inventory

| Resource | Count | Purpose |
|---|---:|---|
| VPC | 1 | Project ka isolated network |
| Public subnets | 2 | ALB aur Jump Server; NAT Gateway bhi ek public subnet mein |
| Private application subnets | 2 | Dono application EC2 instances |
| Private database subnets | 2 | RDS subnet group |
| Internet Gateway | 1 | Public subnet ka internet route |
| Elastic IP | 1 | NAT Gateway ka static public IP |
| NAT Gateway | 1 | Private subnet se outbound internet access |
| Route tables | 3 | Public, application-private aur database-private routing |
| Security groups | 4 | Jump, ALB, App aur DB traffic rules |
| EC2 | 3 | 1 Jump Server + 2 application servers |
| Application Load Balancer | 1 | HTTP request distribution |
| Target group | 1 | App EC2 targets aur health checks |
| Listener | 1 | ALB par HTTP port 80 listener |
| RDS MySQL | 1 | Managed relational database |
| DB subnet group | 1 | RDS ke liye 2 DB subnets ka group |

## 1.4 Project ke Terraform modules

| Module | Kya banata hai? |
|---|---|
| `vpc` | VPC |
| `subnet` | 6 subnets |
| `igw` | Internet Gateway |
| `nat` | Elastic IP aur NAT Gateway |
| `route-table` | 3 route tables aur 6 subnet associations |
| `security-group` | Jump, ALB aur App security groups |
| `rds` | DB security group, DB subnet group aur MySQL RDS |
| `ec2` | Jump Server aur 2 App Servers; user-data scripts run karta hai |
| `alb` | Target group, 2 target attachments, ALB aur listener |

---

# 2. Tools aur prerequisites

Deployment se pehle ye cheezein ready honi chahiye:

1. AWS account with permission to create VPC, EC2, ELB, RDS, EIP, NAT Gateway and related resources.
2. Windows computer with VS Code.
3. Terraform CLI installed and available in terminal PATH.
4. AWS CLI installed.
5. AWS credentials configured locally. Recommended: `aws configure` ya AWS IAM Identity Center profile. Root account access keys use mat karo.
6. EC2 key pair named `projectkey` in AWS region `ap-south-1`, ya `terraform.tfvars` mein apne existing key pair ka exact naam do.
7. AWS region `ap-south-1` mein selected Ubuntu 24.04 AMI SSM parameter available hona chahiye.

Verify tools:

```powershell
terraform version
aws --version
aws sts get-caller-identity
```

`aws sts get-caller-identity` se confirm karo ki terminal kis AWS identity/account ke credentials use kar raha hai.

**Cost warning:** NAT Gateway, ALB, EC2 aur RDS bill generate kar sakte hain. Sirf practice ke liye deploy karo aur practical complete hote hi `terraform destroy` run karke AWS Console mein remaining resources verify karo. NAT Gateway hourly/data processing charges aur public IPv4 charges ho sakte hain. AWS pricing apne deployment ke waqt check karo.

---

# 3. Terraform ke basic concepts jo is project mein use honge

## 3.1 `resource`

`resource` block Terraform ko batata hai ki kaunsa infrastructure object create/manage karna hai.

Example: `resource "aws_vpc" "project_vpc"` AWS VPC resource define karta hai.

## 3.2 `variable`

Variable input value receive karta hai. Isse same module ko different values ke saath reuse kar sakte hain.

Example: `var.vpc_cidr` VPC CIDR variable ki value read karta hai.

## 3.3 `output`

Output resource/module se useful value bahar expose karta hai, jaise VPC ID, subnet ID, ALB DNS name ya RDS endpoint.

## 3.4 `module`

Module reusable Terraform configuration ka folder hota hai. Root configuration module ko `source` path se call karti hai aur input variables deti hai.

## 3.5 Module-to-module data flow

```text
resources/terraform.tfvars
          |
          v
resources/variables.tf
          |
          v
resources/main.tf  -- module input --> modules/<name>/variables.tf
                                          |
                                          v
                                    modules/<name>/main.tf
                                          |
                                          v
                                      AWS resource
                                          |
                                          v
                                    modules/<name>/outputs.tf
                                          |
                                          v
resources/main.tf reads module.<name>.<output>
```

Example:

```hcl
# Root module passes a value into the VPC module
vpc_cidr = var.vpc_cidr

# VPC module uses that input
cidr_block = var.vpc_cidr

# VPC module exports the created VPC ID
value = aws_vpc.project_vpc.id

# Root module can pass that ID into another module
vpc_id = module.vpc.vpc_id
```

## 3.6 `path.module`, `file()` and `templatefile()`

- `path.module` current module folder ka path deta hai.
- `file()` file ka content read karta hai. Is project mein Jump Server ka shell script EC2 user-data banaya gaya hai.
- `templatefile()` file read karne ke saath placeholders ko values se replace karta hai. App scripts mein `${db_endpoint}` placeholder RDS endpoint se replace hota hai.

## 3.7 Terraform commands

| Command | Kaam |
|---|---|
| `terraform init` | Provider download/initialize karta hai aur modules initialize karta hai |
| `terraform fmt -recursive` | Terraform files format karta hai |
| `terraform validate` | Configuration syntax/schema validation karta hai |
| `terraform plan` | Proposed create/update/delete actions dikhata hai; resources deploy nahi karta |
| `terraform apply` | Plan ke according AWS changes apply karta hai |
| `terraform output` | Root module outputs show karta hai |
| `terraform state list` | Terraform state mein tracked resources list karta hai |
| `terraform destroy` | Terraform-managed infrastructure delete karne ka plan banakar confirmation ke baad delete karta hai |

---

# 4. Project hum kis order mein banayenge?

Folders ek saath create nahi karne. Neeche diye order mein ek module complete karke agle module par jaana hai.

| Build order | Folder/files | Kyun is point par? |
|---:|---|---|
| 1 | Root folder | Project workspace |
| 2 | `modules/vpc` | Baaki networking resources ko VPC chahiye |
| 3 | `modules/subnet` | VPC ke andar 6 subnet create honge |
| 4 | `modules/igw` | Public route ko Internet Gateway chahiye |
| 5 | `modules/nat` | Private subnet outbound internet route ke liye |
| 6 | `modules/route-table` | VPC, subnets, IGW aur NAT IDs ab available honge |
| 7 | `modules/security-group` | EC2 aur ALB ke network access rules |
| 8 | `modules/rds` | DB subnet IDs aur App SG ID use honge |
| 9 | `modules/ec2` | App servers ko subnet, SG aur RDS endpoint chahiye |
| 10 | `modules/alb` | ALB ko public subnet, ALB SG aur App EC2 IDs chahiye |
| 11 | `resources` | Root module sab modules ko connect karega |
| 12 | Deploy/test | Complete configuration apply hogi |

Terraform actual create order dependency graph se decide karta hai. `main.tf` mein module blocks ka order akela execution order decide nahi karta.

---

# PART A — Project ko blank folder se start karna

# 5. Step 1 — Root project folder create karo

VS Code open karo. Terminal → New Terminal.

```powershell
mkdir TerraformProject
cd TerraformProject
code .
```

**Kyun?** `TerraformProject` hamara root working folder hai. Is project ki saari files isi ke andar rahengi.

Expected structure:

```text
TerraformProject/
```

Abhi aur folders create mat karo. Har module ki zarurat aane par uska folder banayenge.

---

# PART B — VPC module

# 6. Step 2 — `modules/vpc` folder banao

Terminal:

```powershell
mkdir modules
mkdir modules/vpc
```

**Kyun?** `modules` reusable modules ka parent folder hai. `vpc` folder mein VPC se related configuration rahegi.

Ab `modules/vpc/main.tf` file create karo.

## 6.1 `modules/vpc/main.tf`

**Kyun?** Ye file actual AWS VPC resource define karti hai.

Code paste karo:

```hcl
resource "aws_vpc" "project_vpc" {
  cidr_block = var.vpc_cidr

  tags = {
    name = var.vpc_name
  }
}
```

Samjho:

- `resource` batata hai ki Terraform resource manage/create karega.
- `aws_vpc` AWS provider ka VPC resource type hai.
- `project_vpc` Terraform configuration ke andar resource ka local label hai. AWS VPC ka actual ID nahi.
- `cidr_block` VPC ki IP range set karta hai.
- `var.vpc_cidr` value module input variable se aayegi.
- `tags` resource par metadata add karta hai. Original project mein key `name` lowercase hai; AWS Console ke Name column ke liye aam taur par `Name` capitalization use hoti hai. Neeche improvement note dekho.

## 6.2 `modules/vpc/variables.tf`

Ab isi folder mein `variables.tf` create karo.

**Kyun?** `main.tf` mein `var.vpc_cidr` aur `var.vpc_name` use hue hain. In variables ko declare karna zaroori hai.

```hcl
variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block of the VPC"
  type        = string
}
```

Samjho:

- `variable "vpc_name"` input variable declare karta hai.
- `description` variable ka purpose batata hai.
- `type = string` batata hai ki input text/string hona chahiye.
- Root module baad mein `vpc_name` aur `vpc_cidr` ki values pass karega.

## 6.3 `modules/vpc/outputs.tf`

Ab `outputs.tf` create karo.

**Kyun?** VPC create hone ke baad uski ID subnet module ko chahiye. Output VPC ID ko module ke bahar available karta hai.

```hcl
output "vpc_id" {
  description = "Id of the VPC"
  value       = aws_vpc.project_vpc.id
}
```

Samjho:

- `output "vpc_id"` output ka naam hai.
- `aws_vpc.project_vpc.id` created VPC ka ID read karta hai.
- Root module isko `module.vpc.vpc_id` se read kar sakta hai.

VPC module complete structure:

```text
modules/
└── vpc/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

---

# PART C — Subnet module

# 7. Step 3 — `modules/subnet` folder banao

```powershell
mkdir modules/subnet
```

**Kyun?** VPC ke andar alag purpose ke 6 subnets create karne hain. Unka code ek reusable subnet module mein rakhenge.

## 7.1 `modules/subnet/variables.tf`

Pehle `variables.tf` banao. `main.tf` ko input chahiye: VPC ID, subnet name, CIDR aur Availability Zone.

```hcl
variable "vpc_id" {
  description = "Id of the VPC"
  type        = string
}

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
  description = "Name of application private subnet 1"
  type        = string
}
variable "app_pvt_sub1_cidr" {
  description = "CIDR of application private subnet 1"
  type        = string
}
variable "app_pvt_sub1_az" {
  description = "Availability Zone of application private subnet 1"
  type        = string
}

variable "app_pvt_sub2_name" {
  description = "Name of application private subnet 2"
  type        = string
}
variable "app_pvt_sub2_cidr" {
  description = "CIDR of application private subnet 2"
  type        = string
}
variable "app_pvt_sub2_az" {
  description = "Availability Zone of application private subnet 2"
  type        = string
}

variable "db_pvt_sub1_name" {
  description = "Name of database private subnet 1"
  type        = string
}
variable "db_pvt_sub1_cidr" {
  description = "CIDR of database private subnet 1"
  type        = string
}
variable "db_pvt_sub1_az" {
  description = "Availability Zone of database private subnet 1"
  type        = string
}

variable "db_pvt_sub2_name" {
  description = "Name of database private subnet 2"
  type        = string
}
variable "db_pvt_sub2_cidr" {
  description = "CIDR of database private subnet 2"
  type        = string
}
variable "db_pvt_sub2_az" {
  description = "Availability Zone of database private subnet 2"
  type        = string
}
```

**Samjho:** Har subnet ke liye 3 values chahiye: name, CIDR aur AZ. `vpc_id` batata hai subnet kis VPC ke andar banega. Isliye module mein 1 VPC ID + 18 subnet-related input variables hain.

## 7.2 `modules/subnet/main.tf`

Ab `main.tf` banao. Ye 6 subnet resources create karega.

```hcl
resource "aws_subnet" "web_pub_sub1" {
  vpc_id            = var.vpc_id
  cidr_block        = var.web_pub_sub1_cidr
  availability_zone = var.web_pub_sub1_az

  tags = {
    Name = var.web_pub_sub1_name
  }
}

resource "aws_subnet" "web_pub_sub2" {
  vpc_id            = var.vpc_id
  cidr_block        = var.web_pub_sub2_cidr
  availability_zone = var.web_pub_sub2_az

  tags = {
    Name = var.web_pub_sub2_name
  }
}

resource "aws_subnet" "app_pvt_sub1" {
  vpc_id            = var.vpc_id
  cidr_block        = var.app_pvt_sub1_cidr
  availability_zone = var.app_pvt_sub1_az

  tags = {
    Name = var.app_pvt_sub1_name
  }
}

resource "aws_subnet" "app_pvt_sub2" {
  vpc_id            = var.vpc_id
  cidr_block        = var.app_pvt_sub2_cidr
  availability_zone = var.app_pvt_sub2_az

  tags = {
    Name = var.app_pvt_sub2_name
  }
}

resource "aws_subnet" "db_pvt_sub1" {
  vpc_id            = var.vpc_id
  cidr_block        = var.db_pvt_sub1_cidr
  availability_zone = var.db_pvt_sub1_az

  tags = {
    Name = var.db_pvt_sub1_name
  }
}

resource "aws_subnet" "db_pvt_sub2" {
  vpc_id            = var.vpc_id
  cidr_block        = var.db_pvt_sub2_cidr
  availability_zone = var.db_pvt_sub2_az

  tags = {
    Name = var.db_pvt_sub2_name
  }
}
```

Samjho:

- `aws_subnet` AWS subnet resource hai.
- `vpc_id` har subnet ko VPC se attach karta hai.
- `cidr_block` subnet ki IP range set karta hai.
- `availability_zone` subnet ko selected AZ mein place karta hai.
- `Name` tag AWS Console mein subnet ko identify karne mein help karta hai.
- Public/private behavior sirf naam se decide nahi hota. Is project mein route table association aur public IP settings milkar intended network behavior banate hain. `map_public_ip_on_launch` explicitly set nahi kiya gaya.

## 7.3 `modules/subnet/outputs.tf`

Ab `outputs.tf` banao. Aage route tables, EC2, ALB aur RDS ko subnet IDs chahiye hongi.

```hcl
output "web_pub_sub1_id" {
  description = "Id of public subnet 1"
  value       = aws_subnet.web_pub_sub1.id
}

output "web_pub_sub2_id" {
  description = "Id of public subnet 2"
  value       = aws_subnet.web_pub_sub2.id
}

output "app_pvt_sub1_id" {
  description = "Id of app private subnet 1"
  value       = aws_subnet.app_pvt_sub1.id
}

output "app_pvt_sub2_id" {
  description = "Id of app private subnet 2"
  value       = aws_subnet.app_pvt_sub2.id
}

output "db_pvt_sub1_id" {
  description = "Id of DB private subnet 1"
  value       = aws_subnet.db_pvt_sub1.id
}

output "db_pvt_sub2_id" {
  description = "Id of DB private subnet 2"
  value       = aws_subnet.db_pvt_sub2.id
}
```

Subnet module structure:

```text
modules/subnet/
├── main.tf
├── variables.tf
└── outputs.tf
```

---

# PART D — Internet Gateway module

# 8. Step 4 — `modules/igw` folder banao

```powershell
mkdir modules/igw
```

**Kyun?** Public subnet ke route table ko internet tak route dene ke liye VPC ke saath Internet Gateway attach karna hai.

## 8.1 `modules/igw/variables.tf`

```hcl
variable "vpc_id" {
  description = "Id of the VPC"
  type        = string
}

variable "igw_name" {
  description = "Name of the Internet Gateway"
  type        = string
}
```

`vpc_id` batata hai IGW kis VPC ke saath attach hoga. `igw_name` tag value deta hai.

## 8.2 `modules/igw/main.tf`

```hcl
resource "aws_internet_gateway" "internet_gateway" {
  vpc_id = var.vpc_id

  tags = {
    Name = var.igw_name
  }
}
```

`aws_internet_gateway` IGW resource create karta hai. `vpc_id` se usko project VPC ke saath attach kiya jata hai.

## 8.3 `modules/igw/outputs.tf`

```hcl
output "igw_id" {
  description = "Id of the Internet Gateway"
  value       = aws_internet_gateway.internet_gateway.id
}
```

Route-table module ko IGW ID chahiye hogi, isliye output expose kiya.

---

# PART E — NAT Gateway module

# 9. Step 5 — `modules/nat` folder banao

```powershell
mkdir modules/nat
```

**Kyun?** Private app instances ko package installation/update ke liye outbound internet access chahiye. Private subnet ko direct internet-facing nahi banate; NAT Gateway use hota hai.

## 9.1 `modules/nat/variable.tf`

Original project mein filename `variable.tf` singular hai. Terraform `.tf` extension wali files load karta hai, isliye ye valid hai. Clean naming ke liye `variables.tf` bhi rakh sakte ho, lekin dono same variable declarations ke duplicate copies mat banana.

```hcl
variable "public_subnet_id" {
  description = "Id of the public subnet where NAT Gateway will be created"
  type        = string
}

variable "nat_name" {
  description = "Name of NAT Gateway"
  type        = string
}
```

NAT Gateway public subnet mein create hoga, isliye public subnet ID input chahiye.

## 9.2 `modules/nat/main.tf`

```hcl
resource "aws_eip" "nat" {
  domain = "vpc"

  tags = {
    Name = "${var.nat_name}-eip"
  }
}

resource "aws_nat_gateway" "nat_gateway" {
  allocation_id = aws_eip.nat.id
  subnet_id     = var.public_subnet_id

  tags = {
    Name = var.nat_name
  }

  depends_on = [aws_eip.nat]
}
```

Samjho:

- `aws_eip` NAT Gateway ko assign karne ke liye Elastic IP allocate karta hai.
- `domain = "vpc"` VPC use case ke liye EIP allocate karta hai.
- `aws_nat_gateway` NAT Gateway create karta hai.
- `allocation_id` allocated EIP ka allocation ID use karta hai.
- `subnet_id` NAT ko public subnet mein place karta hai.
- `depends_on` explicit dependency declare karta hai. Yahan NAT Gateway ko EIP resource par dependent bataya gaya hai; `allocation_id` reference se bhi dependency infer hoti hai, isliye explicit line redundant ho sakti hai.

## 9.3 `modules/nat/outputs.tf`

```hcl
output "nat_gateway_id" {
  description = "Id of the NAT Gateway"
  value       = aws_nat_gateway.nat_gateway.id
}

output "nat_eip_id" {
  description = "Allocation ID of the NAT Gateway Elastic IP"
  value       = aws_eip.nat.id
}
```

Route table ko NAT Gateway ID chahiye. EIP output bhi expose kiya gaya hai.

---

# PART F — Route Table module

# 10. Step 6 — `modules/route-table` folder banao

```powershell
mkdir modules/route-table
```

**Kyun?** Subnets create hone ke baad unke traffic ka destination decide karna hai. Route tables define karengi ki internet-bound traffic IGW ya NAT Gateway se jayega.

## 10.1 `modules/route-table/variable.tf`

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

**Kyun itne inputs?** Route table ko VPC ID, 6 subnet IDs, IGW ID aur NAT Gateway ID chahiye. Ye values pehle ke modules se aayengi.

## 10.2 `modules/route-table/maint.tf`

Original source filename `maint.tf` hai. Terraform ise bhi load karta hai. File ko `main.tf` rename karna optional cleanup hai; content same rahega. Is file mein 3 route tables aur 6 associations hain.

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
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = var.nat_gateway_id
  }

  tags = {
    Name = "route-app"
  }
}

resource "aws_route_table" "db" {
  vpc_id = var.vpc_id

  route {
    cidr_block     = "0.0.0.0/0"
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

Samjho:

- `aws_route_table` route table create karta hai.
- `0.0.0.0/0` default route hai: baaki destinations ke liye route.
- Public route table mein `gateway_id = var.igw_id` traffic IGW ki taraf bhejta hai.
- App aur DB route tables mein `nat_gateway_id` outbound traffic NAT Gateway ki taraf bhejta hai.
- `aws_route_table_association` subnet ko route table se associate karta hai.

**Architecture note:** Original code DB private subnets ko bhi NAT route deta hai. Database ko aam taur par inbound public internet ki zarurat nahi hoti. Is route ki actual need evaluate karni chahiye; RDS ke liye outbound NAT default route generally required nahi hota. Hum original behavior ko identify kar rahe hain, blindly recommend nahi kar rahe.

## 10.3 `modules/route-table/output.tf`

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

Ye route table IDs expose karta hai. Current root configuration in outputs ko consume nahi karti, lekin module outputs available hain.

---

# PART G — Security Group module

# 11. Step 7 — `modules/security-group` folder banao

```powershell
mkdir modules/security-group
```

**Kyun?** Security Groups stateful virtual firewalls hain. Ye define karte hain ki kis source se kaunsa inbound traffic allowed hai aur resources se outbound traffic kahan ja sakta hai.

## 11.1 `modules/security-group/variables.tf`

```hcl
variable "vpc_id" {
  description = "Id of the VPC"
  type        = string
}
```

Is module ko security groups create karne ke liye VPC ID chahiye.

## 11.2 `modules/security-group/main.tf`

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

Samjho:

- `aws_security_group` ek SG create karta hai.
- `ingress` inbound rules hain.
- `egress` outbound rules hain.
- `from_port` aur `to_port` allowed port range set karte hain.
- `protocol = "tcp"` TCP traffic allow karta hai.
- `protocol = "-1"` all protocols represent karta hai.
- `cidr_blocks = ["0.0.0.0/0"]` IPv4 internet ke kisi bhi source ko match karta hai.
- `security_groups = [aws_security_group.alb.id]` ALB SG se aane wala traffic allow karta hai.

**Security warning:** Original code Jump Server aur App Server dono par SSH port 22 ko `0.0.0.0/0` se allow karta hai. Ye production-safe setting nahi hai. SSH ko apne trusted public IP `/32` tak restrict karo. App Server SSH ko ideally sirf Jump Server SG se allow karo. Jump Server ka HTTP ingress bhi zarurat na ho to remove karo. Ye changes deployment se pehle karna strongly recommended hai.

App SG ka ALB ingress all protocols/all ports allow karta hai. Minimum required application port (is project mein HTTP 80) tak restrict karna better hai.

## 11.3 `modules/security-group/outputs.tf`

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

EC2 module ko Jump aur App SG IDs chahiye; ALB module ko ALB SG ID chahiye. Outputs ye IDs root module ko dete hain.

---

# PART H — RDS module

# 12. Step 8 — `modules/rds` folder banao

```powershell
mkdir modules/rds
```

**Kyun?** Database tier ko alag module mein rakhenge. Is module mein DB Security Group, DB subnet group aur RDS MySQL instance create hoga.

## 12.1 `modules/rds/variables.tf`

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

Samjho:

- Database identifier RDS instance ka AWS identifier hai.
- `db_name` initial database name hai.
- `db_username` master username hai.
- `db_password` sensitive variable hai. `sensitive = true` CLI output ko mask karne mein help karta hai; iska matlab state file se secret automatically encrypt/remove ho gaya, aisa nahi hai.
- Dono DB subnet IDs DB subnet group ke liye hain.
- `app_sg_id` DB SG mein MySQL inbound ko application SG se allow karne ke liye hai.

## 12.2 `modules/rds/main.tf`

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

Samjho:

- Pehla resource DB security group create karta hai.
- Inbound TCP 3306 sirf App Security Group se allow hota hai.
- `aws_db_subnet_group` RDS ko do DB private subnet IDs deta hai. RDS subnet group ke liye multiple AZs mein subnets dena important hai.
- `aws_db_instance` MySQL RDS create karta hai.
- `instance_class` DB compute class hai.
- `allocated_storage` initial storage GB mein hai.
- `db_subnet_group_name` RDS ko subnet group se attach karta hai.
- `vpc_security_group_ids` DB SG attach karta hai.
- `publicly_accessible = false` database ko public endpoint access ke liye expose nahi karta.
- `skip_final_snapshot = true` destroy/delete par final snapshot skip karta hai. Production mein data loss risk ke karan final snapshot strategy configure karo.

## 12.3 `modules/rds/outputs.tf`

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

`db_endpoint` application server scripts mein phpMyAdmin config ke liye root module ko chahiye. `db_port` aur SG ID final output ke liye available hain.

---

# PART I — EC2 module and user-data

# 13. Step 9 — `modules/ec2` folder banao

```powershell
mkdir modules/ec2
mkdir modules/ec2/user-data
```

**Kyun?** Is module mein 3 EC2 instances define honge: Jump Server, App Server 1 aur App Server 2. `user-data` folder mein instance launch par automatically run hone wale shell scripts rahenge.

## 13.1 `modules/ec2/variables.tf`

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

EC2 module ko AMI, instance type, key pair, subnet IDs, security group IDs aur RDS endpoint chahiye. Root module ye inputs pass karega.

## 13.2 `modules/ec2/user-data/bastion.sh`

```bash
#!/bin/bash

set -e

apt-get update -y
apt-get install -y openssh-client
```

Samjho:

- `#!/bin/bash` script ko Bash shell se run karne ke liye hai.
- `set -e` command fail hone par script ko stop karta hai.
- `apt-get update -y` Ubuntu package index update karta hai.
- `apt-get install -y openssh-client` SSH client install karta hai.

## 13.3 `modules/ec2/user-data/app-server1.sh`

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

Samjho:

- `DEBIAN_FRONTEND=noninteractive` package installation ko interactive prompts ke bina chalane mein help karta hai.
- `debconf-set-selections` phpMyAdmin installation ke prompts ke answers set karta hai.
- `apt-get install` Apache, PHP, PHP-FPM, MySQL PHP extension aur phpMyAdmin install karta hai.
- `a2enmod` Apache modules enable karta hai.
- `a2enconf` PHP-FPM Apache configuration enable karta hai.
- `systemctl enable` services ko boot par start hone ke liye enable karta hai.
- `systemctl start/restart` services start/restart karta hai.
- `rm -f` default Apache index page remove karta hai.
- `cat > index.php` PHP response page create karta hai.
- `chown` web files ka owner Apache web-server user ko set karta hai.
- `db-test.php` page par application server label aur RDS endpoint print karta hai. Ye actual MySQL connection query nahi chalata.
- phpMyAdmin config mein `${db_endpoint}` template se actual RDS endpoint replace hoga.

**Version note:** Script `php8.3-fpm` configuration enable karti hai. Ubuntu AMI ke current package repositories mein PHP version verify karna. Agar version alag hai to `a2enconf php8.3-fpm` fail ho sakta hai; installed PHP-FPM version ke hisaab se config name adjust karna hoga.

**Security note:** Original script mein phpMyAdmin `blowfish_secret` hard-coded hai. Real use mein strong random secret use karo. Database password script mein embed nahi hai; phpMyAdmin cookie authentication ke through login credentials prompt karta hai.

## 13.4 `modules/ec2/user-data/app-server2.sh`

App Server 2 ka script App Server 1 jaisa hai, sirf displayed server label `PHP server 2` aur `Application Server 2` hai.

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

## 13.5 `modules/ec2/main.tf`

Ab EC2 resources define karo. `main.tf` create karo.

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

Samjho:

- `aws_instance` EC2 instance create karta hai.
- Jump Server public subnet mein hai aur public IP associate karta hai.
- App servers private app subnets mein hain; unke liye public IP explicitly enable nahi kiya.
- `vpc_security_group_ids` instance ke saath SG attach karta hai.
- `file()` Jump Server ka shell script read karta hai.
- `templatefile()` app server shell script read karke `db_endpoint` placeholder ko actual RDS endpoint se replace karta hai.
- `path.module` current EC2 module folder ka path deta hai.

**Dependency:** App EC2 user-data ko RDS endpoint chahiye. Root module RDS output ko EC2 module input mein pass karega. Isliye Terraform dependency graph RDS endpoint available hone ke baad App EC2 create/configure karega.

## 13.6 `modules/ec2/outputs.tf`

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

ALB module ko App Server IDs chahiye. Root output mein Jump Server public IP bhi show karna hai.

---

# PART J — Application Load Balancer module

# 14. Step 10 — `modules/alb` folder banao

```powershell
mkdir modules/alb
```

**Kyun?** Dono App EC2 instances ko target group mein register karna hai. Internet-facing ALB dono public subnets mein deploy hoga aur HTTP request forward karega.

## 14.1 `modules/alb/variables.tf`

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

ALB ko VPC, 2 public subnet IDs, ALB SG ID aur 2 App EC2 IDs chahiye.

## 14.2 `modules/alb/main.tf`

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

Samjho:

- `aws_lb_target_group` target group create karta hai.
- Port 80/HTTP app server traffic ke liye set hai.
- `target_type = "instance"` ka matlab EC2 instance IDs register honge.
- Health check `/` path par HTTP request bhejta hai.
- Stickiness `lb_cookie` ALB-generated cookie based session stickiness enable karta hai.
- `aws_lb_target_group_attachment` dono EC2 IDs ko target group mein register karta hai.
- `aws_lb` Application Load Balancer create karta hai.
- `internal = false` internet-facing ALB indicate karta hai.
- `subnets` mein dono public subnets diye gaye hain.
- `aws_lb_listener` port 80 par request listen karta hai aur target group ko forward karta hai.

## 14.3 `modules/alb/outputs.tf`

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

ALB DNS name browser testing ke liye important output hai.

---

# PART K — Root configuration (`resources`)

# 15. Step 11 — `resources` folder banao

Project ke saare reusable modules create hone ke baad root configuration banayenge.

```powershell
mkdir resources
```

**Kyun?** `resources` folder root module hoga. Ye sab modules call karega, values pass karega aur final outputs expose karega. Terraform commands isi folder se run karenge.

## 15.1 `resources/providers.tf`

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

Samjho:

- `terraform` block required provider define karta hai.
- `source` official HashiCorp AWS provider address hai.
- `version = "~> 6.0"` compatible AWS provider 6.x version selection constrain karta hai.
- `provider "aws"` provider configuration hai.
- `region` AWS resources create hone wali region set karta hai.

## 15.2 `resources/variables.tf`

Root module ke variables declare karo. In variables ki actual values `terraform.tfvars` mein di jayengi.

```hcl
variable "vpc_name" {
  description = "Name of the project VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block of the project VPC"
  type        = string
}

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

variable "igw_name" {
  description = "Name of the Internet Gateway"
  type        = string
}

variable "nat_name" {
  description = "Name of NAT Gateway"
  type        = string
}

variable "ami_id" {
  description = "Ubuntu AMI ID or supported SSM AMI reference"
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

variable "db_identifier" {
  description = "RDS database identifier"
  type        = string
}

variable "db_name" {
  description = "Application database name"
  type        = string
}

variable "db_username" {
  description = "RDS master username"
  type        = string
}

variable "db_password" {
  description = "RDS master password"
  type        = string
  sensitive   = true
}
```

**Kyun?** Root `main.tf` mein hum `var.<name>` references use karenge. Har referenced input root module mein declare hona chahiye. `db_password` sensitive mark hai, lekin password ko secure supply karna phir bhi zaroori hai.

## 15.3 `resources/terraform.tfvars`

Ye file variable values provide karti hai. Is file ko create karo:

```hcl
vpc_name = "awsProject-vpc"
vpc_cidr = "20.0.0.0/20"

web_pub_sub1_name = "web-pub-sub1"
web_pub_sub1_cidr = "20.0.1.0/24"
web_pub_sub1_az   = "ap-south-1a"

web_pub_sub2_name = "web-pub-sub2"
web_pub_sub2_cidr = "20.0.2.0/24"
web_pub_sub2_az   = "ap-south-1b"

app_pvt_sub1_name = "app-pvt-sub1"
app_pvt_sub1_cidr = "20.0.3.0/24"
app_pvt_sub1_az   = "ap-south-1a"

app_pvt_sub2_name = "app-pvt-sub2"
app_pvt_sub2_cidr = "20.0.4.0/24"
app_pvt_sub2_az   = "ap-south-1b"

db_pvt_sub1_name = "db-pvt-sub1"
db_pvt_sub1_cidr = "20.0.5.0/24"
db_pvt_sub1_az   = "ap-south-1a"

db_pvt_sub2_name = "db-pvt-sub2"
db_pvt_sub2_cidr = "20.0.6.0/24"
db_pvt_sub2_az   = "ap-south-1b"

igw_name = "my-igw"
nat_name = "my-nat"

ami_id        = "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
key_name      = "projectkey"
instance_type = "t3.micro"

db_identifier = "mydb-project"
db_name       = "projectdb"
db_username   = "admin"
```

Samjho:

- VPC CIDR `20.0.0.0/20` hai.
- Har subnet ka CIDR us VPC range ke andar non-overlapping range hai.
- `ap-south-1a` aur `ap-south-1b` do AZ values hain. AWS account mapping ke karan AZ letters accounts ke beech physical zone mapping mein different ho sakte hain.
- AMI value Canonical Ubuntu 24.04 SSM public parameter reference hai; deployment ke waqt region mein parameter resolve hona chahiye.
- `key_name` AWS EC2 Key Pair ka exact name hona chahiye. Terraform key pair create nahi karta; pehle AWS mein create/select karo.
- Original ZIP mein `instance_type = "t3.micro"` hai. README ke kuch earlier notes mein t2.micro mention tha; actual `.tfvars` value t3.micro hai.
- Password is file mein intentionally nahi diya gaya. Isko secure environment variable se provide karenge.

## 15.4 `resources/main.tf`

Ye root module ka central file hai. Isme modules call honge aur module outputs next modules ko inputs ke roop mein milenge.

```hcl
module "vpc" {
  source = "../modules/vpc"

  vpc_name = var.vpc_name
  vpc_cidr = var.vpc_cidr
}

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

module "igw" {
  source = "../modules/igw"

  vpc_id   = module.vpc.vpc_id
  igw_name = var.igw_name
}

module "nat" {
  source = "../modules/nat"

  public_subnet_id = module.subnet.web_pub_sub1_id
  nat_name         = var.nat_name
}

module "route_table" {
  source = "../modules/route-table"

  vpc_id = module.vpc.vpc_id

  web_subnet_1_id = module.subnet.web_pub_sub1_id
  web_subnet_2_id = module.subnet.web_pub_sub2_id

  app_subnet_1_id = module.subnet.app_pvt_sub1_id
  app_subnet_2_id = module.subnet.app_pvt_sub2_id

  db_subnet_1_id = module.subnet.db_pvt_sub1_id
  db_subnet_2_id = module.subnet.db_pvt_sub2_id

  igw_id         = module.igw.igw_id
  nat_gateway_id = module.nat.nat_gateway_id
}

module "security_group" {
  source = "../modules/security-group"

  vpc_id = module.vpc.vpc_id
}

module "rds" {
  source = "../modules/rds"

  db_identifier = var.db_identifier
  db_name       = var.db_name
  db_username   = var.db_username
  db_password   = var.db_password

  vpc_id = module.vpc.vpc_id

  db_subnet_1_id = module.subnet.db_pvt_sub1_id
  db_subnet_2_id = module.subnet.db_pvt_sub2_id

  app_sg_id = module.security_group.app_sg_id
}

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

Samjho module connections:

1. `vpc` module VPC ID output deta hai.
2. `subnet` module ko VPC ID milti hai; woh 6 subnet IDs output karta hai.
3. `igw` module VPC ID leta hai aur IGW ID output karta hai.
4. `nat` module public subnet ID leta hai aur NAT Gateway ID output karta hai.
5. `route_table` module VPC, subnet, IGW aur NAT IDs leta hai aur associations banata hai.
6. `security_group` module VPC ID leta hai aur Jump, ALB, App SG IDs output karta hai.
7. `rds` module DB subnet IDs + App SG ID leta hai aur RDS endpoint output karta hai.
8. `ec2` module subnet IDs + SG IDs + RDS endpoint leta hai aur EC2 IDs output karta hai.
9. `alb` module public subnet IDs + ALB SG ID + App EC2 IDs leta hai aur ALB DNS output karta hai.

**Note:** Terraform graph references se dependency infer karta hai. RDS App SG par depend karta hai; EC2 RDS endpoint par depend karta hai; ALB App EC2 IDs par depend karta hai. Root file mein block order ko manual execution sequence mat samajhna.

## 15.5 `resources/outputs.tf`

```hcl
output "vpc_id" {
  description = "ID of the project VPC"
  value       = module.vpc.vpc_id
}

output "jump_server_id" {
  description = "ID of the jump server"
  value       = module.ec2.jump_server_id
}

output "jump_server_public_ip" {
  description = "Public IP address of the jump server"
  value       = module.ec2.jump_server_public_ip
}

output "app_server1_id" {
  description = "ID of application server 1"
  value       = module.ec2.app_server1_id
}

output "app_server2_id" {
  description = "ID of application server 2"
  value       = module.ec2.app_server2_id
}

output "alb_dns_name" {
  description = "DNS name of the Application Load Balancer"
  value       = module.alb.alb_dns_name
}

output "target_group_arn" {
  description = "ARN of the application target group"
  value       = module.alb.target_group_arn
}

output "db_endpoint" {
  description = "Endpoint of the RDS database"
  value       = module.rds.db_endpoint
}

output "db_port" {
  description = "Port of the RDS database"
  value       = module.rds.db_port
}

output "db_security_group_id" {
  description = "ID of the database security group"
  value       = module.rds.db_security_group_id
}
```

Ye outputs root level par module outputs ko expose karte hain. Deployment ke baad `terraform output` se in values ko read kar sakte ho.

---

# PART L — Final folder structure

# 16. Step 12 — Final structure verify karo

Saare folders/files banne ke baad structure approximately ye hona chahiye:

```text
TerraformProject/
│
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── subnet/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── igw/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── nat/
│   │   ├── main.tf
│   │   ├── variable.tf
│   │   └── outputs.tf
│   │
│   ├── route-table/
│   │   ├── maint.tf
│   │   ├── variable.tf
│   │   └── output.tf
│   │
│   ├── security-group/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── rds/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── ec2/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── user-data/
│   │       ├── bastion.sh
│   │       ├── app-server1.sh
│   │       └── app-server2.sh
│   │
│   └── alb/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── resources/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── terraform.tfvars
│
├── .gitignore
└── README.md
```

Original ZIP mein kuch Terraform files singular/alternate names se hain: `nat/variable.tf`, `route-table/maint.tf`, `route-table/variable.tf`, `route-table/output.tf`. Terraform in files ko load karta hai kyunki sab `.tf` extension se end hoti hain. Consistent naming ke liye rename karna ho to references unaffected rahenge, bas duplicate files create mat karna.

---

# PART M — Password, Git ignore and Terraform initialization

# 17. Step 13 — RDS password securely supply karo

Password ko `terraform.tfvars` ya Git repository mein commit mat karo.

PowerShell terminal mein `resources` folder mein jaakar:

```powershell
$env:TF_VAR_db_password = "Use-A-Strong-Unique-Password-Here"
```

**Kyun?** Terraform `TF_VAR_db_password` environment variable ko root input variable `db_password` se map karta hai. Actual password ko apne secure password manager se generate/store karo. Example placeholder ko literal password ke roop mein use mat karna.

PowerShell session close hone par environment variable generally session ke saath khatam ho jata hai. Naye terminal mein dobara set karna hoga.

**Security limitation:** Sensitive mark karne ke bawajood Terraform state mein RDS password stored ho sakta hai. State file ko secret treat karo, local machine par secure rakho, remote state use karte waqt encryption/access control/locking configure karo. State ko Git mein kabhi commit mat karo.

# 18. Step 14 — `.gitignore` create karo

Project root `TerraformProject/.gitignore` mein:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
crash.log
crash.*.log
*.tfvars
!example.tfvars
```

**Kyun?** `.terraform` downloaded provider/module working data hai. State files infrastructure mapping aur sensitive values rakh sakti hain. Plan files mein sensitive values ho sakti hain. Real `terraform.tfvars` mein secrets ho sakte hain. Inhe Git mein commit nahi karna.

Provider lock file `.terraform.lock.hcl` ko generally Git mein commit karna recommended hai, kyunki ye provider selections/checksums lock karti hai.

# 19. Step 15 — Terraform initialize karo

Terminal mein root project se resources folder mein jao:

```powershell
cd resources
```

Initialize:

```powershell
terraform init
```

**Kyun?** Terraform AWS provider download/initialize karega, module sources load karega aur working directory ready karega. First initialization ke baad `.terraform` directory aur `.terraform.lock.hcl` file aa sakti hai.

# 20. Step 16 — Format aur validate

Project files format karo:

```powershell
terraform fmt -recursive ..
```

Current root configuration validate karo:

```powershell
terraform validate
```

**Kyun?** `fmt` Terraform files ko consistent format deta hai. `validate` syntax aur internal configuration consistency check karta hai. Ye AWS resources deploy nahi karta aur har AWS runtime/pricing/permission issue ko catch nahi karta.

# 21. Step 17 — Plan review karo

Password environment variable set hone ke baad:

```powershell
terraform plan
```

Plan ko carefully review karo:

- Kya expected VPC aur 6 subnets hain?
- Kya IGW, EIP, NAT aur 3 route tables expected hain?
- Kya 4 SGs (Jump, ALB, App, DB) expected hain?
- Kya 3 EC2 instances expected hain?
- Kya ALB, target group, attachments aur listener hain?
- Kya RDS MySQL aur DB subnet group hain?
- Kya koi unexpected destroy/replace action dikh raha hai?

Plan mein unexpected replacement ya deletion ho to apply mat karo. Pehle reason samjho.

# 22. Step 18 — Infrastructure deploy karo

```powershell
terraform apply
```

Terraform proposed plan show karega aur confirmation maangega. Carefully review karne ke baad hi `yes` type karo.

**Important cost note:** NAT Gateway, ALB aur RDS create hone mein kuch minutes lag sakte hain. Terraform apply complete hone ka matlab ye nahi ki EC2 user-data installation aur ALB target health checks bhi complete ho gaye. Verification separately karni hogi.

---

# PART N — Deployment verification

# 23. Step 19 — Terraform outputs check karo

```powershell
terraform output
```

Specific output:

```powershell
terraform output alb_dns_name
terraform output jump_server_public_ip
terraform output db_endpoint
```

ALB DNS browser mein open karo:

```text
http://<alb_dns_name>
```

Expected application response in repeated requests may show:

```text
PHP server 1
```

ya

```text
PHP server 2
```

Cookie stickiness enabled hai, isliye same browser session mein server response same reh sakta hai.

# 24. Step 20 — Target Group health verify karo

AWS Console → EC2 → Target Groups → `app-tg` → Targets.

Dono App EC2 targets `Healthy` hone chahiye.

Agar unhealthy hain:

1. App EC2 instance state `Running` verify karo.
2. App EC2 correct private subnet aur App SG mein hai ya nahi check karo.
3. ALB SG inbound HTTP 80 from internet allow karta hai ya nahi check karo.
4. App SG inbound traffic ALB SG se port 80 allow karta hai ya nahi check karo.
5. EC2 user-data/cloud-init logs check karo.
6. App server par Apache service status check karo.
7. Health check path `/` aur application response verify karo.

Ubuntu EC2 user-data logs (instance access ke through):

```bash
sudo cloud-init status --long
sudo tail -n 100 /var/log/cloud-init-output.log
sudo systemctl status apache2
sudo systemctl status php8.3-fpm
```

PHP-FPM service name installed version ke according different ho sakta hai.

# 25. Step 21 — phpMyAdmin verify karo

Browser:

```text
http://<alb_dns_name>/phpmyadmin
```

phpMyAdmin page load hona chahiye. RDS login ke liye configured DB username aur password use karo.

**Important:** Isse phpMyAdmin page reachability verify hoti hai. Actual database connection/login successful hona alag verification hai. Original `db-test.php` endpoint display karta hai, real SQL query nahi chalata.

Database verification ke liye phpMyAdmin login ke baad `projectdb` database select karo. Ek test table create karke insert/select query run kar sakte ho.

Example SQL:

```sql
CREATE TABLE project_check (
  id INT AUTO_INCREMENT PRIMARY KEY,
  message VARCHAR(100) NOT NULL
);

INSERT INTO project_check (message)
VALUES ('Terraform three-tier project is connected');

SELECT * FROM project_check;
```

Ye SQL tabhi run karo jab phpMyAdmin successfully RDS se connect ho gaya ho.

---

# PART O — Cleanup

# 26. Step 22 — Infrastructure destroy karo

**Project test complete hone ke baad resources delete karna na bhoolo.**

`resources` folder ke andar:

```powershell
terraform destroy
```

Plan review karo. Confirmation ke liye `yes` tabhi enter karo jab sure ho ki ye practice environment delete karna hai.

Destroy ke baad:

```powershell
terraform state list
```

Expected: Terraform-managed resources list empty honi chahiye (agar state retained hai aur sab successfully destroy hua hai).

AWS Console mein verify karo:

- EC2 instances terminated
- Load Balancer deleted
- Target Group deleted
- RDS instance deleted
- NAT Gateway deleted
- Elastic IP released
- VPC, subnets, route tables, IGW and SGs deleted

Agar EIP ya koi dependent resource remaining hai, uska reason check karke clean up karo. Terraform destroy failure ko ignore mat karo.

**RDS warning:** Is project ka original `skip_final_snapshot = true` hai. Destroy par final DB snapshot create nahi hoga. Agar data preserve karna hai to destroy se pehle backup/snapshot strategy set karo aur RDS config mein final snapshot behavior change karo.

---

# PART P — Original source ke important observations / improvements

# 27. Original project ko blindly production-ready mat samjho

Ye points original ZIP ke code aur README ko compare karke note kiye gaye hain:

| Area | Original source behavior | Recommendation |
|---|---|---|
| VPC tag | `name` lowercase key | AWS Console Name tag ke liye `Name` use karo |
| SSH on Jump SG | Port 22 from `0.0.0.0/0` | Apne trusted public IP `/32` se restrict karo |
| SSH on App SG | Port 22 from `0.0.0.0/0` | Jump SG se hi allow karo; public SSH remove karo |
| App SG ingress | ALB SG se all protocols/all ports | Sirf required app port 80 allow karo |
| Jump SG HTTP | Port 80 from anywhere | Agar Jump Server par HTTP service nahi hai to remove karo |
| DB route table | DB private subnets NAT default route use karte hain | Need evaluate karo; DB subnet ko outbound internet route usually required nahi |
| NAT | One NAT Gateway in first public subnet | Cost saving, but single-AZ dependency; higher availability ke liye per-AZ NAT design consider karo |
| RDS deletion | `skip_final_snapshot = true` | Persistent data ke liye final snapshot/backup strategy set karo |
| RDS password | Terraform sensitive variable | State file secret treat karo; remote encrypted state and access controls use karo |
| phpMyAdmin secret | Hard-coded blowfish secret | Strong random secret supply karo |
| User-data PHP-FPM | `php8.3-fpm` hard-coded | AMI package version verify karo |
| DB test PHP | Endpoint print only | Real DB connection/query test add karo |
| Subnet public IP | `map_public_ip_on_launch` not set | Public instance IP behavior explicitly configure/verify karo |

## 27.1 Public subnet ka meaning

Subnet ka naam `web-pub-sub1` rakhne se woh automatically public nahi hota. Public subnet ke liye route table mein IGW default route hona chahiye. Instance ko public IPv4 reachability ke liye public IP bhi chahiye. Is project mein Jump Server par `associate_public_ip_address = true` explicitly set hai; ALB public subnets mein deployed hai.

## 27.2 Private subnet ka meaning

Private subnet mein default route NAT Gateway ki taraf ja sakta hai. NAT Gateway private instances ko outbound internet connections initiate karne deta hai; unsolicited inbound internet connections directly private instances tak route nahi karta.

## 27.3 High availability limitation

Project mein 2 AZs ke across ALB and app instances hain, lekin sirf 1 NAT Gateway hai. NAT Gateway ek AZ mein failure/availability dependency create kar sakta hai. Production HA architecture mein har AZ ke liye NAT Gateway + AZ-local private route consider kiya jata hai, budget aur architecture requirements ke hisaab se.

---

# PART Q — Common troubleshooting

# 28. `terraform init` errors

Possible causes:

- Internet/network issue while downloading provider.
- Provider version constraint unavailable or incompatible.
- Wrong working directory.

Check:

```powershell
pwd
terraform version
terraform init
```

# 29. `terraform validate` says undeclared variable

Check:

- `var.<name>` root module mein declared hai?
- Module variable child module ke `variables.tf` mein declared hai?
- Root module call mein input argument ka name exactly match karta hai?

# 30. Module source path error

Root `resources/main.tf` mein paths `../modules/vpc` etc. hain. Ye path `resources` directory se relative hai. Ensure folder names exactly same hain.

# 31. AWS authentication error

```powershell
aws sts get-caller-identity
aws configure list
```

Correct AWS profile/credentials and permissions verify karo. Access keys ko Terraform files mein hard-code mat karo.

# 32. Key pair not found

AWS EC2 → Key Pairs → `projectkey` verify karo. Key pair correct region `ap-south-1` mein hona chahiye. `terraform.tfvars` mein exact key pair name set karo.

# 33. AMI SSM parameter error

Confirm karo SSM parameter region `ap-south-1` mein available hai aur AMI Ubuntu 24.04 x86_64 architecture se match karta hai. Parameter resolution fail ho to region-compatible AMI ID use karne ka option hai.

# 34. Availability Zone / CIDR error

- AZ region `ap-south-1` mein available hai?
- All 6 subnet CIDRs VPC CIDR `20.0.0.0/20` ke andar hain?
- Subnet CIDRs overlap to nahi karte?
- VPC CIDR kisi existing connected network se overlap to nahi karta?

# 35. NAT Gateway pending / route issue

NAT Gateway `Available` state mein aane tak wait karo. EIP allocated hai? NAT public subnet mein hai? Public subnet route table IGW route use karti hai? Private route table correct NAT ID use karti hai?

# 36. App target unhealthy

- App EC2 `Running` hai?
- User-data successfully complete hua?
- Apache active hai?
- App SG ALB SG se port 80 allow karta hai?
- ALB listener port 80 hai?
- Target group port 80 aur health check `/` correct hai?
- ALB aur EC2 same VPC mein hain?

# 37. phpMyAdmin database connect nahi karta

- RDS `Available` hai?
- DB endpoint exact hai?
- RDS publicly accessible false hona expected hai; app servers se private VPC connectivity honi chahiye.
- DB SG inbound TCP 3306 App SG se allow karta hai?
- DB subnet group mein 2 AZs ke subnets hain?
- RDS username/password correct hain?
- User-data config mein correct endpoint rendered hua?

---

# PART R — Documentation kaise use karni hai

# 38. Official Terraform / AWS documentation se code samajhna

Jab kisi resource ka code likhna ho, official docs par resource name search karo. Example:

- Terraform AWS Provider: `aws_vpc`
- Terraform AWS Provider: `aws_subnet`
- Terraform AWS Provider: `aws_internet_gateway`
- Terraform AWS Provider: `aws_nat_gateway`
- Terraform AWS Provider: `aws_route_table`
- Terraform AWS Provider: `aws_security_group`
- Terraform AWS Provider: `aws_instance`
- Terraform AWS Provider: `aws_lb`
- Terraform AWS Provider: `aws_lb_target_group`
- Terraform AWS Provider: `aws_db_instance`

Docs read karte waqt:

1. Resource page ka purpose padho.
2. Required arguments identify karo.
3. Optional arguments aur defaults dekho.
4. Example configuration dekho.
5. Arguments ka meaning apne project ke values ke saath map karo.
6. `terraform validate` aur `terraform plan` se local configuration verify karo.

Useful official links:

- Terraform language: https://developer.hashicorp.com/terraform/language
- Terraform CLI: https://developer.hashicorp.com/terraform/cli
- AWS provider docs: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- AWS VPC: https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
- AWS NAT Gateway: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html
- AWS Application Load Balancer: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
- Amazon RDS: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html

---

# PART S — Learning checkpoints

# 39. Har module complete hone par ye verify karo

- [ ] Folder correct location par create kiya.
- [ ] Required files correct names se banayi.
- [ ] Code correct file mein paste kiya.
- [ ] Har input variable ka purpose samjha.
- [ ] Har output ka purpose samjha.
- [ ] Resource kis AWS service ko create karega samjha.
- [ ] Module root se kaise call hoga samjha.
- [ ] Module output next module ko kaise pass hoga samjha.
- [ ] Terraform formatting/validation errors resolve kiye.

# 40. Project complete hone par tumhe kya aana chahiye?

1. Blank directory se Terraform project start karna.
2. Root module aur child modules ka difference samajhna.
3. `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf` aur `.tfvars` ka role samajhna.
4. AWS VPC aur subnet CIDR plan karna.
5. IGW, NAT Gateway aur route tables configure karna.
6. Security Group ingress/egress rules design karna.
7. EC2 user-data se software install/configure karna.
8. `file()` aur `templatefile()` use karna.
9. RDS MySQL ko private subnets mein deploy karna.
10. ALB, target group, listener aur health check configure karna.
11. Terraform module outputs ko doosre modules mein consume karna.
12. Terraform init, fmt, validate, plan, apply, output aur destroy use karna.
13. Terraform state aur secrets ko responsibly handle karna.
14. AWS Console aur logs se infrastructure troubleshoot karna.

---

# 41. Final project summary

| Item | Value |
|---|---|
| Project | AWS Three-Tier Web Application Architecture |
| IaC tool | Terraform |
| Provider | AWS |
| Region | `ap-south-1` |
| Network | 1 VPC, 6 subnets |
| Compute | 1 Jump Server + 2 App EC2 |
| Web entry point | Internet-facing ALB, HTTP 80 |
| Application | Apache + PHP + phpMyAdmin |
| Database | Amazon RDS MySQL, private |
| Reusable modules | 9 |
| Deployment directory | `resources/` |

**Golden rule:** Code ko sirf paste karke aage mat badho. Har module mein pehle input samjho, phir resource, phir output aur phir root module connection samjho. Isi se tum project ko independently dobara bana paoge.


---

# PART T — Full source audit: original project mein kya mila?

Ye section original ZIP ke actual Terraform files, shell scripts, README, `.gitignore`, `.terraform.lock.hcl`, Git metadata aur state files ko cross-check karke banaya gaya hai.

## 42. Original source aur README ke beech differences

| Item | Original ZIP mein | Iska matlab |
|---|---|---|
| NAT variable file | `modules/nat/variable.tf` | Terraform is filename ko accept karta hai |
| Route table main file | `modules/route-table/maint.tf` | `main.tf` hona mandatory nahi, `.tf` extension important hai |
| Route table variables | `modules/route-table/variable.tf` | Singular filename |
| Route table outputs | `modules/route-table/output.tf` | Singular filename |
| Provider constraint | AWS provider `~> 6.0` | AWS provider 6.x series ke compatible version select hoga |
| Lock file | AWS provider `6.65.0` locked | Lock file ko Git mein commit karna chahiye |
| Region | `ap-south-1` | Mumbai region |
| VPC CIDR | `20.0.0.0/20` | VPC address range |
| EC2 type | `t3.micro` in `terraform.tfvars` | Original README mein `t2.micro` likha hai; code value actual input hai |
| RDS class | `db.t3.micro` | RDS instance class |
| PHP-FPM | `php8.3-fpm` | User-data script is service/config name ko explicitly use karti hai |
| DB test page | RDS endpoint print karta hai | Actual MySQL connection/query test nahi karta |
| App Security Group | ALB SG se all protocols/ports allow karta hai | Least-privilege se broader hai |
| SSH rules | Jump aur App SG mein `0.0.0.0/0` | Publicly reachable SSH rule; production ke liye unsafe |
| DB route table | NAT Gateway default route | DB subnets ko outbound internet route diya gaya hai |
| RDS deletion | `skip_final_snapshot = true` | Destroy ke waqt final snapshot skip hota hai |

**Filename note:** `main.tf`, `variables.tf`, `outputs.tf` Terraform conventions hain, hard requirement nahi. Terraform working directory ke top level ki saari `.tf` files ko configuration ke roop mein load karta hai.

## 43. Original project ka exact architecture aur limitations

### 43.1 Web tier

- Internet-facing Application Load Balancer.
- ALB do public subnets mein deployed.
- HTTP listener port 80.
- Target Group port 80.
- Health check path `/`.
- Target Group mein do EC2 instance attachments.
- Cookie stickiness enabled.

**Limitation:** HTTPS listener/certificate configured nahi hai.

### 43.2 Application tier

- Do Ubuntu EC2 instances.
- Dono private application subnets mein.
- Apache, PHP, PHP-FPM, PHP MySQL extension aur phpMyAdmin install hote hain.
- App 1 page `PHP server 1` return karta hai.
- App 2 page `PHP server 2` return karta hai.
- `db-test.php` endpoint print karta hai, SQL query nahi chalata.

**Limitation:** EC2 Auto Scaling Group use nahi hua. Do fixed EC2 instances create hote hain.

### 43.3 Database tier

- One Amazon RDS MySQL instance.
- DB subnet group mein do DB subnets.
- RDS publicly accessible disabled.
- DB SG MySQL port 3306 ko App SG se allow karta hai.

**Limitation:** `multi_az`, storage encryption, deletion protection aur explicit backup retention configuration original RDS resource mein nahi di gayi.

### 43.4 Networking tier

- One VPC.
- Six subnets across two AZs.
- One IGW.
- One Elastic IP.
- One NAT Gateway.
- Three route tables.
- Six route table associations.

**Limitation:** Single NAT Gateway dono application AZs ke outbound internet path ka shared dependency hai. DB route table bhi NAT route use karti hai.

---

# PART U — Safety: deploy karne se pehle ye zaroor karo

## 44. Historical Terraform state ko fresh project mein copy mat karo

ZIP mein ye files maujood hain:

```text
resources/
├── terraform.tfstate
└── terraform.tfstate.backup
```

ZIP ke current state aur backup ka role alag hai. Backup historical resource information preserve karta hai. Is backup mein sensitive database password ho sakta hai.

**Fresh learning project mein in files ko copy mat karo.** Apna naya local state `terraform init` aur `terraform apply` ke through create hone do.

Agar existing repository ya ZIP public/shared jagah par upload ki gayi hai aur usmein real password tha, us password ko exposed maan kar rotate karo. Sirf file delete karna enough nahi hota agar Git history mein secret commit ho chuka hai.

## 45. Root `.gitignore` ko improve karo

Project root par `.gitignore` banao:

```gitignore
# Terraform working directory
**/.terraform/*

# Terraform state and backups
*.tfstate
*.tfstate.*

# Terraform plan files
*.tfplan
*.plan

# Crash logs
crash.log
crash.*.log

# Local variable values; do not commit real secrets
*.tfvars
*.tfvars.json
!example.tfvars
!*.example.tfvars

# Local override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# CLI configuration
.terraformrc
terraform.rc
```

### Kya ignore nahi karna?

- `.terraform.lock.hcl` — commit karo, kyunki provider selections reproducible banane mein help karta hai.
- `*.tf` — commit karo.
- Shell scripts — commit karo, lekin unmein passwords/API keys mat rakho.
- `README.md` aur architecture diagram — commit kar sakte ho.

**Important:** `.gitignore` pehle se Git mein tracked file ko automatically untrack nahi karta. Agar state file pehle commit ho chuki hai, Git history aur remote repository ko bhi handle karna padega.

---

# PART V — AWS account aur local machine preparation

## 46. AWS credentials verify karo

PowerShell terminal mein:

```powershell
aws --version
aws sts get-caller-identity
```

`get-caller-identity` account ID, ARN aur user identity return karta hai. Confirm karo ki correct AWS account use ho raha hai.

Recommended authentication:
- IAM Identity Center / AWS SSO, ya
- Dedicated IAM identity with least-privilege permissions.

Root account access keys use mat karo.

## 47. AWS region verify karo

```powershell
aws configure get region
```

Project provider file `ap-south-1` use karti hai. AWS Console aur key pair bhi isi region mein verify karo.

## 48. EC2 key pair verify karo

Original `terraform.tfvars`:

```hcl
key_name = "projectkey"
```

AWS Console mein:
1. EC2 open karo.
2. Left navigation mein **Key Pairs** open karo.
3. Region `Asia Pacific (Mumbai) ap-south-1` confirm karo.
4. `projectkey` naam ka key pair available hai ya nahi verify karo.
5. Agar available nahi hai, Create key pair karo aur private key securely save karo.
6. Apne actual key pair ka naam `terraform.tfvars` mein set karo.

Private `.pem` file ko GitHub par upload mat karna.

## 49. AMI SSM parameter ka meaning verify karo

Original variable value:

```hcl
ami_id = "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
```

Ye normal literal AMI ID nahi hai. EC2 launch ke waqt AWS SSM public parameter reference se current Ubuntu 24.04 AMI resolve karne ke liye use hota hai.

Verify:

```powershell
aws ssm get-parameter --name "/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id" --region ap-south-1
```

Agar parameter resolve nahi hota, deployment rok kar correct AMI source check karo.

---

# PART W — Network planning ko samjho

## 50. VPC CIDR `20.0.0.0/20` ka meaning

Original VPC:

```hcl
vpc_cidr = "20.0.0.0/20"
```

`/20` prefix ka matlab 20 network bits aur 12 host bits. Is range mein total 4096 IPv4 addresses hote hain.

Original six subnet ranges:

| Subnet | CIDR | AZ |
|---|---|---|
| Public 1 | `20.0.1.0/24` | `ap-south-1a` |
| Public 2 | `20.0.2.0/24` | `ap-south-1b` |
| App Private 1 | `20.0.3.0/24` | `ap-south-1a` |
| App Private 2 | `20.0.4.0/24` | `ap-south-1b` |
| DB Private 1 | `20.0.5.0/24` | `ap-south-1a` |
| DB Private 2 | `20.0.6.0/24` | `ap-south-1b` |

`/24` mein 256 total IPv4 addresses hote hain. AWS har subnet mein 5 addresses reserve karta hai, isliye 251 usable IPv4 addresses rehte hain.

### CIDR planning ke rules

1. Har subnet CIDR VPC CIDR ke andar hona chahiye.
2. Subnet CIDR ranges overlap nahi karni chahiye.
3. Subnet AZ selection region ke available AZs se match honi chahiye.
4. Subnet ka naam `public` rakhne se woh public nahi banta; route table aur IGW route important hain.

---

# PART X — Security improvements: original aur recommended configuration

Is section ke snippets **improved configuration** hain. Ye original ZIP ke exact code nahi hain. Inhe implement karne se pehle corresponding module variables aur references ko bhi update karna hoga.

## 51. Jump Server SSH ko restrict karo

Original rule:

```hcl
cidr_blocks = ["0.0.0.0/0"]
```

Ye internet ke kisi bhi IPv4 source ko SSH attempt karne deta hai.

Improved approach:

```hcl
variable "admin_cidr" {
  description = "Trusted administrator public IPv4 CIDR"
  type        = string
}
```

Jump Security Group ingress:

```hcl
ingress {
  description = "SSH from trusted administrator IP"
  from_port   = 22
  to_port     = 22
  protocol    = "tcp"
  cidr_blocks = [var.admin_cidr]
}
```

`admin_cidr` ko apne trusted public IP ke `/32` CIDR ke roop mein supply karo. Public IP change hone par update karna padega.

## 52. App Server SSH ko sirf Jump Security Group se allow karo

App Security Group mein `0.0.0.0/0` SSH rule remove karo.

Recommended ingress:

```hcl
ingress {
  description     = "SSH only from Jump Server"
  from_port       = 22
  to_port         = 22
  protocol        = "tcp"
  security_groups = [var.jump_sg_id]
}
```

Iske liye `jump_sg_id` ko App Security Group module mein input variable banana aur root module se pass karna hoga.

## 53. App traffic ko ALB se sirf HTTP 80 tak limit karo

Original rule:

```hcl
ingress {
  description     = "Traffic from ALB"
  from_port       = 0
  to_port         = 0
  protocol        = "-1"
  security_groups = [aws_security_group.alb.id]
}
```

Improved rule:

```hcl
ingress {
  description     = "HTTP from ALB"
  from_port       = 80
  to_port         = 80
  protocol        = "tcp"
  security_groups = [aws_security_group.alb.id]
}
```

Isse ALB se application server par required HTTP traffic hi allow hota hai.

## 54. Database Security Group

Original DB ingress rule already useful least-privilege pattern follow karta hai:

```hcl
ingress {
  description     = "MySQL from application servers"
  from_port       = 3306
  to_port         = 3306
  protocol        = "tcp"
  security_groups = [var.app_sg_id]
}
```

DB SG ko public CIDR se MySQL allow mat karo.

## 55. HTTPS add karne ka plan

Original ALB listener HTTP port 80 use karta hai.

Improved HTTPS architecture ke liye:
1. AWS Certificate Manager (ACM) mein domain certificate request/validate karo.
2. ALB par HTTPS listener port 443 create karo.
3. Listener mein ACM certificate ARN attach karo.
4. ALB SG mein HTTPS 443 ingress allow karo.
5. HTTP 80 listener ko HTTPS 443 par redirect karne ke liye configure karo.
6. DNS record ko ALB par point karo.

Domain aur certificate ke bina HTTPS deployment ko complete assume mat karo.

## 56. phpMyAdmin ko public ALB path par expose mat karo

Original app servers phpMyAdmin install karte hain aur ALB ke through `/phpmyadmin` path reachable ho sakta hai.

Learning-only environment mein ise test kar sakte ho, lekin production mein:
- Public access restrict karo.
- VPN / private access / trusted IP restriction use karo.
- HTTPS enable karo.
- Strong random `blowfish_secret` use karo.
- phpMyAdmin ko unnecessary ho to remove karo.
- Database credentials ko source code ya user-data mein hard-code mat karo.

---

# PART Y — NAT Gateway, DB routing aur availability improvements

## 57. NAT Gateway ka actual purpose

Private EC2 instance ko package download/update karne ke liye outbound internet access chahiye ho sakta hai. NAT Gateway private subnet se outbound connection allow karta hai; internet se unsolicited inbound connection directly initiate nahi kiya ja sakta.

Original project:
- One NAT Gateway.
- One Elastic IP.
- NAT Gateway public subnet 1 mein.
- Dono App private subnet route tables same NAT Gateway use karti hain.
- Dono DB private subnet route tables bhi same NAT Gateway use karti hain.

## 58. DB subnets ke NAT route ko evaluate karo

Original DB route:

```hcl
route {
  cidr_block     = "0.0.0.0/0"
  nat_gateway_id = var.nat_gateway_id
}
```

RDS ko application se connect karne ke liye NAT Gateway ki zarurat nahi hoti. VPC ka local route same VPC ke private resources ko communicate karne deta hai.

Recommended isolated DB subnet design mein DB route table se NAT default route remove karne par vichar karo. Lekin change se pehle verify karo ki database ko kisi external outbound dependency ki zarurat nahi.

## 59. Single NAT Gateway limitation

Single NAT Gateway cost-effective learning setup hai, lekin AZ-level high availability provide nahi karta.

Production alternative:
- Har AZ mein NAT Gateway.
- Har AZ ke app private subnet ki route table ko same AZ ke NAT Gateway se route karo.

Isse hourly cost aur data processing cost badhegi. Learning project mein one NAT Gateway use karna acceptable hai agar limitation documented ho.

## 60. RDS Multi-AZ aur backup

Original RDS configuration Multi-AZ explicitly enable nahi karti.

Production requirements ke according consider:
- Multi-AZ deployment.
- Storage encryption.
- Backup retention.
- Deletion protection.
- Final snapshot.
- Maintenance window.
- Monitoring and alerts.

Har setting ka cost aur availability impact samajhkar enable karo. Learning account mein unnecessary expensive options blindly enable mat karo.

---

# PART Z — RDS password aur state management

## 61. `sensitive = true` ka actual meaning

Original variable:

```hcl
variable "db_password" {
  description = "Master password for the database"
  type        = string
  sensitive   = true
}
```

`sensitive = true` Terraform CLI output mein value ko mask karne mein help karta hai. Ye guarantee nahi karta ki value state ya plan file mein store nahi hogi.

State aur saved plan files ko sensitive data ki tarah protect karo.

## 62. Password ko `terraform.tfvars` mein commit mat karo

Original guide environment variable use karti hai.

PowerShell:

```powershell
$env:TF_VAR_db_password = "Use-A-Strong-Unique-Password"
```

Terraform command complete hone ke baad current PowerShell session se variable remove:

```powershell
Remove-Item Env:TF_VAR_db_password
```

Password ko command history, screenshot, Git commit ya public logs mein expose mat karo.

**Note:** Environment variable state file ko encrypt nahi karta. State protection alag se zaroori hai.

## 63. Advanced option: AWS Secrets Manager managed RDS password

Production-style alternative mein RDS ko master password AWS Secrets Manager se manage karne diya ja sakta hai, agar chosen engine/configuration supported ho.

Conceptual RDS configuration:

```hcl
resource "aws_db_instance" "db_instance" {
  # Other required database configuration remains here.

  manage_master_user_password = true
}
```

Is approach mein manually supplied `password` argument use nahi karna chahiye. AWS provider version aur resource arguments official documentation se verify karke implement karo.

## 64. Remote state ka company use case

Team environment mein local state share karna unsafe aur impractical hai.

S3 remote backend design mein:
- Dedicated S3 bucket.
- Block public access.
- Server-side encryption.
- Bucket versioning.
- Least-privilege IAM permissions.
- State locking support for the chosen Terraform/backend version.
- State access audit.

Remote backend ko configure karne se pehle state migration procedure samjho. Existing state ko casually replace mat karo.

---

# PART AA — Application aur database ki real testing

## 65. Original test page kya verify karta hai?

Original `db-test.php` approximately ye output deta hai:

```php
<?php
$host = "RDS_ENDPOINT";
$username = "admin";

echo "Application Server 1<br>";
echo "RDS Endpoint: " . $host;
?>
```

Ye sirf endpoint text print karta hai. Ye:
- Network connection test nahi karta.
- MySQL authentication test nahi karta.
- Database select nahi karta.
- SQL query execute nahi karta.

Isliye browser par RDS endpoint dikhna database connection successful hone ka proof nahi hai.

## 66. Basic ALB test

Terraform apply ke baad:

```powershell
terraform output alb_dns_name
```

Browser mein:

```text
http://<ALB-DNS-NAME>
```

Refresh multiple times karke application response dekho. Stickiness enabled hone par same browser session mein same target server response repeat ho sakta hai. Isliye sirf browser refresh se load balancing distribution conclusively prove nahi hota.

## 67. Target Group health test

AWS Console:
1. EC2 open karo.
2. Load Balancing → Target Groups.
3. `app-tg` select karo.
4. Targets tab open karo.
5. Dono app instances ka status `Healthy` verify karo.

Agar unhealthy:
- App instance running hai?
- Apache running hai?
- Port 80 SG rules correct hain?
- Target group health check path `/` valid response deta hai?
- EC2 user-data successfully complete hui?

## 68. EC2 user-data logs

App Server par SSH/Session Manager se login karke:

```bash
sudo cloud-init status --long
sudo tail -n 100 /var/log/cloud-init-output.log
sudo systemctl status apache2
sudo systemctl status php8.3-fpm
```

Ubuntu package/service version actual AMI par verify karo. Agar `php8.3-fpm` service available nahi hai, user-data script fail ho sakti hai.

## 69. Actual MySQL connection practical

Actual DB verification ke liye PHP script ko real connection aur query karni hogi.

Learning objective:
1. PHP MySQL driver available verify karo.
2. RDS endpoint, database name aur username obtain karo.
3. Password securely retrieve karo.
4. PDO/MySQLi connection establish karo.
5. Connection failure ko safely handle karo.
6. `SELECT 1` execute karo.
7. Test table create/insert/select karo.
8. Credentials ya connection string browser output mein print mat karo.

Example SQL verification (phpMyAdmin ya approved DB client ke through):

```sql
CREATE TABLE project_check (
  id INT AUTO_INCREMENT PRIMARY KEY,
  message VARCHAR(100) NOT NULL
);

INSERT INTO project_check (message)
VALUES ('Terraform three-tier database test');

SELECT * FROM project_check;
```

Ye SQL test tabhi successful hai jab actual RDS connection establish ho aur query execute ho.

## 70. phpMyAdmin verification

Original project phpMyAdmin ko app servers par install karta hai aur RDS endpoint ke saath configure karta hai.

Browser reachability aur database authentication alag checks hain:
- Page load hona: web server/phpMyAdmin reachable.
- Login successful hona: DB credentials/authentication accepted.
- Database list visible hona: DB session and permissions working.
- Query successful hona: actual DB operation working.

Publicly accessible ALB path par phpMyAdmin ko production mein expose mat karo.

---

# PART AB — Terraform state, plan aur troubleshooting workflow

## 71. Important Terraform commands

`resources` folder mein run karo:

```powershell
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
terraform output
terraform state list
terraform show
terraform destroy
```

### Commands ka purpose

| Command | Purpose |
|---|---|
| `init` | Provider/module setup aur backend initialization |
| `fmt` | Terraform code formatting |
| `validate` | Configuration syntax/internal consistency validation |
| `plan` | Proposed infrastructure changes preview |
| `apply` | Approved changes execute |
| `output` | Declared root outputs display |
| `state list` | State mein tracked resources list |
| `show` | Current state ya saved plan inspect |
| `destroy` | Managed infrastructure delete karne ka plan/apply |

## 72. `terraform plan` ko carefully read karo

Plan mein:
- `+` means create.
- `~` means update in-place (context ke according).
- `-` means destroy.
- `-/+` means destroy and recreate.

Apply se pehle check karo:
1. Correct AWS account?
2. Correct region?
3. Correct resource counts?
4. Public IP/EIP/NAT charges expected hain?
5. RDS destroy/replacement planned hai?
6. Security Group public ingress expected hai?
7. Database deletion/snapshot behavior samjha hai?

## 73. Dependency graph

Graph generate karne ke liye:

```powershell
terraform graph -type=plan | Out-File -Encoding ascii dependency.dot
```

Graph ko Graphviz-compatible viewer se render kar sakte ho.

Terraform dependencies:
- **Implicit dependency:** Resource/module output reference se infer hoti hai.
- **Explicit dependency:** `depends_on` se declare hoti hai.

`depends_on` har resource mein blindly add mat karo. Actual dependency expression se clear honi chahiye.

## 74. Common errors aur debugging

### Error: Invalid reference / undeclared variable

Check:
- Variable declare hui?
- Exact spelling same hai?
- Module call mein input pass hua?
- Module ke `variables.tf` mein input declared hai?

### Error: Unsupported argument

Check:
- Resource argument current provider version support karta hai?
- Argument correct resource block mein hai?
- Provider documentation current version ke liye kya kehti hai?

### Error: Invalid index / missing output

Check:
- Module output name correct hai?
- Root reference `module.<module_name>.<output_name>` exact hai?

### Error: Key pair not found

Check:
- Correct AWS region.
- Key pair exact name.
- Key pair account mein available.

### Error: VPC/Subnet CIDR conflict

Check:
- CIDR VPC ke andar.
- CIDR ranges overlap nahi.
- AZ region mein available.

### Error: Target unhealthy

Check:
- EC2 user-data logs.
- Apache service.
- App SG ingress from ALB SG.
- Target Group port and health check path.
- Network route and instance state.

### Error: RDS connection timeout

Check:
- RDS status available.
- RDS SG inbound TCP 3306 from App SG.
- App and DB same VPC/network reachability.
- Correct endpoint and port.
- DB credentials.
- Database initialization.

### Error: Terraform destroy fails

Check:
- Dependent resources.
- RDS deletion/final snapshot configuration.
- ALB target attachments/listener.
- NAT Gateway/EIP dependency.
- Console se manually delete kiye gaye resources ke state references.

Error ko ignore karke project complete mat mark karo.

---

# PART AC — Company-style workflow

## 75. Typical Terraform workflow in a team

```text
Requirement
    |
    v
Architecture and CIDR planning
    |
    v
Terraform modules and variables
    |
    v
Git branch
    |
    v
terraform fmt + validate
    |
    v
terraform plan
    |
    v
Code review / approval
    |
    v
terraform apply
    |
    v
AWS verification and monitoring
    |
    v
Documentation and change record
```

Team workflow mein:
- Terraform code Git mein version control hota hai.
- State protected remote backend mein hota hai.
- Credentials source code mein store nahi hote.
- Pull request ke through changes review hote hain.
- Plan inspect karne ke baad approved apply hota hai.
- Production deletion/replacement ke liye additional review ho sakta hai.

## 76. CI/CD future improvement

Is project ko baad mein Jenkins/GitHub Actions se automate kiya ja sakta hai:

1. Git push.
2. Terraform formatting.
3. Validation.
4. Security scan.
5. Terraform plan artifact.
6. Approval.
7. Terraform apply.

CI/CD identity ko AWS mein least privilege dena chahiye. Long-lived access keys ko pipeline mein hard-code mat karo; supported OIDC/federated role approach prefer karo.

---

# PART AD — Monitoring aur production readiness

## 77. Monitoring suggestions

Future enhancement:
- EC2 CPU utilization.
- EC2 status checks.
- ALB request count.
- ALB target response time.
- Healthy/unhealthy host count.
- RDS CPU utilization.
- RDS free storage.
- RDS database connections.
- CloudWatch alarms.
- Application and system logs.

Monitoring ko base Terraform project ke mandatory resources ke saath mix karna zaroori nahi. Isse separate enhancement phase mein implement karo.

## 78. Production readiness checklist

| Area | Required consideration |
|---|---|
| Network | Multi-AZ, subnet routing, restricted ingress |
| Compute | Auto Scaling, instance role, IMDSv2 |
| Load Balancing | HTTPS, ACM, health checks, access logs |
| Database | Encryption, backups, Multi-AZ, deletion protection |
| Secrets | Secrets Manager / secure write-only flow |
| State | Encrypted remote state, access control, locking |
| IAM | Least privilege |
| Monitoring | CloudWatch metrics, logs, alarms |
| Deployment | CI/CD, review, approval, rollback plan |
| Cost | NAT, ALB, EC2, RDS, data transfer and IPv4 charges |

**Production readiness claim:** Original project learning/demo architecture hai. Isko production-ready tabhi kehna chahiye jab relevant security, availability, backup, monitoring, operational and recovery controls implement aur test kiye gaye hon.

---

# PART AE — Final learning checklist

## 79. Har module complete hone par

- [ ] Folder aur files khud create ki.
- [ ] Har variable ka purpose samjha.
- [ ] Har resource ka AWS purpose samjha.
- [ ] Inputs aur outputs ka connection samjha.
- [ ] Module root configuration se kaise call hota hai samjha.
- [ ] `terraform fmt` run kiya.
- [ ] `terraform validate` successful.
- [ ] Resource ka plan inspect kiya.
- [ ] AWS Console mein result verify kiya.

## 80. Project complete hone par

- [ ] VPC aur CIDR planning explain kar sakta hoon.
- [ ] Public/private subnet difference explain kar sakta hoon.
- [ ] IGW aur NAT Gateway ka difference explain kar sakta hoon.
- [ ] Route tables aur subnet association explain kar sakta hoon.
- [ ] Security Group traffic flow explain kar sakta hoon.
- [ ] Terraform module inputs/outputs explain kar sakta hoon.
- [ ] Terraform dependency graph explain kar sakta hoon.
- [ ] User-data and cloud-init debug kar sakta hoon.
- [ ] ALB and Target Group health verify kar sakta hoon.
- [ ] RDS connectivity test kar sakta hoon.
- [ ] State aur lock file ka difference explain kar sakta hoon.
- [ ] Terraform plan safely review kar sakta hoon.
- [ ] Resources safely destroy kar sakta hoon.
- [ ] Project ke security limitations identify kar sakta hoon.

## 81. Official documentation – kaise use karni hai?

Code ko blindly copy karne ke bajaye official docs mein resource search karo:

| Topic | Official documentation |
|---|---|
| Terraform AWS Provider | https://registry.terraform.io/providers/hashicorp/aws/latest/docs |
| AWS VPC | https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html |
| AWS Subnets | https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html |
| Internet Gateway | https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html |
| NAT Gateway | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html |
| Security Groups | https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html |
| EC2 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html |
| ALB | https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html |
| RDS | https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html |
| Terraform CLI | https://developer.hashicorp.com/terraform/cli |
| Terraform Modules | https://developer.hashicorp.com/terraform/language/modules |

Documentation padhte waqt:
1. Resource ka purpose padho.
2. Required arguments dekho.
3. Optional arguments dekho.
4. Example configuration dekho.
5. Outputs/attributes dekho.
6. Current provider version ke saath compatibility verify karo.

---

# 82. Final project completion definition

Project tab complete maana jayega jab:

1. Blank folder se files khud create ki gayi hon.
2. Terraform configuration validate ho.
3. Plan review karke infrastructure deploy hua ho.
4. AWS resources expected architecture ke according verify hue hon.
5. ALB se app pages serve hue hon.
6. Dono targets healthy hon.
7. Actual DB connection/query separately test hui ho.
8. Security limitations document hui hon.
9. State aur credentials safely handle hue hon.
10. Practice complete hone par resources destroy aur remaining billable resources verify hue hon.

**Final learning principle:** Har file ka code paste karna project completion nahi hai. Tumhe ye explain karna aana chahiye ki file kyun banayi, uska code kya karta hai, input kahan se aata hai, output kahan use hota hai aur AWS mein actual result kya create hota hai.

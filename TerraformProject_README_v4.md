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


AWS credentials configure hone ke baad `resources` folder mein:

```powershell
terraform init
terraform validate
```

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

### `modules/vpc/outputs.tf`

```hcl
output "vpc_id" {
  description = "Id of the VPC"
  value = aws_vpc.project_vpc.id
}
```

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

`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "vpc" {
  source   = "../modules/vpc"
  vpc_name = var.vpc_name
  vpc_cidr = var.vpc_cidr
}
```

`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
vpc_name = "awsProject-vpc"
vpc_cidr = "20.0.0.0/20"
```

`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "vpc_id" {
  description = "ID of the project VPC"
  value       = module.vpc.vpc_id
}
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

### `modules/igw/main.tf`

```hcl
resource "aws_internet_gateway" "internet_gateway" {
    vpc_id = var.vpc_id

    tags = {
        Name = var.igw_name
    }  
}
```

### `modules/igw/outputs.tf`

```hcl
output "igw_id" {
    description = "Id of the Internet Gateway"
    value = aws_internet_gateway.internet_gateway.id
}
```

### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "igw_name" {
  description = "Name of the Internet Gateway"
  type        = string
}
```

`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "igw" {
  source   = "../modules/igw"
  vpc_id   = module.vpc.vpc_id
  igw_name = var.igw_name
}
```

`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
igw_name = "my-igw"
```

`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "igw_id" { value = module.igw.igw_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "nat_name" {
  description = "Name of NAT Gateway"
  type        = string
}
```

`resources/main.tf` ke end mein module call add karo:


### `resources/main.tf — module call`

```hcl
module "nat" {
  source           = "../modules/nat"
  public_subnet_id = module.subnet.web_pub_sub1_id
  nat_name         = var.nat_name
}
```

`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
nat_name = "my-nat"
```

`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "nat_gateway_id" { value = module.nat.nat_gateway_id }
output "nat_eip_id" { value = module.nat.nat_eip_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "web_route_table_id" { value = module.route_table.web_route_table_id }
output "app_route_table_id" { value = module.route_table.app_route_table_id }
output "db_route_table_id" { value = module.route_table.db_route_table_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "jump_sg_id" { value = module.security_group.jump_sg_id }
output "alb_sg_id" { value = module.security_group.alb_sg_id }
output "app_sg_id" { value = module.security_group.app_sg_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
db_identifier = "mydb-project"
db_name       = "projectdb"
db_username   = "admin"
# db_password yahan mat likho; environment variable se do.
```

`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "db_endpoint" { value = module.rds.db_endpoint }
output "db_port" { value = module.rds.db_port }
output "db_instance_id" { value = module.rds.db_instance_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

### `modules/ec2/user-data/bastion.sh`

```bash
#!/bin/bash

set -e

apt-get update -y
apt-get install -y openssh-client
```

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

### B. Root configuration mein is stage ko connect karo


`resources/variables.tf` mein is stage ke user-configurable inputs add karo. IDs jo previous module se milti hain, unke liye root variable mat banao; module output reference use karo.


### `resources/variables.tf — is stage mein add karo`

```hcl
variable "ami_id" { type = string }
variable "key_name" { type = string }
variable "instance_type" { type = string }
```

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

`resources/terraform.tfvars` mein isi waqt actual configurable values add karo:


### `resources/terraform.tfvars — is stage mein add karo`

```hcl
ami_id        = "resolve:ssm:/aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id"
key_name      = "projectkey"
instance_type = "t3.micro"
```

`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "jump_server_public_ip" { value = module.ec2.jump_server_public_ip }
output "jump_server_id" { value = module.ec2.jump_server_id }
output "app_server1_id" { value = module.ec2.app_server1_id }
output "app_server2_id" { value = module.ec2.app_server2_id }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

Is stage mein koi nayi literal value `terraform.tfvars` mein dene ki zaroorat nahi; resource IDs module outputs se aayengi.


`resources/outputs.tf` mein ye output add karo:


### `resources/outputs.tf — is stage mein add karo`

```hcl
output "alb_dns_name" { value = module.alb.alb_dns_name }
output "target_group_arn" { value = module.alb.target_group_arn }
```

### C. Run aur verify

```powershell
cd resources
terraform fmt -recursive
terraform validate
terraform plan
```

Plan mein sirf is stage ke naye resources aur expected dependencies check karo. Phir:

```powershell
terraform apply
terraform output
```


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

Review the destroy plan and type `yes` only after confirming the resources belong to this lab. Check EC2, RDS, NAT Gateways and Elastic IPs in ap-south-1 afterward.

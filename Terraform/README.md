# Terraform

**Index of Content**

1. [Terraform Introduction](https://github.com/106-Sam/DevOps/tree/main/Terraform#1-terraform-introduction)
2. [VPC Peering](https://github.com/106-Sam/DevOps/tree/main/Terraform#2-vpc-peering)
3. [NAT Gateway](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#3-nat-gateway)
4. [Backend Block](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#4-backend-block)
5. [Datasource Block](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#5-datasource--import-block)
6. [Terraform Import](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#6-terraform-import)
7. [RDS using Secret Manager](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#7-rds-using-secret-manager)
8. [Provisioner in Terraform](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#8-provisioner-in-terraform)
9. [Terraform For Each](https://github.com/106-Sam/DevSecOps/tree/main/Terraform#9-terraform-for-each)



## 1. Terraform Introduction


Try to create resources manually and simentanously create using the Terraform tool.

AWS has Cloud Formation Templates 
Azure has ARM templates 
Both work under its own cloud only but Terraform works with all the clouds.



Terraform is one of the IaaC (Infrastructure as a code), which can be used to create the infrastructures like resources VPC, EC2 Instances, Security Groups, Route Tables.

- It supports multiple cloud providers [AWS, Azure, GCP] and 200+ other cloud providers
- It is idempotent [if you run same script, present infra will not change] as it holds state file.
- We can plan the execution [`terraform plan`]
- We can split configuration in multiple files
    - Example, 

            vpc.tf ==> VPC code
            s3.tf ==> S3 code
- We can import manually created resources into the Terraform [Normally, Terraform can manage only the resources created with its CLI but not the ones we created manually, yet we can import them and manage]
- terraform file extension [.tf]
- Terraform has two major blocks:
  - Provider Block - 
    In provider block, we need to mention which cloud we are using, otherwise it won't know.
  
  - Resource Block - 
    In Resource Block, we need to mention which resource we are creating.


- `terraform init`: it will download provider related plugins [.terraform]
- `terraform validate`: it will validate code syntax
- `terraform plan`: it will show execution plan
- `terraform apply`: it will create all resources
- `terraform apply --auto-approve`: it will auto approve and create all the resource
- `terraform destory`: it will destory all resources
- `terraform fmt`: it will indent/format our code

Install the terraform from the offical sites of Hashicorp.

Terraform commands can execute from Powershell, Command Prompt, Visual Studio Code.

We need to set the Environment Path on windows 
- C drive, right click > properties > advance system settings > select environment variable.
- Top for user, bottom for System 
- Select the "Path" > Edit button > then click New > provide the path > Ok

Install Hashicorp Terraform Plugin in VS Code.

[registry.terraform.io](https://registry.terraform.io/) - has all the provider information over here on the site.

Version setting block is important.

``` hcl
# Version Setting Block
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}



# Configure the AWS Provider
provider "aws" {
  region     = "us-west-2"
  access_key = "my-access-key"
  secret_key = "my-secret-key"
}

# Create a VPC
resource "aws_vpc" "example" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "<name>"
  }
}
```

`terraform init`

after/before this best part is create an IAM user, provide access to resources, and keep its access keys and secret key handy.

We usually hide the credentials in the .env file but as per the practice now

`terraform plan`

`terraform apply` > yes


## 2. VPC Peering


[Terraform code](https://github.com/106-Sam/DevOps/tree/main/Terraform/VPC-Peering)


To perform VPC Peering we require below resources:
1. Two or more VPC (in same/different region/availability zones)
2. subnets (SB)
3. internet gateways (IGW)
4. default route tables (RT)
5. default security groups (SG)
6. VPC Peering & Accepter
7. EC2


*Arguments* - Arguments are nothing but input values that we can add in the resource. For example, cidr_block = 10.0.0.0/16

*Attributes* - Attributes are nothing but output values that we can get the return values. For example, for subnets vpc_id = aws_vpc.vpcA.id, where 'VPCA' is Reference Name.

we can write all the code in one file but to make things efficient and easier for troubleshooting.

#### Provider Block
``` hcl

# Provider Block 
provider "aws" {
    region = "ap-south-2"
    secret_key = ""
    access_key = ""
}
```

#### To create VPC resource

``` hcl
# Resource Block, Resource Type, Reference Name
resource "aws_vpc" "VPCA"{
  cidr_block = "10.0.0.0/16"
  tags = {
    name = "VPCA"
    }
}

#VPCB
resource "aws_vpc" "VPCB"{
  cidr_block = "192.168.0.0/16"
  tags = {
    Name = "VPCB"
  }
}
```
We cannot edit the **Resource Block** and **Resource Type**, but we can change the **Reference Name**.

> terrafrom validate
> terrafrom plan

We can use aws cli commands to list out the vpc like `aws ec2 describe-vpcs`

> terraform apply --auto-approve 

#### To create Subnet resource

``` hcl 

# subnet A for VPC-A
resource "aws_subnet" "sb-A"{
  vpc_id = aws_vpc.VPCA.id     #resourcetype.referencename.<attributename>
  cidr_block = "10.0.1.0/24"
  tags = {
    name = "sb-A"
  }
}

# subnet B for VPC-B
resource "aws_subnet" "sb-B"{
  vpc_id = aws_vpc.VPCB.id
  cidr_block = "192.168.1.0/24"
  tags = {
    name = "sb-B"
  }
}

```
To retrive the VPC ID, we need to use this format `resourcetype.referencename.<attributename>`
ex: `aws_vpc.VPCA.id`

**Interview Question: 
How does terraform know that the vpc is already created or not?
Ans) As terraform is idempotent, terraform knows that once the resource is created, as it hold the statefile (terraform.tfstate). And we create a resources the terraform will create and have all the vpc information along with (present infrastructre information is mentioned in the statefile). It will always verfify the state file if it available or not.**


_Note:_ If resource type is same then the reference name must be unqiue.

#### TO create Internet Gateway

``` hcl 
# IGW-A for VPC_A 
resource "internet_gateway" "IGWA"{
  vpc_id = aws_vpc.VPCA.id
  tags = {
    Name = "IGWA"
  } 
}

# IGW-A for VPC-B
resource "internet_gateway" "IGWB"{
  vpc_id = aws_vpc.VPCB.id
  tags = {
    Name = "IGWB"
  }

}
```
 
#### To create/manage default route tables 

``` hcl

resource "aws_default_route_table" "RT-A"{
    default_route_table_id = aws_vpc.VPCA.default_route_table_id

    route{
      cidr_block = "10.0.1.0/24"
      gateway_id = internet_gatway.id
    }
    route{
        cidr_block = var.subnetA_cidr
        vpc_peering_connection_id = aws_vpc_peering_connection.VPCA-VPCB.id
    tags = {
      Name = "RT-A"
    }
}

resource "aws_default_route_table" "RT-B"{
  default_route_table_id = aws_vpc.VPCB.default_route_table_id

  route{
    cidr_block = "192.168.1.0/24"
    gateway_id = internet_gateway.id
  }
  route{
        cidr_block = var.subnetA_cidr
        vpc_peering_connection_id = aws_vpc_peering_connection.VPCA-VPCB.id
  tags = {
    Name = "RT-B"
  }
}
```
#### To create/manage default security group

``` hcl 

resource "aws_default_security_group" "SG-A"{
  vpc_id = aws_vpc.VPCA.id

  ingress {
    protocol = "tcp"
    self = true
    from_port = 22
    to_port = 22
    cidr_block = [0.0.0.0/0]
  }
  ingress{
    protocol = "icmp"
    self = true
    from_port = -1
    to_port = -1
    cidr_block = [192.168.1.0/24]
  }
  egress {
    portocol = -1
    self = true
    from_port = -1
    to_port = -1
    cidr_block = [192.168.1.0/24]
  }
  tags = {
    Name = SG-A
  }
}

resource "aws_default_security-group" "SG-B"{
  vpc_id = aws_vpc.VPCB.id

  ingress {
    protocol = "tcp"
    self = true
    from_port = 22
    to_port = 22
    cidr_block = [0.0.0.0/0]
  }
  ingress{
    protocol = "icmp"
    self = true
    from_port = -1
    to_port = -1
    cidr_block = [10.0.1.0/24]
  }
  egress {
    portocol = -1
    self = true
    from_port = -1
    to_port = -1
    cidr_block = [10.0.1.0/24]
  }
  tags = {
    Name = "SG-B"
  }
}

```

#### To create vpc peering  connection with autoaccepter
``` hcl
resource "aws_vpc_peering_connection" "VPCA-VPCB" {
  peer_vpc_id   = aws_vpc.VPCB.id
  vpc_id        = aws_vpc.VPCA.id
  auto_accept   = true

  tags = {
    Name = "VPCA-VPCB"
  }
}
```

#### To create EC2 Instance 
```hcl 
resource "aws_instance" "Server-A" {
  ami           = var.ami_id
  instance_type = var.instance_type
  subnet_id     = aws_subnet.subnetA.id
  key_name      = var.key_name
  vpc_security_group_ids = [aws_default_security_group.default-sg-A.id]
  associate_public_ip_address = true

  tags = {
    Name = "Server-A"
  }
}
resource "aws_instance" "Server-B" {
  ami           = var.ami_id
  instance_type = var.instance_type
  subnet_id     = aws_subnet.subnetB.id
  key_name      = var.key_name
  vpc_security_group_ids = [aws_default_security_group.default-sg-B.id]
  associate_public_ip_address = true


  tags = {
    Name = "Server-B"
  }
}
```

## 3. NAT Gateway

if terraform .tfstate file is deleted, as a DevOps Engineer, we can't manage the terraform created infrastructure.

### Terraform basics1

#### Terraform Variable
Whenever we use/define the variable like `var.ipaddress` or `var.ipvpca` , we need to declare a variable block as well.

- There are many way to use variables:

1. Use variable block and providing the variable value in it.

``` hcl 

# Define Variable 
resource "aws_vpc" "VPCA"{
  cidr_block = var.ipvpca
}
```
filename : variable.tf

``` hcl 
#declare variable
variable "ipvpca"{
  default = "10.0.0.0/16"
}
```

2. using `terraform.tfvars` file  which is default .tfvar filename and terraform picks the variable value from the `.tfvars` files first which might override the `variable.tf` declarations

filename: terraform.tfvars
```hcl 
ipvpca = "10.1.0.0/16"
}
```

SO, the best way is to use the `.tfvars` file and update the `variable.tf` file.-

filename: variable.tf
```hcl 

variable "ipvpca" {}
```

3. In case, you don't like to use default name `terraform.tfvars` or created with different name we need explicitly provide it as an ARGument point out thvariable "ipvpca"{
  default = "10.0.0.0/16"at file `.tfvars` file we don't then it will prompt us for value while `terraform plan` or `terraform apply --auto-approve`

> terraform plan/apply --var-file <fileNamewithPATH>
`terraform plan/apply --var-file <fileNamewithPATH>`.

#### Terraform State file CLI

- In case, if you changed the reference name after creating the resource, the terraform thinks its new configuration and old configuration gets deleted.
- We need to rename that reference name in the statefile via CLI (recommended)

`terraform state list` - it will read the statefile and list us the resources

`terraform state` - it will display the help menu

`terraform state mv aws_vpc.VPCA aws_vpc.VPCB` - It will rename the reference name for VPCA with VPCB. `terraform state mv <previousRefname> <newRefName`

To perform NAT GATWAY we require below resources/Steps in order:
1.  


## 4. Backend Block

### Terraform basics2

#### Terraform Backend

What is backend block ?
To store our statefile in the S3 bucket


``` hcl
resource "aws_s3_bucket" "example" {
  bucket = "<unique_name_for_bucket>"
  tags = {
    Name = "<unique_name_for_bucket>"
  }
}
```

Now I want to store the .tfstate file in the s3 bucket and not local machine for that we use backend block

filename: Provider.tf

```hcl 
# Configure Provider
provider "aws" {
    region = "ap-south-2"
    access_key =  var.accesskey
    secret_key = var.secretkey
}

teraform{
  backend "s3" {
    bucket = "<unique_name_for_bucket>"
    key = "<filename>.tfstate"
    region = "ap-south-2
  }
}

```

Here backend block doesn't take the credentials from the Provider block it takes it from the aws cli authentication in the terminal.

`aws configure` - add the access_keys and secret_keys 

After setup do again `terraform init` 

#### Terraform Destroy must not delete the state file

if we try to do `terraform destory` we will lose the .tfstate file. 

however, s3 doesn't get deleted as the s3 bucket isn't empty only the empty buckets get deleted.

Therefore, we will remove the s3 bucket details from the statefile via `terraform state` commands 

`terraform state list` - to list all the resources
`terraform state` - to get the help menu for cli
`terraform state rm aws_s3_bucket.<bucketReferenceName>` - to delete the s3 bucket from state file
`terraform state list` - s3 bucket will not be listed now.

#### Terraform Destory 

- we can destroy the resource by just remove the code from the .tf files 
- we can also destory it by using below way for specific resource 

`terraform state list` 
`terraform destory -target aws_subnet.<subnetReferenceName>`  - to destory a specific resource from statefile and also resource

#### Storing statefile in the centralized location 

- it helps multiple users work on the same project in the terraform 

#### Output block 

We use output block to print out the value. We require after the resource are created and running

example:

```hcl 

output "ServerA_Public_IP" {
  value = aws_instance.Server-A.public_ip
}
output "ServerA_Private_IP"{
    value = aws_instance.Server-A.private_ip
}
output "ServerB_Public_IP" {
  value = aws_instance.Server-B.public_ip
}
output "ServerB_Private_IP"{
    value = aws_instance.Server-B.private_ip
}
output "vpc_id"{
  value = aws_vpc.my_vpc.id
}

```

We get output only when after we do `terraform apply` as only then the resource are created.

#### Terraform Console cli 

We use `terraform console` command to check if the variable we declared in the terraform code are getting what inputs.

`terraform console`
> `var.vpc-name

#### Depends_on block Terraform

- Terraform doesn't know about the sequence, so it created the resources randomly. Hence, we can use `depends_on` block to get it sequencely

one of the meta argument is "depends_on" 

We use `depends_on` to execute the terraform code in the sequentical order we use depends on.

example:

```hcl 

resource "aws_vpc" "VPCA"{
    cidr_block= var.vpca_cidr
    tags = {
        Name = "VPCA"
    }
}

resource "aws_subnet" "subnetA"{
    vpc_id = aws_vpc.VPCA.id
    cidr_block = var.subnetA_cidr
    availability_zone = var.region
    tags = {
        Name = "subnetA"
    }
    depends_on = [aws_vpc.VPCA]
}
resource "aws_internet_gateway" "igwA" {
    vpc_id = aws_vpc.VPCA.id
    tags = {
        Name = "igwA"
    }
    depends_on = [aws_vpc.VPCA]
}

```

## 5. Datasource & Import Block

We use `data block` to read any existing resources

Examples:

```hcl 

data "aws_vpc" "existingVPC1"{
  id = "vpc-xxxxx"
}
```

Now to test if this VPC really exists we use output block to verify:

```hcl
output "vpc_id" {
  value = data.aws_vpc.existingVPC1.id
}

```
IF same vpc id is printed means it is working.

To know cidr_block and etc use the same output block to list out what is the cidr range for that VPC.

```hcl 
output "cidr_id"{
  value = data.aws_vpc.exitingVPC1.cidr_block
}
```

#### To list out the existing Subnet ID in a given VPC ID

```hcl

data "aws_subnets" "exisitngSub"{
  filter{
    name = "vpc-id"
    value = [var.vpc_id]
  }
}

variable "vpc_id"{
  type = string
  default = "vpc-xxxxx"
}

output "subnet_ids" {
  value = data.aws_subnets.existingSub.ids
}
```
#### Import state file to prevent data blocks

- First, Infra Team will create all the resource (VPC, SG, RT, IGW...etc) let suppose the team is using remote location like S3 bucket using backend block.
- Operation team can import it using data block.


filename: provider.tf
```hcl 
# Configure Provider
provider "aws" {
    region = "ap-south-2"
    access_key =  var.accesskey
    secret_key = var.secretkey
}

data "terraform_remote_state" "networks"{
  backend = "s3"

  config = {
    bucket = "<bucketName>"
    key = "prod.tfstate" # Must match the exact key from Project A
    region = "ap-south-2"

  }
}
```
`terraform init`

- Copy the AMI ID from EC2 instance

filename: ec2.tf

```hcl 
resource "aws_instance" "Server-A"{
  ami = "ami-xxxxxx"
  instance_type = "t3.micro"
  key_name = "<existingKeysName>"
  subnet_id = data.terraform_remote_state.network.outputs.subnet_id
  associate_public_ip_address = true
  
  # vpc_security_group_ids = [data.terraform_remote_state.network.outputs.default_security_group_id]

  tags = {
    Name = "Server_A"
  }
}
```

## 6. Terraform Import

In Companies, we only use Terraform Modules.


#### To manage existing resource in AWS, have to import resources into Terraform:

1. You need to create resource block
2. Import ID to this block (resourceType.resourceName)
   
`terraform import aws_vpc.name vpc-xxxxxxxxx` - to import the resource from AWS.
`terraform state list`

_Note:_ When we use `terraform destory -auto-approve` it will also delete the manually created resource and the one we have imported into terraform.


```hcl 
resource "aws_vpc" "name"{
  cidr_block = "10.0.0.0/16" # value from the AWS VPC 
}

```
#### Workspace

![alt text](files/image.png)

We don't need to create the same code for the DEV, UAT, PROD etc just need to have one code and different `uat.tfvars` & `prod.tfvars` files for different variable inputs.

filename: vpc.tf

```hcl 
resource "aws_vpc" "name"{
  cidr_block = var.vpc_cidr_block 
  tags = {
    Name = var.vpc-name
  }
}

```

filename: variable.tf

```hcl
variable "vpc_cidr_block" {}
variable "vpc-name" {}
```


filename: dev.tfvars

```hcl
vpc_cidr_block = "10.0.0.0/16"
vpc-name = "dev-vpc"
```

filename: prod.tfvars

```hcl
vpc_cidr_block = "10.1.0.0/16"
vpc-name = "prod-vpc"
```

`terraform plan --var-file prod.tfvars` 
`terraform apply --var-file prod.tfvars -auto-approve`

- The advantage of workspace is that we can use two different statefile for different environment.

`terraform workspace` - To print out the help menu
`terraform workspace list` - to display the list of workspaces. (by default, we have "default" workspace)
`terraform workspace show` - to display the space we are currently working in.
`terraform new <workspaceName>` - to create new workspace.
`terraform select <workspaceName>` - to select a workspace


```bash
terraform apply --var-file dev-tfvars
terraform workspace list 
terraform workspace select prod-env
terraform apply --var-file prod.tfvars

```

Same way the statefiles are created if we are using the backend block to S3 bucket.

#### Modules

For example, In Dev.env, I want to create `lb.tf` or in the Prod-env, I want to remove IGW and add S3.tf and rds.tf

- We use `modules` for the reusablility.

![alt text](files/image1.png)


Infra_Module/VPC_Module/
filename: vpc.tf

```hcl 
resource "aws_vpc" "vpcA"{
  cidr_block = var.VPCA-CIDR

  tags = {
    Name = "VPC-A"
  }
}

resource "aws_subnet" "subnet"{
  vpc_id = aws_vpc.vpcA.id
  cidr_block = var.subAIP
  tags = {
    Name = "SubA"
  }
}
```

filename: Dev-Env/provider.tf
```hcl
provider "aws"{
  access_key = ""
  secret_key = ""
  region = "ap-south-2"
}

module "vpc" {
  source = ./Infra_Module/VPC_Module
  VPCA-CIDR = 10.0.0.0/16
  subAIP = 10.0.1.0/24
}
```
![alt text](files/image2.png)

- We shouldn't provide the value in the raw code(infra_modules etc.)
- As the codes are in the different folder in the Modules. We can't call the ID's from `ReferenceType.ReferenceName` like `vpc_id = aws_vpc.VPCA.id`
- We can call it via the output block for example:
```hcl 
#filename: IGW_modules/igw.tf
resource "internet_gateway" "IGWA"{
  vpc_id = var.vpc_id
}


#filename: IGW_modules/variable.tf
variable "vpc_id" {}


#filename: VPC_Module/output.tf

output "Virtual_Private_id"{
  value = aws_vpc.VPCA.id
}
output "subnet_id"{
  value = aws_subnet.subnetA.id
}


#filename: DEV-env/provider.tf

provider "aws"{
  access_key = ""
  secret_key = ""
  region = "ap-south-2"
}

module "vpc" {
  source = ./Infra_Module/VPC_Module
  VPCA-CIDR = 10.0.0.0/16
  subAIP = 10.0.1.0/24
}

module "igw" {
  source = ./Infra_module/IGW_Module
  vpc_id = module.vpc.Virtual_Private_id #module.<moduleName>.<outputName>

```

- Always `initialize` the modules when new one is created


## 7. RDS using Secret Manager

After creating the RDS required resources using the terraform.

filename: secret.tf

```hcl
resource "aws_secretmanager_secret" "Rdsadmincred"{
  name = "Rdsadmincred"
}

resource "aws_secretmanager_secrets_version" "Rdsadmincred"{
  secret_id = aws_secretmanager_secret.Rdsadmincred.id
  secret_string = jsonencode(var.Rdsadmincred)

}

variable "Rdsadmincred"P{
  default = {
    username = "admin"
    password = "Password@123"
  }
  type = map(string)
}

locals{
  Rdsadmincred = jsondecode(
    aws_secretmanager_secret_version.Rdsadmincred.secret_string
  )
}

```

filename: rds.tf
```hcl
resource "aws_db_instance" "default{
  allocated_storage = 10
  db_name = "mydb"
  engine = "mysql"
  engine_version = "8.0"
  instance_class = "db.t3.micro"
  username = local.Rdsadmincred.username
  password = local.Rdsadmincred.password
  parameter_group_name = "default.mysql.0"
  skip_final_snapshot = true
}

```

 - secretmanager rotation
 - secretmanager random password


## 8. Provisioner in Terraform


#### Interview Points
- If we created an VPC via Terraforom and add a tag from AWS console. And if we rerun the same terraform code `terraform apply --auto-approve`. The Tag gets removed from the VPC.
- If we created an VPC via Terraform and create a subnet to that manually via AWS Console. And if we rerun the same terraform code `terraform apply --auto-approve`. Ths subnet doesn't get deleted as it is a different resource which isn't listed in the code. We can instead use data source block to know what all subnets are created.

#### How to create multiple subnet quickly using terraform


filename: network.tf
```hcl
resource "aws_vpc" "VPCA"{
  cidr_block = var.IPadd
  tags = {
    Name = "VPCA"
  }
}

resource "aws_subnet" "Subnetss"{
  count = length(var.subnet_cidr_block)
  vpc_id = aws_vpc.VPCA.id
  cidr_block = var.subnet_cidr_block[count.index]
}
```


filename: variable.tf
```hcl 
  variable "subnet_cidr_block"{
    type = list
    default = ["10.0.1.0/24","10.0.2.0/24","10.0.3.0/24"]
  }
```

#### Provisioner Terraform

 Terraform is usually a binary file. it can't execute by itself.

- Usually whatever code we write in the terraform `main.tf` this code utilizes `Provider plugins` to execute. 
  
- `Provider plugins` internally connect to the `SDK` (software development kit)
- From `SDK` it uses `RESTAPIs` and connect to the cloud (AWS, GCP, AZURE)

We use provisioner to copy the local files (some.sh or etc) to the remote machine(like EC2 Instance) while creating

List of provisioner that can be used to copy the local file to the EC2 instance via Terraform:
1. `file` - this provisioner paste the local file to the EC2 instance
2. `remote exec` - This provisioner execute commands in the remote server (EC2 Instance)
3. `local exec` - This provisioner execute commands in the local laptop 

For Linux VM, it uses `SSH` to copy/connect to the machine.
For Window VM, it uses `WINRM` to copy/connect to the machine.

Terraform is only partially configure mangaing tool..we usually use the Ansible as it is fully configure managing tool.

![alt text](files/image3.png)

- created all the required resources for ec2 and copy a key to the local repoistory as `somekey.pem` file
- Create a file `nginx.sh` or whatever as per your requirement

filename: nginx.sh
```bash
#!/bin/bash
sudo sudo 
apt update
apt install nginx -y

```

filename: ec2.tf
```hcl 

# 1. Setup the Security Group to allow SSH access
resource "aws_security_group" "allow_ssh" {
  name        = "allow_ssh"
  description = "Allow inbound SSH traffic for provisioning"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # Restrict this to your IP in production
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "ServerA"{
  ami = "ami-xxxxxxx"
  instance_type = "t3.micro"
  associate_public_ip_address = true
  key_name = "somekey"
  subnet_id = aws_subnet.subnet.id
}
  # The connection block tells the provisioner how to communicate with the instance
  connection {
    type        = "ssh"
    user        = "ubuntu" # Change to "ec2-user" for Amazon Linux / RHEL
    private_key = file("somekey.pem")
    host        = self.public_ip
  }

  # Copies a single file/folder
  provisioner "file" {
    source      = "nginx.sh"
    destination = "~/nginx.sh"
  }
  
  # Remote Execution 
  provisioner "remote-exec"{
    inline = [
     "bash ~/nginx.sh" 
    ]
  }
  
  # Local Execution
  provisioner "local-exec"{
    command = "echo 'Instance ${self.id} created with private IP ${self.private_id}' >> creation_log.txt"
  }
}

```

#### Critical Watchouts & Gotchas

• Permission Denied Errors: You cannot upload files directly into restricted directories (like /var/www/html or /etc/nginx/) because the file provisioner connects as a non-root user (e.g., ubuntu or ec2-user). Fix: Always upload files to a temporary directory like /tmp/ first. If you need to move them later, use a remote-exec provisioner running a sudo mv command.
• The Taint Behavior: If a file provisioner fails to copy your file (e.g., due to network timeouts or wrong SSH keys), Terraform will mark the entire resource as tainted. The next time you run terraform apply, Terraform will destroy and recreate that EC2 instance from scratch.
• Missing SCP Dependency: If you are using SSH connections, the remote target system must have the scp service binary installed, or the file upload workflow will fail.

#### Terraform taint & untaint & -replace

The terraform taint command marks a specific infrastructure resource in your state file as "damaged" or "degraded," forcing Terraform to destroy and recreate it during the next apply loop. It allows you to trigger a complete resource rebuild without making any changes to your actual .tf configuration files.
⚠️ Crucial Warning: The terraform taint command is deprecated as of `Terraform v0.15.2+`. You should use the -replace flag with terraform apply instead

`terraform apply -replace="aws_instance.web_server"` - To replace or retry the building the infrastruture with new settings.
`terraform taint <stateFileResource>` 
`terraform untaint <stateFileResource>`

## 9. Terraform For Each


### count

#### Why do we use count in terraform ?
- we use `count` to create resource with identical configuration
- count uses `list` datatype.

for example, EC2 instance in place of count, i give it 2, both EC2 instance get created with the same configurations.

### for each

_note:_ We cannot create availability zones.

- We use `for each`, to create resource which are non-identical configuration like cpu requirement for different EC2 Instances. 
- The advantages of `for each` is that we can write our own values.
- `for each` uses both `sets` & `map`

filename: ec2.tf
```hcl 

resource "aws_instance" "server"{
  for_each = var.instances

  ami = "ami-xxxxxx"
  instance_type = each.value.instance_type
  subnet_id = aws_subnet.public.id
  vpc_security_groups_ids = [
      aws_default_security_group.main.id
  ]
  key_name = "xyz"
  associate_public_ip_address = true
  depends_on = [
      aws_default_route_table.main
  ]
  tags = {
      Name = each.value.name
      Environment = each.key
  }
}

```

filename: variable.tf
```hcl 

variable "instances"{
  type = map(object({
      instance_type = string
      name = string
}))

default = {
  web = {
    instance_type = "t3.micro"
    name = "Web-server"
  }

  app = {
    instance_type = "t3.small"
    name = "app-server"
  }

  db = {
    instance_type = "t3.medium"
    name = "db-server"
  }

}}

```

filename: output.tf
```hcl

output "ec2_details"{

    value = {

        for name, instance in aws_instance.servers : name => {

            instance_id = instance.id
            instance_type = instance.instace_type
            public_ip = instance.public_ip
            private_ip = instance.private_ip
        }
    }
}

```
### drift

Whenever we create any resource via Terraform, the related information is stored in the statefile. And if we changed any value from the aws console manually like for example CPU. It will be showing as changes therefore it is called drift

- Created EC2 resource with t3.micro using the terraform code 
- now changed it to t3.small via GUI AWS Console 
- Terraform will detect the configuration change.And changes it back to t3.micro




### life cycle

- If you want terraform to ignore some of the manual changes you can use lifecycle to make it ignore that part.

filename: ec2.tf
```hcl 

resource "aws_instance" "server"{
  for_each = var.instances

  ami = "ami-xxxxxx"
  instance_type = each.value.instance_type
  subnet_id = aws_subnet.public.id
  vpc_security_groups_ids = [
      aws_default_security_group.main.id
  ]
  key_name = "xyz"
  associate_public_ip_address = true
  depends_on = [
      aws_default_route_table.main
  ]
  
  lifecycle {
      ignore_changes = [
          tags
      ]
      prevent_destory = true
      create_before_destroy = true
  }

}

```

`terraform destory -target aws_instances.servers` - You won't be able to destory it as we have added protection from lifeecycle.


### Steps:

1. **Create `main.tf` File:**

    ```hcl
    # terraform/main.tf
    provider "aws" {
      region = "eu-north-1"
    }

    resource "aws_vpc" "toye_vpc" {
      cidr_block = "10.0.0.0/16"
      tags = {
        Name = "TOYE-VPC"
      }
    }

    resource "aws_subnet" "public" {
      vpc_id     = aws_vpc.toye_vpc.id
      cidr_block = "10.0.1.0/24"
      availability_zone = "eu-north-1a"
      tags = {
        Name = "Public Subnet"
      }
    }

    resource "aws_subnet" "private" {
      vpc_id     = aws_vpc.toye_vpc.id
      cidr_block = "10.0.2.0/24"
      availability_zone = "eu-north-1a"
      tags = {
        Name = "Private Subnet"
      }
    }

    resource "aws_security_group" "web_sg" {
      vpc_id = aws_vpc.toye_vpc.id

      ingress {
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
        Name = "Web Security Group"
      }
    }

    resource "aws_instance" "web" {
      ami           = "ami-07c8c1b18ca66bb07"
      instance_type = "t3.micro"
      subnet_id     = aws_subnet.public.id
      security_groups = [aws_security_group.web_sg.id]

      tags = {
        Name = "Web Server"
      }
    }
    ```

2. **Create `variables.tf` File:**

    ```hcl
    # terraform/variables.tf
    variable "aws_region" {
      description = "The AWS region to deploy resources"
      default     = "eu-north-1"
    }

    variable "instance_type" {
      description = "EC2 instance type"
      default     = "t3.micro"
    }

    variable "vpc_cidr" {
      description = "CIDR block for the VPC"
      default     = "10.0.0.0/16"
    }

    variable "public_subnet_cidr" {
      description = "CIDR block for the public subnet"
      default     = "10.0.1.0/24"
    }

    variable "private_subnet_cidr" {
      description = "CIDR block for the private subnet"
      default     = "10.0.2.0/24"
    }
    ```

3. **Create `outputs.tf` File:**

    ```hcl
    # terraform/outputs.tf
    output "vpc_id" {
      description = "The ID of the VPC"
      value       = aws_vpc.toye_vpc.id
    }

    output "public_subnet_id" {
      description = "The ID of the public subnet"
      value       = aws_subnet.public.id
    }

    output "private_subnet_id" {
      description = "The ID of the private subnet"
      value       = aws_subnet.private.id
    }

    output "instance_id" {
      description = "The ID of the EC2 instance"
      value       = aws_instance.web.id
    }

    output "instance_public_ip" {
      description = "The public IP of the EC2 instance"
      value       = aws_instance.web.public_ip
    }
    ```

4. **Initialize and Deploy the Infrastructure:**

    - Initialize Terraform:

      ```sh
      terraform init
      ```

    - Plan the deployment:

      ```sh
      terraform plan
      ```

    - Apply the Terraform configuration:

      ```sh
      terraform apply
      ```
![image](https://github.com/user-attachments/assets/36b5a2ff-9872-47a5-9105-a684f53cf3a2)

![image](https://github.com/user-attachments/assets/f418fc49-467f-4ad7-9f48-196a8739170b)

![image](https://github.com/user-attachments/assets/fad82806-2c8f-434a-8819-eee33c2c0a9f)


5. **Commit the Terraform Configuration Files to GitHub:**

    ```sh
    git add terraform/
    git commit -m "Add Terraform configuration for AWS infrastructure"
    git push origin main
    ```
![image](https://github.com/user-attachments/assets/a19b679a-2082-41e4-8bdb-3263c0c35ffe)

[Previous: Step 3: Create a Simple Node.js Application](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-3:-Create-a-Simple-Node.js-Application) | [Next: Step 5: Continuous Integration (CI) with GitHub Actions](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-5:-Continuous-Integration-(CI)-with-GitHub-Actions)

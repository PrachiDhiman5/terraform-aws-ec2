# Terraform AWS EC2 Assignment

## 📌 Objective

The goal of this assignment is to understand the basics of Terraform and learn how to create AWS resources using Infrastructure as Code (IaC). In this project, an EC2 instance is created using Terraform.

---

## 🛠️ Tools & Technologies Used

* Terraform
* AWS CLI
* AWS EC2
* Git & GitHub

---

## 📁 Project Structure

```
terraform-ec2/
│── main.tf
│── README.md
│── .gitignore
```

---

## ⚙️ Setup & Execution Steps

### 1. Install Required Tools

* Installed Terraform from the official website
* Installed AWS CLI for authentication

---

### 2. Configure AWS CLI

Used IAM user credentials (not root user) for security.

Command used:

```
aws configure
```

Provided:

* Access Key
* Secret Key
* Region: ap-south-1
* Output format: json

---

### 3. Create Terraform Configuration File

Created a file named `main.tf` with the following configuration:

```
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "my_instance" {
  ami           = "ami-0f58b397bc5c1f2e8"
  instance_type = "t3.micro"

  tags = {
    Name = "Terraform-Student-Instance"
  }
}

output "instance_public_ip" {
  value = aws_instance.my_instance.public_ip
}
```

---

### 4. Initialize Terraform

```
terraform init
```

This step downloads required provider plugins.

---

### 5. Preview Changes

```
terraform plan
```

This shows what resources will be created before actual execution.

---

### 6. Create EC2 Instance

```
terraform apply
```

Typed `yes` when prompted.

Terraform successfully created the EC2 instance.

---

### 7. Output

After successful execution, Terraform displayed the public IP of the instance.

Example:

```
instance_public_ip = 13.201.xx.xxx
```

---

### 8. Verification

* Logged into AWS Console
* Switched to **ap-south-1 (Mumbai region)**
* Verified the EC2 instance was running

---

## ⚠️ Important Notes

* IAM user was used instead of root user for security reasons
* `t3.micro` instance type was used because `t2.micro` was not supported in this setup
* AWS resources are region-specific, so correct region selection is important

---

## 📦 Version Control

* Initialized Git repository
* Added `.gitignore` to exclude unnecessary files like:

  * `.terraform/`
  * `*.tfstate`
* Pushed project to GitHub

---

## 🧹 Cleanup (Post Evaluation)

To avoid AWS charges, the following command can be used:

```
terraform destroy
```

---

## 🎯 Conclusion

This assignment helped in understanding:

* How Terraform works
* How to provision cloud infrastructure using code
* Basic Terraform workflow: init → plan → apply
* Integration between Terraform and AWS

---

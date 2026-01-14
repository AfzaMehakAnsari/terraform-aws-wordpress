##  Project Overview

This project demonstrates how to use **Terraform** to provision AWS infrastructure and deploy **WordPress on an EC2 instance** using **Infrastructure as Code (IaC)**.
Terraform automates the creation, management, and deletion of AWS resources in a reliable and repeatable way.

---

##  Technologies Used

* Terraform
* AWS EC2
* AWS VPC
* Amazon Linux 2
* WordPress
* Apache Web Server
* MariaDB (MySQL)
* AWS CLI
* Git

---

##  Project Structure

```
terraform-aws-wordpress/
│── main.tf
│── variables.tf
│── terraform.tfvars
│── provider.tf
│── outputs.tf
│── README.md
```

---

##  Prerequisites

Before starting, make sure you have:

1. AWS Account
2. IAM User with EC2, VPC permissions
3. AWS CLI installed
4. Terraform installed
5. Git installed

###  Verify Installations

```bash
aws --version
terraform --version
git --version
```

---

##  Step 1: Configure AWS CLI

Configure AWS credentials using:

```bash
aws configure
```

You will enter:

* AWS Access Key ID
* AWS Secret Access Key
* Default region (e.g. `us-east-1`)
* Output format (`json`)

This step allows Terraform to authenticate with AWS.

---

##  Step 2: Initialize Terraform

```bash
terraform init
```

**What this does:**

* Downloads AWS provider
* Initializes Terraform working directory
* Prepares backend and plugins

---

##  Step 3: Validate Terraform Configuration

```bash
terraform validate
```

**Purpose:**

* Checks syntax
* Verifies configuration is correct
* Finds errors before deployment

---

##  Step 4: Preview Infrastructure Changes

```bash
terraform plan
```

**Purpose:**

* Shows what AWS resources will be created
* No resources are created at this stage
* Helps avoid mistakes before applying

---

##  Step 5: Create AWS Infrastructure

```bash
terraform apply
```

* Review the plan
* Type `yes` to confirm

Terraform will now:

* Create VPC
* Create Subnet
* Attach Internet Gateway
* Configure Security Groups
* Launch EC2 instance
* Install WordPress automatically

---

##  Step 6: Access WordPress Website

After successful deployment:

* Copy the **EC2 Public IP**
* Open browser and visit:

```
http://<EC2_PUBLIC_IP>/wordpress
```

Complete WordPress setup from the browser.

---

##  Step 7: Destroy Infrastructure (Very Important)

To avoid AWS charges:

```bash
terraform destroy
```

Type `yes` when prompted.

This will delete **all AWS resources** created by Terraform.

---

##  Key Learning Outcomes

* Terraform workflow (init → validate → plan → apply → destroy)
* AWS Infrastructure as Code
* EC2 automation
* Secure cloud deployment
* Cost management using destroy command

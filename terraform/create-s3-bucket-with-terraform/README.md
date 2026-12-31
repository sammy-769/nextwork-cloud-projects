<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Create S3 Buckets with Terraform

**Project Link:** [View Project](https://nextwork.ai/projects/10d3e52a-a2ad-597e-9e1c-33526bde77ba)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I will install and configure Terraform, set up my AWS credentials in the terminal, and learn how to use Terraform to create and manage S3 buckets and upload files to them.

### ✍️ What are we doing in this step?

In this step, I downloaded and installed Terraform, then verified the installation to make sure it was working correctly.

### Tools and concepts

I learnt how to use Terraform for Infrastructure as Code (IaC), configure AWS credentials using the AWS CLI, and manage AWS resources through Terraform configuration files. I also learnt about Terraform providers, resource blocks, `terraform init`, `terraform plan` and `terraform apply`, as well as creating S3 buckets and uploading objects using Terraform.

### Project reflection

Approximately 1.5 hours.

I chose to do this project to get practical experience with Terraform and understand how to manage AWS infrastructure using code instead of manually creating resources through the AWS Console. I also wanted to take my first steps towards learning Infrastructure as Code.

## Introducing Terraform

Terraform is an open-source Infrastructure as Code (IaC) tool by HashiCorp. It allows me to define, create and manage infrastructure using configuration files instead of setting everything up manually. It supports cloud providers such as AWS, Azure and Google Cloud.

Infrastructure as Code (IaC) is the practice of creating and managing infrastructure using code or configuration files instead of setting up resources manually. It makes infrastructure easier to automate, repeat, update and manage consistently.

### ✍️ What are we doing in this step?

In this step, I created a project directory and set up the main Terraform configuration file to define and manage my AWS infrastructure.

`main.tf` is the main Terraform configuration file where I define the AWS resources and infrastructure I want Terraform to create and manage. It contains Terraform code written in HCL (HashiCorp Configuration Language).

### ✍️ What are we doing in this step?

In this step, I added Terraform configuration code to `main.tf` to define the AWS resources I wanted to create and manage.

![Introducing Terraform](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_9i0j1k2l)

## Configuration files

The configuration is structured into separate blocks, each describing a specific part of the infrastructure. This makes the code easier to read, organise, update and manage.

### My main.tf configuration has three blocks

Provider block: Specifies AWS as the cloud provider and sets the region to eu-north-1.

S3 bucket resource block: Defines the S3 bucket Terraform will create, including its name.

Public access block: Configures the bucket to block all forms of public access, helping keep its contents private.

![Configuration files](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_ljvh9876)

## Customizing my S3 Bucket

The official Terraform documentation explains how to create and manage S3 buckets using the `aws_s3_bucket` resource. It provides configuration examples, supported arguments, available attributes and instructions for importing existing buckets. It is a useful reference when writing and understanding Terraform configurations.

I added an `Environment` tag to my S3 bucket and set its value to `Dev`. This helps identify the bucket as a development resource and makes it easier to organise and manage AWS resources.

### ✍️ What are we doing in this step?

In this step, I initialized Terraform to download the required provider plugins and prepare the project. I then planned the infrastructure changes to preview which AWS resources Terraform would create or modify before applying them.

![Customizing my S3 Bucket](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_ffe757cd3)

## Terraform commands

`terraform init` initializes the Terraform project by downloading the required provider plugins and preparing the working directory for running Terraform commands.

`terraform plan` previews the changes Terraform will make to your infrastructure. It shows which resources will be created, updated or destroyed without actually applying those changes.

### ✍️ What are we doing in this step?

In this step, I installed the AWS CLI, generated AWS access keys and configured the CLI with my credentials so Terraform could authenticate with my AWS account.

![Terraform commands](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_3g4h5i6j)

## AWS CLI and Access Keys

I got this error because Terraform could not find valid AWS credentials to authenticate with my account. I needed to configure my AWS access key and secret access key using the AWS CLI so Terraform could access AWS resources.

The AWS CLI (Command Line Interface) is a tool that allows me to interact with and manage AWS services directly from my terminal using commands instead of the AWS Management Console.

I installed the AWS CLI on my local PC and ran `aws configure`, which asked for an access key ID and secret access key. These credentials allow the CLI to authenticate with my AWS account and make authorised API requests. I created the access keys through IAM in the AWS Console and used them to configure the CLI so Terraform could communicate with AWS.

### ✍️ What are we doing in this step?

In this step, I applied my Terraform configuration to create the S3 bucket in AWS. I then checked the AWS Console to verify that the bucket had been created successfully.

![AWS CLI and Access Keys](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_7j8k9l0m)

## Lanching the S3 Bucket

I ran `terraform apply` which executes the planned changes and creates, updates or deletes AWS resources according to the configuration in my Terraform files.

1. **`terraform init`:** Initialises the project and downloads the required providers.
2. **`terraform plan`:** Previews the infrastructure changes Terraform intends to make.
3. **`terraform apply`:** Applies those changes to AWS and creates or manages the resources.

These commands work together to prepare, review and apply infrastructure changes safely.

![Lanching the S3 Bucket](https://nextwork.ai/sammy769/uploads/10d3e52a-a2ad-597e-9e1c-33526bde77ba_1q2w3e4r)

## Uploading an S3 Object

I added a new `aws_s3_object` resource block to tell Terraform to upload a local file to my S3 bucket. This allows Terraform to manage not only the bucket but also the objects stored inside it.

**Code explanation:**

- `aws_s3_object`: Defines an S3 object that Terraform will manage.
- `"image"`: The local name Terraform uses to identify this resource.
- `bucket`: Specifies the destination bucket using a reference to the bucket created earlier.
- `key`: Sets the object's name in S3 (`image.png`).
- `source`: Specifies the path of the local file to upload (`image.png`).

I needed to run `terraform apply` again because I had updated my configuration to include a new S3 object resource. Running it applies the new changes and uploads the local file to my S3 bucket.

I opened my S3 bucket in the AWS Console and checked its objects. I found `image.png` in the bucket, confirming that Terraform had successfully uploaded the file.

![](https://nextwork.ai/sammy769/uploads/img_1798701626216_32f81617.png)

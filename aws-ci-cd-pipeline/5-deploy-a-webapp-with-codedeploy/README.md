<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Deploy a Web App with CodeDeploy

**Project Link:** [View Project](https://nextwork.ai/projects/836cda66-f725-5082-bdb3-0152b1d7a61b)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I will launch a new EC2 instance for my development environment using AWS CloudFormation. I will also work with deployment scripts and use AWS CodeDeploy to deploy my web application and troubleshoot any errors along the way.

### ✍️ What are we doing in this step?

In this step, I launched an EC2 instance using AWS CloudFormation and configured its network settings. This helped me understand Infrastructure as Code (IaC) and how AWS resources can be created and managed automatically using templates instead of configuring everything manually.

### Key tools and concepts

I learnt how to use AWS CloudFormation to provision infrastructure as code, AWS CodeDeploy to automate application deployments, and deployment scripts to install dependencies and manage services. I also learnt about appspec.yml, IAM roles and permissions, EC2 tags, deployment groups, deployment revisions, automatic rollbacks and troubleshooting failed deployments. This project also helped me understand the importance of disaster recovery and keeping applications available during deployment failures.

### Project reflection

More than 4 hours. I completed it over two days.

### ✅ Why did you do this project today?

I chose this project to gain practical experience with AWS CodeDeploy and understand how applications are deployed to EC2 instances. I also wanted to learn how to troubleshoot deployment failures, recover from errors and understand how rollbacks help minimise downtime in production environments.

Tomorrow.

## Deployment Environment

I launched a new EC2 instance to use as a production environment for my web application. Unlike my previous development instance, this one was intended to run the application that users would access. Keeping development and production environments separate helps prevent unfinished code or new features from affecting the live application.

I used AWS CloudFormation, which is an Infrastructure as Code (IaC) service that allows me to create and manage AWS resources using templates instead of configuring them manually.

And For my EC2 instance's security group, I allowed HTTP traffic from my IP address so that I could access the web application through a browser while restricting access from other IP addresses.

The CloudFormation template creates several AWS resources:

- **EC2 instance (t3.micro):** Provides the server to run my web application.
- **VPC:** Creates an isolated network for the resources.
- **Subnet:** Provides a section of the VPC where the EC2 instance is launched.
- **Internet Gateway:** Allows communication between the VPC and the internet.
- **Security Group:** Controls inbound and outbound traffic to the EC2 instance.
- **IAM Role:** Gives the EC2 instance the permissions it needs.

The IAM role includes two policies:

- `AmazonS3ReadOnlyAccess`: Allows the instance to read and download objects from Amazon S3 without modifying or deleting them.
- `AmazonSSMManagedInstanceCore`: Allows AWS Systems Manager to manage and connect to the EC2 instance without requiring SSH access.

These resources work together to provide the instance with a network, security controls and the necessary permissions to run the application.

### ✍️ What are we doing in this step?

In this step, I created deployment scripts to install the application's dependencies and start or stop the server. I also created an `appspec.yml` file to tell CodeDeploy how to manage the deployment process and updated `buildspec.yml` to include the deployment files in the build artifact.

![Deployment Environment](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_val-5)

## Deployment Scripts

Scripts are files containing a series of commands that automate tasks. Instead of running each command manually, I can execute a script to perform multiple tasks automatically.

This script `install_dependencies.sh` installs Apache Tomcat and HTTP Server (Apache), which are needed to run and serve my Java web application. It also creates an Apache virtual host configuration that acts as a reverse proxy, forwarding incoming HTTP requests on port 80 to my application running on Tomcat on port 8080.

The `start_server.sh` script starts the Tomcat and Apache HTTP Server services using `systemctl`. It also enables both services so they automatically start whenever the EC2 instance reboots. This ensures that my web application and web server are running and available.

The `stop_server.sh` script checks whether Apache HTTP Server (`httpd`) and Tomcat are running using `pgrep`. If either service is running, it stops it using `systemctl`. This ensures that the existing services are stopped before CodeDeploy installs or updates the application.

## appspec.yml

`appspec.yml` is a configuration file used by AWS CodeDeploy to manage the deployment process. It specifies where to copy the application files and which scripts to run at different stages:

- **BeforeInstall:** Installs dependencies.
- **ApplicationStop:** Stops existing services.
- **ApplicationStart:** Starts Tomcat and Apache.

It also defines script timeouts and permissions (running as root).

I updated the `artifacts` section in `buildspec.yml` to include `appspec.yml` and all the deployment scripts alongside the `.war` file. This ensures that CodeBuild packages all the files CodeDeploy needs into the build artifact.

### ✍️ What are we doing in this step?

In this step, I created a CodeDeploy application to manage the deployment of my web application. I also created a deployment group to define the deployment settings and targets. Finally, I configured the necessary IAM permissions to allow CodeDeploy to access the required AWS resources.

![appspec.yml](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_val-12)

## Setting Up CodeDeploy

- **CodeDeploy application:** Represents the application I want to deploy. It acts as a container for organising deployments.
- **Deployment group:** Defines how and where the application is deployed, including the target EC2 instances and deployment settings.

**In simple terms:** The application is *what* I want to deploy, while the deployment group defines *where and how* I deploy it.

CodeDeploy needs an IAM service role to get permission to access and manage AWS resources during deployments. These permissions allow it to interact with EC2 instances, retrieve application artifacts from S3, manage Auto Scaling groups and send logs to CloudWatch.

I used EC2 tags to help CodeDeploy identify which instances should receive the deployment. My CloudFormation template tagged the EC2 instance with `role: webserver`, so CodeDeploy uses this tag to find the correct target.

Tags also make targeting more flexible, as new instances with the same tag can be included in future deployments, and make resources easier to identify and manage.

![Setting Up CodeDeploy](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_val-18)

## Deployment configurations

Deployment configurations control how CodeDeploy rolls out an application across the target instances.

There are three common options:

- **AllAtOnce:** Deploys to all instances simultaneously. Fastest, but riskier.
- **OneAtATime:** Deploys to one instance at a time, allowing checks before moving to the next.
- **HalfAtATime:** Deploys to half of the instances at a time.

I selected **AllAtOnce** because my project has only one EC2 instance, so there was no need for a slower deployment strategy.

### ✍️ What are we doing in this step?

In this step, I created a CodeDeploy deployment to deploy my web application to the EC2 instance. I then monitored the deployment process and planned to access the application through a browser to verify that it was running correctly.

The CodeDeploy Agent is software installed on an EC2 instance that communicates with AWS CodeDeploy. It receives deployment instructions, downloads application files from S3 and runs the deployment scripts defined in `appspec.yml`.

![Deployment configurations](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_val-20)

## Success!

A CodeDeploy deployment is the process of releasing an application to target instances. CodeDeploy retrieves the build artifacts, follows the instructions in `appspec.yml` and runs the deployment scripts to install and start the application.

A **revision location** is the place where CodeDeploy retrieves the application files needed for deployment.

In my project, the revision is stored in an **Amazon S3 bucket** as a ZIP file containing the application (`.war`), `appspec.yml` and deployment scripts.

CodeDeploy downloads this revision from S3 and uses its contents to deploy the application to my EC2 instance.

I initially encountered an error because CodeDeploy was retrieving an older build artifact from S3, which did not contain the `appspec.yml` file. I rebuilt the project in CodeBuild and then retried the deployment. To verify that it worked, I copied the EC2 instance's public IPv4 DNS address into my browser. The web server loaded successfully, confirming that the deployment was successful.

![Success!](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_val-27)

## Disaster Recovery

I intentionally introduced a typo in `stop_server.sh` by changing `systemctl` to `systemctll`. I also added `set -e`, which makes the script exit immediately when a command fails. This caused the script to fail during deployment. I introduced this controlled error to observe how CodeDeploy handles deployment failures and practise recovering the application. It was a safe way to simulate a deployment problem without deliberately changing the application's code.

I enabled automatic rollbacks so that if a deployment failed, CodeDeploy could restore the previous successful revision. This helps minimise downtime and keeps the application available. Instead of leaving the application in a broken state, I could quickly return to a working version and investigate the problem separately.

In a production environment, I would implement automatic rollbacks to restore the last successful application version whenever a deployment fails. However, in this project, my automatic rollback also failed because CodeDeploy retrieved the same broken revision from the S3 bucket.

To recover, I would first manually fix `stop_server.sh` by correcting the `systemctll` typo back to `systemctl`. I would then rebuild the project in CodeBuild and deploy the corrected artifact.

![Disaster Recovery](https://nextwork.ai/sammy769/uploads/836cda66-f725-5082-bdb3-0152b1d7a61b_rollback-validation-upload)

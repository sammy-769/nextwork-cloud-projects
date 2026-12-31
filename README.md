# NextWork AWS Cloud Projects

[![AWS](https://img.shields.io/badge/AWS-Cloud%20Projects-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![NextWork](https://img.shields.io/badge/Learning-NextWork-7B61FF)](https://nextwork.ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A collection of hands-on AWS projects completed as part of my journey toward becoming an AWS Cloud Engineer. Each project documents the implementation, AWS services used, screenshots, troubleshooting notes, and lessons learned.

The repository includes 26 guided projects covering networking, CI/CD, serverless applications, databases, security, and infrastructure as code.

## Projects

### Networking and Amazon VPC

Build and test a secure virtual network environment on AWS.

| Project | Topics |
| --- | --- |
| [Build a VPC](amazon-vpc/1-build-a-vpc/) | VPC, subnets, routing, and network isolation |
| [VPC Traffic Flow and Security](amazon-vpc/2-vpc-traffic-flow-and-security/) | Route tables, security groups, and network ACLs |
| [Create a Private Subnet](amazon-vpc/3-creating-a-private-subnet/) | Private subnet design and internet isolation |
| [Launch VPC Resources](amazon-vpc/4-launching-vpc-resources/) | EC2 placement, networking, and resource configuration |
| [Test VPC Connectivity](amazon-vpc/5-testing-vpc-connectivity/) | Connectivity testing and troubleshooting |
| [VPC Peering](amazon-vpc/6-vpc-peering/) | Cross-VPC communication and peering routes |
| [Monitor VPC Traffic with Flow Logs](amazon-vpc/7-vpc-monitoring-with-flow-logs/) | VPC Flow Logs and CloudWatch monitoring |
| [Access S3 from a VPC](amazon-vpc/8-access-s3-from-a-vpc/) | Private S3 access and network routing |
| [VPC Endpoints](amazon-vpc/9-vpc-endpoints/) | Gateway and interface endpoints |

### CI/CD and DevOps

Provision compute, connect source control, build packages, deploy applications, and automate delivery.

| Project | Topics |
| --- | --- |
| [Set Up a Web App in the Cloud](aws-ci-cd-pipeline/1-set-up-a-web-app-in-the-cloud/) | EC2, SSH, Java, Maven, and VS Code |
| [Connect a GitHub Repository with AWS](aws-ci-cd-pipeline/2-connect-a-github-repo-with-aws/) | GitHub integration and AWS CodeStar Connections |
| [Secure Packages with CodeArtifact](aws-ci-cd-pipeline/3-secure-packages-with-codeartifact/) | Artifact repositories and package management |
| [Continuous Integration with CodeBuild](aws-ci-cd-pipeline/4-continuous-intergration-with-codebuild/) | Build automation and the `buildspec.yml` workflow |
| [Deploy a Web App with CodeDeploy](aws-ci-cd-pipeline/5-deploy-a-webapp-with-codedeploy/) | EC2 deployments, application groups, and revisions |
| [Build a CI/CD Pipeline with AWS](aws-ci-cd-pipeline/6-build-a-cicd-pipeline-with-aws/) | CodePipeline orchestration and continuous delivery |

### Three-Tier Serverless Web Application

Connect a globally delivered presentation tier to serverless application logic and a NoSQL data tier.

| Project | Topics |
| --- | --- |
| [Build a Three-Tier Web App](three-tier-web-app/build-a-three-tier-web-app/) | S3, CloudFront, Lambda, API Gateway, and DynamoDB |
| [API with API Gateway and Lambda](three-tier-web-app/api-with-apigateway-and-lambda/) | REST API methods, Lambda proxy integration, and CORS |
| [Fetch Data with AWS Lambda](three-tier-web-app/fetch-data-with-aws-lambda/) | Lambda functions and DynamoDB queries |
| [Website Delivery with CloudFront](three-tier-web-app/website-delivery-with-cloudfront/) | Static website hosting and global content delivery |

### Databases

Create and manage a fully managed NoSQL database using DynamoDB and the AWS CLI.

| Project | Topics |
| --- | --- |
| [Load Data into DynamoDB](databases/load-data-into-dynamodb/) | Tables, capacity modes, CloudShell, and batch writes |
| [Query Data with DynamoDB](databases/query-data-with-dynamodb/) | Primary keys, partition keys, sort keys, and queries |

### Security

Practise secret management, encryption, threat detection, monitoring, and audit trails.

| Project | Topics |
| --- | --- |
| [Build a Security Monitoring System](security/build-a-security-monitoring-system/) | CloudTrail, CloudWatch Logs, SNS, and metric filters |
| [Encrypt Data with KMS](security/encrypt-data-with-kms/) | AWS KMS keys, encryption, and key policies |
| [Secure Secrets with Secrets Manager](security/secure-secrets-with-secrets-manager/) | Secret creation, retrieval, rotation, and access |
| [Threat Detection with GuardDuty](security/threat-detection-with-guardduty/) | GuardDuty findings and threat detection |

### Infrastructure as Code

Define AWS resources in configuration files and manage them through Terraform.

| Project | Topics |
| --- | --- |
| [Create S3 Buckets with Terraform](terraform/create-s3-bucket-with-terraform/) | Terraform setup, AWS credentials, S3, providers, and state |

## Repository Structure

```text
amazon-vpc/             Amazon VPC networking and connectivity projects
aws-ci-cd-pipeline/     AWS build, deployment, and delivery projects
databases/              Amazon DynamoDB projects
security/               AWS security and monitoring projects
terraform/              Infrastructure as Code projects
three-tier-web-app/     Serverless application architecture projects
```

Each project folder contains a `README.md` with:

- The project objective and AWS services used
- Step-by-step implementation notes
- Architecture diagrams or screenshots
- Commands and configuration concepts
- Troubleshooting observations
- Reflections and lessons learned

## How to Use This Repository

1. Choose a project from the index above.
2. Open the project's `README.md`.
3. Review the AWS services and concepts before provisioning resources.
4. Use your AWS account and an appropriate region to complete the guided steps.
5. Record any differences, fixes, or follow-up experiments in the project notes.

> [!IMPORTANT]
> The projects use real AWS resources. Some resources may be outside the AWS Free Tier and can incur charges. Stop or delete test resources when a project is complete, and monitor AWS billing alerts.

## Skills Demonstrated

- AWS networking and VPC security
- Identity and access management
- EC2, serverless compute, and managed databases
- CI/CD with CodePipeline, CodeBuild, and CodeDeploy
- Infrastructure as Code with Terraform
- Cloud monitoring and threat detection
- CORS, API integration, caching, and connectivity troubleshooting
- Technical documentation and infrastructure architecture

## About NextWork

These projects are guided learning exercises from [NextWork](https://nextwork.ai/). The implementation notes reflect my hands-on experience completing each exercise and are intended as learning records, not a replacement for official AWS documentation.

## Author

**Sammy Shah Saleh**

- GitHub: [@sammy-769](https://github.com/sammy-769)

## License

This repository is licensed under the [MIT License](LICENSE).

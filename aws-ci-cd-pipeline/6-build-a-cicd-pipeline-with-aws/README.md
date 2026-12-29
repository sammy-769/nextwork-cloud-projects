<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a CI/CD Pipeline with AWS

**Project Link:** [View Project](https://nextwork.ai/projects/7ade5e2f-0020-55fb-9bba-abede6ce1de9)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I will create and run an AWS CodePipeline to automate the CI/CD process. I will learn how to connect the different stages of the pipeline, automate application deployments and roll back deployments if something goes wrong.

### ✍️ What are you doing in this step and why?

In this step, I started creating a new pipeline in AWS CodePipeline to automate the application's build and deployment process.

### Key tools and concepts

I learnt how to use AWS CodePipeline to automate the CI/CD process by connecting GitHub, CodeBuild and CodeDeploy. I also learnt about pipeline stages, execution modes, webhook events, service roles, automated deployments and rollbacks. Most importantly, I saw how a code change could be automatically built, tested and deployed, and how a rollback could restore a previous working version.

### Project reflection

This project took me approximately 2.5 hours.

I chose to do this project to understand how the different AWS DevOps services work together in a complete CI/CD pipeline. I wanted to gain practical experience with automated deployments, monitor pipeline executions and learn how to recover from deployment problems using rollbacks.

### ⭐️ Well done on completing the 7 Day DevOps challenge!

I would love to see more Infrastructure as Code (IaC) projects and series, especially using AWS CloudFormation and Terraform. Overall, I am already having a great learning experience with NextWork. The projects are practical, easy to follow and help me build real-world skills. I think NextWork is already doing a great job!

## Starting a CI/CD Pipeline

AWS CodePipeline is a fully managed CI/CD service that automates the software release process by connecting stages such as source, build, test and deployment. It works with services like GitHub, CodeBuild and CodeDeploy to deliver code changes automatically.

Execution mode determines how CodePipeline handles multiple pipeline runs:

- **Superseded:** Newer executions replace older ones that are still running.
- **Queued:** New executions wait until the current one finishes.
- **Parallel:** Multiple executions run independently at the same time.

CodePipeline has a service role so it can securely access and manage other AWS services needed to run the pipeline, such as CodeBuild, CodeDeploy and S3. The role grants it the necessary permissions without using a user's personal credentials.

### ✍️ What are you doing in this step and why?

In this step, I connected CodePipeline to my GitHub repository and branch, my CodeBuild project and my CodeDeploy deployment group. I also configured webhook events so that changes pushed to GitHub could automatically trigger the pipeline.

![Starting a CI/CD Pipeline](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_gdnhtm)

## CI/CD Stages

My CI/CD pipeline has three main stages that work together to automate the process of delivering application updates, from retrieving the source code to deploying the finished application.

1. **Source:** Retrieves the application code from my GitHub repository.
2. **Build:** Uses CodeBuild to compile the code, run tests and create a build artifact.
3. **Deploy:** Uses CodeDeploy to deploy the build artifact to my EC2 instance.

CodePipeline provides an overview of each stage, including its status, the AWS service responsible for running it and its execution details. It also shows the source commit information, execution ID and available retry options. This helps me monitor the pipeline, understand what happened at each stage and troubleshoot problems if a stage fails.

### ✍️ What are you doing in this step and why?

In this step, I made a change to the application code, committed it and pushed it to GitHub to test whether the webhook automatically triggered CodePipeline.

![CI/CD Stages](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_fbdetger)

## Source Stage

The default branch tells CodePipeline which GitHub branch to monitor for code changes. When new changes are pushed to that branch, CodePipeline can automatically start a new pipeline execution.

Webhook events notify CodePipeline when changes are pushed to GitHub. This automatically triggers the pipeline, allowing code changes to be built, tested and deployed without manually starting each run.

![Source Stage](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_sergt)

## Build Stage

`SourceArtifact` contains the source code retrieved from GitHub. CodeBuild uses it as the input for the build stage to compile the application, run tests and create a build artifact.

![Build Stage](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_j1k2l3m4)

## Deploy Stage

I configured the Deploy stage to use AWS CodeDeploy. I selected the application `nextwork-devops-cicd` and the deployment group `nextwork-devops-cicd-deploymentgroup` to deploy the build artifact to my EC2 instance. I also enabled automatic rollbacks if the deployment stage failed.

### ✍️ What are you doing in this step and why?

In this step, I completed the pipeline setup and started its first execution to see how the different stages worked together to build and deploy my application automatically.

![Deploy Stage](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_m4n5o6p7)

## Success!

I added a new paragraph to `index.jsp` to display a message confirming that the latest changes had been deployed to production through CodePipeline. I then committed and pushed the change to GitHub to trigger the pipeline.

The pipeline automatically detected the change pushed to GitHub and started running all three stages in sequence: Source, Build and Deploy. Each stage completed successfully without requiring me to start the pipeline manually.

After the pipeline finished successfully, I refreshed my web application in the browser and saw the new paragraph displayed on the page. This confirmed that CodePipeline had automatically built and deployed my latest changes from GitHub to the EC2 instance.

![Success!](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_e1f2g3h4)

## Testing the Pipeline

In a project extension, I initiated a rollback in the Deploy stage because this is where the application is released to the production environment. Rollbacks are important because they allow us to return to a previous working version if a new deployment causes problems, helping minimise downtime and keep the application available to users.

The Source and Build stages were unaffected because the rollback only applied to the Deploy stage. The source code in GitHub and the build artifact created by CodeBuild remained unchanged. Only the deployed application version was restored to the previous working revision.

After the rollback, I refreshed my web application and noticed that the new paragraph was gone. This confirmed that the previous version of the application had been successfully restored.

![Testing the Pipeline](https://nextwork.ai/sammy769/uploads/7ade5e2f-0020-55fb-9bba-abede6ce1de9_sdfgsdfgdf)

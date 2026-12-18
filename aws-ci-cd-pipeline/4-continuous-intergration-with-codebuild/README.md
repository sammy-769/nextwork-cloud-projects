<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Continuous Integration with CodeBuild

**Project Link:** [View Project](https://nextwork.ai/projects/92664c9b-5395-50c5-82bc-e72e574a6140)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

In this project, I will create and configure an AWS CodeBuild project, connect it to my GitHub repository, define the build process using a `buildspec.yml` file, and automate the testing of my Java web application.

### ✍️ What are you doing in this step and why?

In this step, I started the EC2 instance that I had stopped yesterday. I reused the existing instance because I had not deleted the resources from my previous project, so there was no need to launch a new one.

### ✍️ What are you doing in this step and why?

In this step, I checked my existing AWS CodeArtifact repository to make sure it was still working correctly and that my packages and dependencies were available. Everything looked fine, so I could continue with the next step.

### ✍️ What are you doing in this step and why?

In this step, I created a new AWS CodeBuild project to automate the build and testing process of my Java web application as part of a CI/CD pipeline.

### Key tools and concepts

I learnt how to use AWS CodeBuild to automate the build and testing processes of a Java web application. I also learnt about CodeConnections, IAM service roles and permissions, buildspec.yml, build artifacts, Amazon S3 and CloudWatch Logs. Additionally, I learnt how to integrate a simple test script into the build process.

### Project reflection

2.5 hours.

### ✅ Why did you do this project today?

I chose this project to understand how automated building and testing work in a CI/CD pipeline. I wanted to gain practical experience with CodeBuild and learn how to detect problems early through automated tests.

Today.

## Setting up a CodeBuild Project

CI (Continuous Integration) is a software development practice where developers regularly integrate their code changes into a shared repository. Each time new changes are pushed, an automated process can build the application and run tests to detect problems early.

A CI service is a tool that automates this process. It can retrieve source code from a repository, build the application, run tests and report whether the process succeeded or failed.

AWS CodeBuild is a CI service. It can connect to repositories such as GitHub, follow build instructions defined in a `buildspec.yml` file, compile applications and run automated tests.

The **source** tells CodeBuild where to retrieve the application's code. I selected GitHub because that's where I stored my Java web application. CodeBuild can also retrieve source code from services such as CodeCommit, Bitbucket and Amazon S3.

### ✍️ What are you doing in this step and why?

In this step, I set up a connection between my AWS account and GitHub using AWS CodeConnections so that CodeBuild could securely access my GitHub repository and retrieve my application's source code.

![Setting up a CodeBuild Project](https://nextwork.ai/sammy769/uploads/92664c9b-5395-50c5-82bc-e72e574a6140_fewgrhte)

## Connecting CodeBuild with GitHub

A **GitHub App** is recommended because it provides a simpler and more secure connection without requiring me to manage tokens or keys directly. Unlike personal access tokens, which need manual management and rotation, GitHub Apps reduce this operational effort. OAuth apps offer another option but require more configuration.

AWS CodeConnections established a secure connection between my AWS account and GitHub, allowing CodeBuild to access my GitHub repository and retrieve my application's source code.

### ✍️ What are you doing in this step and why?

In this step, I configured CodeBuild's environment settings and selected Amazon S3 to store the build artifacts produced by the build process. This allows me to keep the packaged application in S3 so it can be used in later deployment stages.

![Connecting CodeBuild with GitHub](https://nextwork.ai/sammy769/uploads/92664c9b-5395-50c5-82bc-e72e574a6140_a7c98e2d)

## CodeBuild Configurations

### Environment

I selected EC2 for compute instead of Lambda because it provides a familiar build environment. I chose a managed image to keep the setup simple, selected container as the running mode and Amazon Corretto 8 as the environment image because my application uses Java 8.

### Artifacts

I created an S3 bucket to store the build artifacts, which are the output files produced by CodeBuild after building my application. These files are important because they contain the packaged application that can be used in later stages of the CI/CD pipeline, such as deployment.

### Packaging

Packaging build artifacts as a ZIP file makes it easier to store, transfer and distribute the application's output as a single file. It also makes the artifact convenient to use in later CI/CD stages.

### Monitoring

I enabled CloudWatch Logs so that CodeBuild could automatically record build activity, including commands, errors and test results. These logs help me monitor the build process and troubleshoot problems if something goes wrong.

### ✍️ What are you doing in this step and why?

In this step, I started my first build in AWS CodeBuild to build and test my Java web application. I would also troubleshoot any build failures by adding a `buildspec.yml` file to my GitHub repository to define the build instructions.

## buildspec.yml

My first build failed because my source code repository did not contain a `buildspec.yml` file, so CodeBuild could not find the instructions needed to run the build process.

The `buildspec.yml` file defines the instructions CodeBuild follows during the build process. Each phase has a specific purpose:

- **install:** Sets up the required runtime environment. Here, it specifies Java 8 (Corretto 8).
- **pre_build:** Runs preparation commands before building. Here, it retrieves an authorisation token from AWS CodeArtifact so Maven can access the required dependencies.
- **build:** Runs the main build commands. Here, `mvn clean install` cleans the previous build, compiles the application, runs tests and installs the resulting package.
- **post_build:** Runs commands after the main build. Here, it confirms the build completion and runs Maven's package goal to package the application.
- **artifacts:** Specifies which output files CodeBuild should save. Here, it selects the `.war` file from the `target` directory for storage in S3.

**In simple terms:** These phases organise the build process into preparation, building, finishing and collecting the final output.

### ✍️ What are you doing in this step and why?

In this step, I re-ran the build process in CodeBuild. When the second build failed, I troubleshot the issue by updating the IAM service role permissions to allow CodeBuild to access AWS CodeArtifact. After fixing the permissions, I ran the build again and verified that it completed successfully.

![buildspec.yml](https://nextwork.ai/sammy769/uploads/92664c9b-5395-50c5-82bc-e72e574a6140_35588a47)

## Success!

My second build failed because CodeBuild's IAM service role did not have the required permissions to access AWS CodeArtifact. I fixed this by granting the necessary permissions to its role through IAM.

I resolved the error by attaching a new IAM policy called `codeartifact-nextwork-consumer-policy` to the CodeBuild service role. This policy granted CodeBuild the necessary permissions to retrieve an authorisation token and read packages and dependencies from my CodeArtifact repository.

After the build succeeded, I checked my S3 bucket to verify that the build artifact had been created successfully. I found the ZIP file named `nextwork-devops-cicd-artifact`. This confirmed that CodeBuild had successfully built my application and uploaded the packaged artifact to S3.

![Success!](https://nextwork.ai/sammy769/uploads/92664c9b-5395-50c5-82bc-e72e574a6140_d9cc6191)

## Automating Testing

As part of this secret mission, I also wanted to automate testing. I created a simple test script for my Java web application and triggered another build in CodeBuild to see whether the tests would run automatically.

My test script verifies three things:
1. Checks whether the `src` directory exists.
2. Checks whether `index.jsp` exists in `src/main/webapp`.
3. Runs a simple validation test that always passes.

If either of the first two checks fails, the script exits with an error code (`1`), causing the test process to fail. If all checks pass, it exits with `0`, indicating success.

I modified my `buildspec.yml` file to include the test script in the build process. I added commands to the `build` phase to make `run-tests.sh` executable and run it before compiling the application with Maven. This allowed CodeBuild to execute my tests automatically during each build. I also kept the packaging command in the `post_build` phase to generate the final `.war` artifact.

I re-ran the CodeBuild project and checked the build logs tab, which displays the commands and their output, similar to a terminal. After line 40, I could see the output from my test script, including the `echo` messages and test results. This confirmed that CodeBuild was automatically running my tests as part of the build process.

![Automating Testing](https://nextwork.ai/sammy769/uploads/92664c9b-5395-50c5-82bc-e72e574a6140_sm-test-script-upload)

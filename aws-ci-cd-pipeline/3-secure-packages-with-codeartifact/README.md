<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Secure Packages with CodeArtifact

**Project Link:** [View Project](https://nextwork.ai/projects/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I will create an AWS CodeArtifact repository, configure my EC2 instance's permissions to access it, and use the repository to store and manage my web application's packages and dependencies.

### ✍️ What are you doing in this step and why?

I started my previously stopped EC2 instance so I could continue working on my project. I stopped the instance yesterday because I didn't need it running, which helped reduce compute costs while I wasn't using it.

### ✍️ What are you doing in this step and why?

In this step, I connected to my EC2 instance through SSH using the terminal so I could securely access and manage my development environment remotely.

### ✍️ What are you doing in this step and why?

In this step, I verified that Git was still installed on my EC2 instance using `git --version`. Then, I used `git remote -v` to check that my local Git repository was still connected to my GitHub repository.

### ✍️ Why are you setting up CodeArtifact repository in this project?

I am setting up a CodeArtifact repository to create a central place to store and manage my Java application's packages and dependencies. This will help me manage dependencies within AWS and prepare my application for the build and deployment stages of a CI/CD pipeline.

### Key tools and concepts

I learnt how to create and manage AWS CodeArtifact repositories, configure Maven to connect to CodeArtifact, and use IAM policies and roles to grant EC2 access securely. I also learnt about upstream repositories, package dependencies, authorisation tokens, and how to create, publish, download and validate custom packages.

### Project reflection

1.5 hours. It took less time because I had already configured my EC2 instance, Git and GitHub in the previous projects.

### ✅ Why did you do this project today?

I chose to do this project today because I wanted to learn how to manage application dependencies and packages using AWS CodeArtifact. This is an important part of understanding how packages are stored and managed within a CI/CD pipeline.

I will continue with the fourth project in the AWS CI/CD series tomorrow.

## CodeArtifact Repository

AWS CodeArtifact is a fully managed package repository service that allows developers to store, publish and retrieve software packages. It supports package formats such as Maven, npm, Python and NuGet. In this project, I will use its Maven to manage packages and dependencies for my Java web application.

A domain in AWS CodeArtifact is a top-level container used to organise and manage multiple repositories. It allows me to group related repositories under one domain instead of managing them independently. This makes it easier to manage access permissions and shared storage centrally. For example, I could have one domain containing separate repositories for Java and Python packages, keeping dependencies organised across different projects.

My upstream repository was Maven Central, a public repository that hosts Java libraries and packages. I connected it to CodeArtifact so that my repository could retrieve dependencies from Maven Central when needed and cache them for future use.

![CodeArtifact Repository](https://nextwork.ai/sammy769/uploads/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67_n4o5p6q7)

### ✍️ What are we doing in this step?

In this step, I configured Maven to connect to my AWS CodeArtifact repository so it could retrieve and manage my Java application's dependencies through CodeArtifact. I also created a new IAM policy to grant my EC2 instance the necessary permissions to access my AWS CodeArtifact repository and retrieve or manage packages securely.

## CodeArtifact Security

### Issue

I needed an authorization token because AWS CodeArtifact repositories are not publicly accessible by default. The token authenticates Maven and verifies that it has permission to access the repository, allowing it to retrieve or publish packages securely without exposing my AWS account credentials directly.

### Resolution

To resolve the security token permissions error, I created an IAM role for my EC2 instance and attached the CodeArtifact access policy to it. This resolved the error because the role provided my EC2 instance with the necessary permissions and temporary security credentials to authenticate with AWS CodeArtifact successfully.

### ✍️ What are you doing in this step and why?

In this step, I finished configuring the connection between Maven and AWS CodeArtifact using the `settings.xml` file. Then, I compiled my Maven project so that Maven could retrieve the required dependencies through CodeArtifact, which automatically stored them in my repository.

Using IAM roles is a security best practice because they provide temporary credentials instead of requiring long-term access keys to be stored manually. By attaching an IAM role to my EC2 instance, it could securely access CodeArtifact without storing AWS credentials on the server. AWS also automatically manages and rotates these temporary credentials, reducing the risk of exposing permanent credentials.

## The JSON policy attached to my role

This IAM policy grants my EC2 instance the permissions needed to access AWS CodeArtifact:

- `codeartifact:GetAuthorizationToken`: Allows the instance to obtain an authorisation token to authenticate with CodeArtifact.
- `codeartifact:GetRepositoryEndpoint`: Allows it to retrieve the repository URL that Maven needs to connect to CodeArtifact.
- `codeartifact:ReadFromRepository`: Allows Maven to download packages and dependencies from the repository.
- `sts:GetServiceBearerToken`: Allows the instance to obtain the service bearer token required for CodeArtifact authentication. The condition restricts this permission to CodeArtifact.

These permissions allow Maven on my EC2 instance to authenticate with CodeArtifact, locate the repository and download the required Java packages and dependencies.

### ✍️ What are we doing in this step?

In this step, I created a new IAM role for EC2 and attached the IAM policy I had created earlier. Then, I attached this role to my EC2 instance, granting it the necessary permissions to access AWS CodeArtifact. Finally, I ran the authorisation token export command again and received a successful response, confirming that my EC2 instance could now authenticate with CodeArtifact.

![The JSON policy attached to my role](https://nextwork.ai/sammy769/uploads/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67_23rp7q8r9)

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

The `settings.xml` file contains the Maven configuration provided by AWS CodeArtifact, including the repository URL and authentication details. It tells Maven where to find the repository and how to authenticate using the authorisation token so it can retrieve my project's dependencies.

Compiling means converting source code into a format that can be executed by a computer. In this project, Maven used the settings.xml configuration to connect to CodeArtifact, resolve the required dependencies and build the application.

![Maven and CodeArtifact](https://nextwork.ai/sammy769/uploads/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67_c17eace8)

## Verify Connection

After compiling, I checked my `nextwork-devops-cicd` repository in AWS CodeArtifact and saw that my web application's dependencies had been stored there successfully.

![Verify Connection](https://nextwork.ai/sammy769/uploads/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67_1d79e699)

## Uploading My Own Packages

I created my own custom package, published it to my AWS CodeArtifact repository and downloaded it to experience the full package lifecycle.

I created a test file using `echo "Hellooooo this is a test package!" > secret-mission.txt`, which wrote the text into a file named `secret-mission.txt`.

Then, I used `tar -czvf secret-mission.tar.gz secret-mission.txt` to compress the file into a `.tar.gz` archive.

Finally, I ran `export ASSET_SHA256=$(sha256sum secret-mission.tar.gz | awk '{print $1;}')` to calculate the archive's SHA-256 checksum and store it in an environment variable called `ASSET_SHA256`. This checksum helps identify the package and verify its integrity.

I published my custom package to the `nextwork-devops-cicd` repository using the AWS CLI. In CodeArtifact, I could see the package named `secret-mission`, its generic package format, and version `1.0.0`. This confirmed that my package had been successfully published and stored in the repository.

I downloaded the package back to my CloudShell environment and extracted it using `tar -xzvf secret-mission.tar.gz`. Then, I used `cat secret-mission.txt` to display its contents. It showed the exact text I had originally written, confirming that the package was downloaded and extracted successfully without losing its contents.

![Uploading My Own Packages](https://nextwork.ai/sammy769/uploads/8c60d99f-e8ff-519e-a0d6-e8dfe8fa1b67_sm12-upload)

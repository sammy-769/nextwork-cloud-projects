<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Secure Secrets with Secrets Manager

**Project Link:** [View Project](https://nextwork.ai/projects/d6a05ea4-6c31-5e53-8688-de54814d6209)

**Author:** Sammy Shah Saleh

---

![](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_r7s8t9u0)

## Introducing Today's Project!

In this project, I explored the risks of storing credentials insecurely in a web application. I used GitHub's secret scanning feature to identify and prevent sensitive information from being pushed to a repository. I then integrated AWS Secrets Manager into the application to store and retrieve credentials securely and verified that the updated code could be made public without exposing secrets.

### ✍️ What are we doing in this step?

In this step, I accessed a GitHub repository containing a web application's source code and identified where its AWS credentials were stored insecurely. I then cloned the repository to my local machine and examined how hardcoded credentials were used directly in the application instead of being retrieved securely.

## Hardcoding credentials

It is unsafe to hardcode credentials because anyone who can access the source code could potentially obtain and misuse them. If the code is shared publicly or pushed to a public GitHub repository, attackers could steal the AWS access keys and use them to access resources, expose sensitive data or create unexpected costs.

I added sample AWS access key credentials and the AWS region (`eu-north-1`) to `config.py`. I used these example credentials to simulate insecure hardcoding and test whether GitHub's secret scanning feature could detect sensitive AWS credentials before they were pushed to the repository.

### ✍️ What are we doing in this step?

In this step, I forked the original GitHub repository to create my own copy. I then attempted to push the code containing hardcoded AWS credentials to GitHub to test its secret scanning feature and see whether it could detect and block the exposed credentials.

![Hardcoding credentials](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_j2k3l4m5)

## Using my own AWS credentials

I installed the following Python packages to run the web application and interact with AWS:

- **FastAPI:** Used to build the web application's API.
- **Uvicorn:** Used as the ASGI server to run the FastAPI application.
- **Boto3:** AWS SDK for Python, used to interact with AWS services such as Secrets Manager and S3.
- **Python-multipart:** Used by FastAPI to handle form data and file uploads.

I received an `InvalidAccessKeyId` error after clicking **View My S3 Buckets**. This meant AWS could not recognise the access key stored in Secrets Manager. The error occurred because I had initially stored example credentials rather than valid AWS credentials. To resolve this, I needed to create a real AWS access key and secret access key, then update the secret in AWS Secrets Manager with the new credentials.

After creating and storing my real AWS credentials in Secrets Manager, I still couldn't access my S3 buckets. The problem was that the application needed AWS credentials on my local machine to authenticate with AWS before it could retrieve the secret from Secrets Manager. To resolve this, I exported my AWS access key ID and secret access key as environment variables in my terminal. This allowed Boto3 to authenticate with AWS, retrieve the secret from Secrets Manager and access my S3 buckets successfully.

![Using my own AWS credentials](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_wghjteykut)

## Pushing Insecure Code to GitHub

I forked the original repository to create my own copy under my GitHub account, where I could make changes and push code without affecting the original project. Cloning only created a local copy on my computer, whereas forking created an online copy on GitHub.

I used `git init` to initialise a Git repository in my local project folder. I then used `git remote add origin` to connect it to my forked GitHub repository. When needed, I used `git remote set-url origin` to update the remote URL and `git remote -v` to verify the connection. Next, I used `git add` to stage my changes and `git commit` to save them locally. Finally, `git push` attempted to upload my committed code to GitHub, where secret scanning could check for exposed credentials.

GitHub blocked my push because its secret scanning feature detected AWS credentials hardcoded in my source code. Even though I intended to share the code publicly, exposing access keys could allow attackers to access my AWS resources. Blocking the push helped prevent sensitive credentials from being accidentally published.

### ✍️ What are we doing in this step?

In this step, I created a new secret in AWS Secrets Manager to securely store my AWS credentials instead of hardcoding them in the application's source code. This allowed the application to retrieve the credentials securely when needed.

![Pushing Insecure Code to GitHub](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_o2p3q4r5)

## Secrets Manager

AWS Secrets Manager is a service that securely stores, manages and retrieves sensitive information such as passwords, API keys and AWS credentials. In this project, I used it to store AWS access keys securely so the web application could retrieve them when needed instead of exposing them directly in the source code.

Secret rotation is the process of regularly changing credentials, such as passwords or API keys, to reduce the risk of compromised secrets being misused. I would use it for sensitive credentials such as database passwords and privileged API keys. AWS Secrets Manager supports automatic rotation for supported services, helping keep credentials secure without requiring manual updates.

AWS Secrets Manager provides APIs and SDKs that allow applications to retrieve secrets securely at runtime. This means developers can keep credentials out of their source code and configuration files while allowing applications to access them when needed.

### ✍️ What are we doing in this step?

In this step, I retrieved the sample code generated by AWS and updated `config.py` to use AWS Secrets Manager to retrieve credentials securely instead of storing access keys directly in the source code.

![Secrets Manager](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_h2i3j4k5)

## Updating the web app code

I imported `boto3` to interact with AWS services and created a `get_secret()` function. Inside the function, I specified the secret name (`aws-access-key`) and AWS region (`eu-north-1`). I then created a Secrets Manager client using a Boto3 session and called `get_secret_value()` to retrieve the secret. I also added error handling for missing AWS credentials and other AWS API errors.

After retrieving the secret, the code accessed its `SecretString` value and used `json.loads()` to convert the JSON string into a Python dictionary. The function then returned this dictionary, allowing the application to access the AWS credentials when needed without hardcoding them in the source code.

![Updating the web app code](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_v0w1x2y3)

## Rebasing the repository

Git rebasing is a process that moves or reapplies commits onto a new base commit, changing the project's commit history. It is commonly used to keep a branch up to date and create a cleaner, more linear history.
I needed to rebase because my second-to-last commit still contained hardcoded AWS credentials. Although I had removed them in a later commit, the credentials were still present in the earlier commit history. Rebasing allowed me to rewrite the commit history and remove the commit containing the exposed credentials before pushing my code to GitHub again.

I encountered a merge conflict during the rebase because I had modified `config.py` by adding the new code to retrieve credentials from AWS Secrets Manager. Git could not automatically combine the changes with the earlier version of the file. I resolved the conflict by keeping my updated code that used Secrets Manager instead of hardcoded credentials.

After successfully rebasing and pushing my changes, I opened my GitHub repository and inspected `config.py`. I verified that the hardcoded AWS credentials were no longer present and that the file used AWS Secrets Manager to retrieve them securely.

![Rebasing the repository](https://nextwork.ai/sammy769/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_t5u6v7w8)

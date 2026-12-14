<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Connect a GitHub Repo with AWS

**Project Link:** [View Project](https://nextwork.ai/projects/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3)

**Author:** Sammy Shah Saleh

---

![](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_dd9d254e)

## Introducing Today's Project!

Today, I was going to set up Git and GitHub, connect my Java web application project to a GitHub repository, and learn how to track and push code changes to GitHub. I would also create a README file to document my project.

### ✍️ What are we doing in this step?

In this step, I started my previously stopped EC2 instance and reconnected to it through SSH using the terminal.

### ✍️ What are we doing in this step?

In this step, I installed Git on my EC2 instance so I could use it to track changes to my web application and manage the project with GitHub.

### Key tools and concepts

I learnt how to use Git for version control, create and manage Git repositories, connect a local repository to GitHub, and track changes using staging, commits and pushes. I also learnt about branches, Git authentication using Personal Access Tokens (PATs), and creating README files using Markdown.

### Project reflection

This project took me 2 hours to complete.

I chose to do this project today because I wanted to understand how developers manage and share their code using Git and GitHub. These are essential tools for DevOps, especially when building CI/CD pipelines that automate software delivery.

I will do the third project in the AWS CI/CD pipeline series tomorrow.

## Git and GitHub

Git is a free, open-source, distributed version control system that tracks changes to source code over time. It allows developers to manage different versions of their projects, review changes and collaborate with others.

I installed Git on my EC2 instance using `sudo dnf update -y` to update the system packages, followed by `sudo dnf install git -y` to install Git. The `-y` option automatically confirmed the installation.

### ✍️ What are we doing in this step?

I created a new GitHub repository for this project, as I already had a GitHub account. This repository would be used to store and manage my web application code.

GitHub is a cloud-based platform for hosting and managing Git repositories. Although my application code was already stored on an EC2 instance, GitHub offers additional benefits through version control and collaboration.

EC2 provides the server where I can store and run my application, whereas GitHub allows me to track changes, review previous versions and manage my code in a more user-friendly way. It is also useful when working in a team, as developers can share updates, review each other's changes and collaborate on the same codebase.

![Git and GitHub](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_efaadbf7)

## My local repository

A Git repository is a storage location where Git tracks and manages a project's files and their changes over time. It contains the project files and commit history, allowing developers to review previous versions, track modifications and manage their code.

### ✍️ What are we doing in this step?

In this step, I set up a local Git repository inside my web application folder and connected it to my GitHub repository so I could track my code changes locally and push them to GitHub.

`git init` initialises a new Git repository in the current folder. It creates a hidden `.git` directory that stores Git's configuration and version-control information, allowing me to start tracking changes to my project.

A branch in Git is an independent line of development within a repository. It allows developers to work on new features, test changes or fix bugs without affecting the main codebase. Once the work is complete, the branch can be merged into the main branch.

![My local repository](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_7bf21bae)

## To push local changes to GitHub, I ran three commands

### git add

I used `git remote add origin <GitHub repository URL>` to connect my local Git repository to my GitHub repository. The name `origin` is the default name for this remote connection, which tells Git where to send my changes.

### git commit

I used `git add .` to stage all changes in my project. Staging means selecting the changes I want to include in my next commit.

Then, I used `git commit -m "Updated index.jsp with new content"` to create a commit. A commit is a snapshot of the staged changes saved in the repository's history. The message describes what I changed.

### git push

I used `git push -u origin master` to upload my local commits to my GitHub repository. The command pushed the `master` branch to the remote repository named `origin`. The `-u` option also set the upstream connection, making future push and pull commands easier to run without specifying the remote and branch each time.

![To push local changes to GitHub, I ran three commands](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_c92fbe05)

## Authentication

Git asked for my GitHub username and password because I was trying to push my local commits to a remote repository over HTTPS. GitHub needed to authenticate me and verify that I had permission to update the repository.

### Local Git identity

Git uses a name and email address to identify the author of each commit. Whenever I create a commit, Git records these details alongside the commit message, date and changes. This helps developers identify who made particular changes, especially when working in a team.

I can configure my Git identity using `git config --global user.name` and `git config --global user.email`. The `--global` option applies these settings to all Git repositories for the current user on the machine.

The `git log` command displayed my repository's commit history. It showed each commit's unique ID, author, date and commit message.

I also noticed that the author of my first commit was `ec2-user`. This was because Git had used the default username from my EC2 environment when the commit was created, rather than a custom Git identity.

### ✍️ What are we doing in this step?

In this step, I made changes to my web application's code, then committed and pushed those changes to my GitHub repository to update the remote version of my project.

![Authentication](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_9a27ee3b)

## GitHub tokens

Authentication failed because GitHub no longer accepts normal account passwords for Git operations over HTTPS. Even though my password was correct, I needed to use a Personal Access Token (PAT) instead. A PAT acts as an alternative to a password and can be configured with specific repository permissions.

### ✍️ What are we doing in this step?

In this step, I generated a Personal Access Token (PAT) on GitHub and used it to authenticate my local Git repository when connecting to and pushing changes to my remote GitHub repository.

A Personal Access Token (PAT) is a secure authentication method that allows tools such as Git to access my GitHub repositories without using my normal account password.

When I tried to push my project using git push, GitHub rejected my account password because it no longer supports password authentication for Git operations over HTTPS. Instead, I needed a Personal Access Token.

A token works like a password, but it provides more control over access. I can assign specific permissions, limit which repositories it can access (depending on the token type) and set an expiry date. I can also revoke it if it is compromised or no longer needed.

I created my token by following these steps:
1. I opened my GitHub account settings.
2. I selected **Developer settings** from the left-hand sidebar.
3. I opened **Personal access tokens** and selected **Tokens (classic)**.
4. I clicked **Generate new token** and selected **Generate new token (classic)**.
5. I gave the token a name and selected an expiry period.
6. I selected the required repository permissions, including `repo`.
7. I clicked **Generate token** and copied it.

GitHub displayed the token only once, so I copied it and used it when Git prompted me for a password during authentication.

![GitHub tokens](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_fa11169d)

## Making changes again

I updated the `index.jsp` file in my web application's source code. I added the following line:

```html
<p>If you see this line in Github, that means your latest changes are getting pushed to your cloud repo :o</p>
```

Then I staged and committed the updated file in my local Git repository using `git add .` and `git commit`. Then, I ran `git push` to upload the new commit to GitHub. After that, I could see the new line of code in the `index.jsp` file in my GitHub repository.

![Making changes again](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_6becb2bc)

## Setting up a READMe file

A README file (`README.md`) is a document that introduces a project and explains its purpose, features and how to use it. GitHub automatically displays it on the repository's main page, helping visitors understand the project.

My README is written in Markdown because it makes it easy to format and organise content using headings, lists, links, code blocks and images. GitHub also supports Markdown and displays it neatly on the repository page.

My README introduces the project, which focuses on developing a Java web application and gradually building an AWS CI/CD pipeline around it.

It includes:
- **Introduction:** The project's purpose and goals.
- **Technologies:** The tools and AWS services I am using, including EC2, VS Code and GitHub, as well as planned CI/CD services.
- **Setup:** Instructions for cloning the repository and installing dependencies.
- **Contact:** Contact information.
- **Conclusion:** A brief closing note and acknowledgement of NextWork's project guide.

![Setting up a READMe file](https://nextwork.ai/sammy769/uploads/7e90bd3d-4280-57c7-ba1f-0fb7cf5673f3_c94976902)

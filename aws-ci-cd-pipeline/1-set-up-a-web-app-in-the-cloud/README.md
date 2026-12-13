<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Set Up a Web App in the Cloud

**Project Link:** [View Project](https://nextwork.ai/projects/b71d29bd-8a1b-5fe0-9572-1c575423d558)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I was going to launch an EC2 instance, connect to it securely using SSH, and install Java and Maven to prepare the instance for running Java applications.

Tomorrow, when I will continue with the second project in the DevOps series.

I wanted to gain practical experience working with EC2, Java and Maven as preparation for building and managing applications through DevOps CI/CD pipelines.

### Key tools and concepts

I learnt how to launch and connect to an EC2 instance using SSH, manage private key permissions, install Java and Maven, and generate a Java web application using Maven. I also explored remote development with VS Code's Remote - SSH extension and learnt how to edit files directly through the terminal using Nano.

### Project reflection

About 2 hours, including troubleshooting the VS Code Remote - SSH connection.

I didn't expect to discover a tool like Apache Maven, which automates the build process and manages dependencies for Java projects.

## Launching an EC2 instance

### What I did in this step

In this step, I launched a new EC2 instance, created a key pair for secure SSH access, and configured the network settings required for connectivity.

I launched an EC2 instance to host my web application and provide an environment where I could install and run Java and Maven.

![Launching an EC2 instance](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_7852fbf3)

### I also enabled SSH

SSH (Secure Shell) is a network protocol that allows me to securely connect to and manage a remote machine, such as an EC2 instance, through an encrypted connection.

### Key pairs

A key pair consists of a public key and a private key. AWS stores the public key on the EC2 instance, while I keep the private key securely on my computer. I used the private key to authenticate my SSH connection to the instance.

### Downloaded key pair file

AWS automatically downloaded the `.pem` file containing my private key to my local computer when I created the key pair.

## Set up VS Code

### What I did in this step

In this step, I set up the VS Code terminal to connect to my EC2 instance and updated the `.pem` private key's permissions so it could be used securely for SSH authentication.

### What is VS Code?

Visual Studio Code (VS Code) is a code editor that provides tools for writing, editing and debugging code.

It also includes an integrated terminal, which I used to run commands and connect to my EC2 instance through SSH.

![Set up VS Code](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_53d05e68)

## My first terminal commands

I ran `cd ~/Documents/Projects/learning-projects/nextwork-devops` to navigate to the directory where I had moved my `.pem` private key file.

### Updating file permissions

I ran `chmod 400 devops-keypair.pem` to change the private key's permissions. This allowed only the file owner to read it, while removing all write and execute permissions. This ensured the private key was protected and could be used for SSH authentication.

![My first terminal commands](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_9328ada1)

## SSH connection to EC2 instance

### What I did in this step

In this step, I connected to my EC2 instance remotely using SSH and my `.pem` private key through the VS Code terminal.

### Connecting to EC2

I used the `ssh -i` command with the path to my `.pem` private key and my EC2 instance's public DNS. This established a secure SSH connection and authenticated me using my private key, allowing me to access and manage the instance remotely.

### This command required an IPv4 address

A server's IPv4 DNS is its public DNS hostname, which resolves to the server's public IPv4 address. I used this hostname to identify and connect to my EC2 instance through SSH without having to enter its IP address directly.

![SSH connection to EC2 instance](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_e3069dca)

## Maven & Java

### What I did in this step

In this step, I installed Apache Maven and Amazon Corretto 8 (Java 8) on my EC2 instance to prepare the environment for building and running Java applications.

### Why I'm using Maven

Apache Maven is a build automation and dependency management tool for Java projects. It helps developers compile code, manage libraries and dependencies, run tests and package applications.

I installed Maven because I plan to work with DevOps CI/CD pipelines. Maven can automate the build process, manage dependencies and package Java applications, making it easier and faster to integrate builds into CI/CD pipelines.

### Why I'm using Java

Java is a high-level, object-oriented programming language used to build applications that can run across different platforms using the Java Virtual Machine (JVM).

I installed Java because Maven requires a Java environment to build and run Java projects. It will also allow me to work with Java applications in my future DevOps CI/CD projects.

## Create the Application

### What I did in this step

In this step, I used Maven commands in the terminal to generate the initial structure of a Java web application, including the project files and directories needed for development.

### Creating the Java web app

I ran the `mvn archetype:generate` command to create a Java web application using Maven's `maven-archetype-webapp` template. I specified the project's group ID (`com.nextwork.app`) and artifact ID (`nextwork-web-project`). Maven automatically generated the initial project structure and required files without asking for interactive input.

### ✍️ Can you see your Java web app?  (Your response to this won't be in your documentation)

Yes, I could see the generated Java web application and its files and directories by running the `ls` command in the terminal.

### Installing Remote - SSH

I installed the Remote - SSH extension to connect VS Code directly to my EC2 instance. I created a new SSH host using the same SSH command, specifying the path to my .pem private key and my EC2 instance's public DNS.

### SSH configuration details

The ~/.ssh/config file contained the SSH host configuration I had created, including the EC2 instance's hostname, public DNS, SSH username (ec2-user) and private key file path. This allowed VS Code to connect to my instance using the saved configuration.

![Create the Application](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_2939cf01)

## Create the Application

### Exploring the project structure

My Remote - SSH connection was unstable. It connected to my EC2 instance for a few minutes but repeatedly disconnected. I tried troubleshooting the issue, but I couldn't identify the exact cause. I suspected it might be related to my internet connection, so I continued exploring and managing the project files through the terminal instead.

Maven generated the `src` and `webapp` folders as part of the Java web application's structure. The `src` directory contains the application's source code, while `webapp` contains the web application files, including `index.jsp` for the webpage and `WEB-INF/web.xml` for configuring the web application.

![Create the Application](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_45f91fd7)

## Updating the web app

index.jsp is a JavaServer Pages (JSP) file that defines the content of a web page. It can contain HTML and Java code that is processed on the server before the page is sent to the browser.

I used the **micro** text editor in the terminal to open and edit the index.jsp file directly on my EC2 instance.

![Using Remote - SSH](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_7a1de541)

## Using nano

### Additional improvements

This secret mission was originally intended to edit the web application's files directly through the terminal instead of VS Code. Since I had already done this using `nano`, the mission was no longer a secret for me! ;)

### Terminal vs IDE

I used the `nano` command to open `index.jsp` in the terminal and added another line of code to the file.

Editing code in an IDE is much easier and quicker because it provides features such as syntax highlighting, code completion and file navigation. Editing through the terminal is more basic and requires more manual work, but it is useful when working directly on remote servers without an IDE.

### Verifying my work

I stopped and restarted my EC2 instance, reconnected to it through SSH using the terminal, and reopened `index.jsp` to verify that my changes had been saved and were still there.

![Using nano](https://nextwork.ai/sammy769/uploads/b71d29bd-8a1b-5fe0-9572-1c575423d558_a3324ad41)

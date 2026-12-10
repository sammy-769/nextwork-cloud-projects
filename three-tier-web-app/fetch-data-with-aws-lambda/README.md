<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Fetch Data with AWS Lambda

**Project Link:** [View Project](https://nextwork.ai/projects/465096ce-f136-53fb-8a99-ebab7c406cd9)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I created a DynamoDB table to store user data and a serverless Lambda function to retrieve it. I also wrote tests to check whether the function could fetch data successfully and configured IAM permissions and inline policies to secure access to both services.

### ✍️ What are we doing in this step?

In this step, I created a new DynamoDB table to store user data.

### Tools and concepts

I learnt how to use Amazon DynamoDB to store user data and AWS Lambda to retrieve it. I also gained practical experience with the AWS SDK, Lambda execution roles, IAM permissions, least privilege and inline JSON policies.

### Project reflection

It took me approximately 2 hours to complete this project.

I wanted to gain practical experience connecting serverless functions to databases and managing their permissions securely. I was particularly interested in understanding how to apply the principle of least privilege by restricting Lambda's access to only the DynamoDB table it needed.

## Project Setup

I created a table named `UserData` and set `userId` as its partition key. A partition key is an attribute DynamoDB uses to uniquely identify and organise items within a table.

### ✍️ What are we doing in this step?

In this step, I added a sample user item to my `UserData` DynamoDB table.

I added a sample user to the `UserData` table with a `userId` of `1`, the name `Test User` and the email address `test@example.com`.

### ✍️ What are we doing in this step?

In this step, I created a new AWS Lambda function to retrieve user data from my DynamoDB table.

![Project Setup](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a112c3d5)

### AWS Lambda

AWS Lambda is a serverless compute service that runs code in response to events without requiring you to manage servers.

## AWS Lambda Function

A Lambda execution role is an IAM role that defines which AWS resources and services my function can access. By default, it has basic permissions for writing logs to CloudWatch.

### ✍️ What are we doing in this step?

In this step, I added code to my Lambda function to retrieve user data from the `UserData` DynamoDB table and deployed the function.

The code connects to DynamoDB, takes a `userId` from the incoming event and searches for the matching item in the `UserData` table. If the user exists, it returns their information; otherwise, it returns `null`. It also handles errors and logs the results in CloudWatch.

AWS SDK (Software Development Kit) is a collection of tools and libraries that allows developers to interact with AWS services directly from their code.

![AWS Lambda Function](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_a1b2c3d5)

### ✍️ What are we doing in this step?

In this step, I created a test event with a `userId`, ran the Lambda function and checked whether it successfully retrieved the matching user data from DynamoDB.

## Function Testing

I created a new test event in the Lambda **Test** tab using the JSON `{"userId": "1"}` and ran it to check whether the function could retrieve the matching user from DynamoDB.

The Lambda test showed success, but the function couldn't retrieve data because its execution role didn't have permission to access DynamoDB. The test was marked successful because the code executed, even though the intended operation failed due to insufficient permissions.

### ✍️ What are we doing in this step?

In this step, I updated the Lambda execution role's IAM permissions to allow the function to read items from my DynamoDB table.

### 🤔 Which policy should you pick?

I chose the `ReadOnlyAccess` policy because the Lambda function only needed to read data from the DynamoDB table, not modify or delete it.

![Function Testing](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_u1v2w3x4)

## Function Permissions

To resolve the error, I first checked the test result to identify the missing permission. It showed `dynamodb:GetItem`, which meant my Lambda function needed permission to read a specific item from the DynamoDB table. I then used this information to update its execution role's IAM policy.

I didn't select `AWSLambdaDynamoDBExecutionRole` and `AWSLambdaInvocation-DynamoDB` policies because they are designed for DynamoDB Streams and event-driven triggers, not for directly reading items from a DynamoDB table. My Lambda function only needed the `dynamodb:GetItem` permission to retrieve user data.

I selected `AmazonDynamoDBReadOnlyAccess` because it allowed my Lambda function to read data from DynamoDB without granting permission to modify or delete items.

### ✍️ What are we doing in this step?

In this step, I re-ran the Lambda test to verify that the updated IAM permissions allowed the function to retrieve user data from DynamoDB successfully.

![Function Permissions](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_3ethryj2)

## Final Testing and Reflection

The test succeeded because I granted the Lambda execution role the required DynamoDB read permissions. The function could now retrieve the matching user data from the `UserData` table.

I could use Lambda and DynamoDB together in a web application to retrieve and manage user information, such as displaying user profiles after they log in.

![Final Testing and Reflection](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_p9thryj2)

## Enahancing Security

I replaced the broad permission policy with a more restrictive one to follow the principle of least privilege. This limited my Lambda function's read access to only the `UserData` table instead of all DynamoDB tables.

I chose the JSON editor because writing IAM policies in JSON is a standard practice in cloud engineering and gives me more control over the permissions I define.

I ran the Lambda test again using the same test event and confirmed that it successfully retrieved the user data from DynamoDB with the updated, more restrictive permissions.

![Enahancing Security](https://nextwork.ai/sammy769/uploads/465096ce-f136-53fb-8a99-ebab7c406cd9_1qthryj2)

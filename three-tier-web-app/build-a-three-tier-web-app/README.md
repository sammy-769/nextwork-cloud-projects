<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Three-Tier Web App

**Project Link:** [View Project](https://nextwork.ai/projects/f10f5983-0a15-5628-94b2-1cc37b19cb8c)

**Author:** Sammy Shah Saleh

---

![](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_2b3c4d5e)

## Designing a Three-Tier Web Application

### Project goals and learning objectives

Today, I was going to build a three-tier web application using AWS. I completed the setup of the core services, including S3 for website storage, CloudFront for content delivery, Lambda for application logic, API Gateway for handling user requests, and DynamoDB for storing and retrieving user data. I also worked on connecting these services to build a complete serverless architecture.

## Delivering the Website Through CloudFront

### Presentation tier architecture

I set up the presentation tier by creating an S3 bucket to store my website's files, uploading some files: `index.html`, `style.css`, `script.js`, and configuring CloudFront to distribute the website's content globally.

![Delivering the Website Through CloudFront](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_3a4b5c6d)

### Accessing the delivered website

I copied the CloudFront distribution domain name and pasted it into my browser. This opened the website hosted in my S3 bucket and delivered through CloudFront.

## Building Serverless Application Logic

### Logic tier architecture

I set up the logic tier by creating a Lambda function to retrieve data from a DynamoDB table and writing the function's code. I also created an API Gateway REST API, added a resource with a GET method, and deployed the API to make it accessible.

![Building Serverless Application Logic](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_6a7b8c9d)

### Retrieving data with Lambda

I used the AWS SDK for JavaScript to connect the Lambda function to DynamoDB. The function extracted the `userId` from the API request, used `GetCommand` to retrieve the matching item from the `UserData` table, and returned the result as JSON. It returned a 404 response if no user was found and a 500 response if an error occurred. I tested the function using Lambda's built-in Test tab and successfully retrieved the user data.

## Creating the DynamoDB Data Layer

### Data tier architecture

I set up the data tier by creating a DynamoDB table and adding user data to it. This allowed my Lambda function to retrieve user information from the database.

### DynamoDB table design

I used DynamoDB to store and manage user information, allowing the Lambda function to retrieve specific user records using their `userId`.

![Creating the DynamoDB Data Layer](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_u1v2w3x4)

## Connecting the Application Tiers

### Integration strategy

In this step, I updated the `script.js` file with JavaScript code to send a request to my API Gateway endpoint and retrieve user data. I then verified that the retrieved data was displayed correctly on my website.

![Connecting the Application Tiers](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a112c3d5)

### Testing API responses

I copied the API Invoke URL from my `prod` stage and appended `/users?userId=1` to it. I then opened the URL in my browser, which sent a GET request to API Gateway. The request triggered my Lambda function, which retrieved the matching user record from DynamoDB and returned the exact data I had stored in the table.

### Investigating missing user data

I think the issue was with the JavaScript code in `script.js`. The API worked when I accessed its URL directly in the browser, so the problem was likely in how the website sent the API request or handled the response.

### Diagnosing the CloudFront error

I got the error because `script.js` still contained the placeholder API URL (`https://[YOUR-PROD-API-URL]/users?userId=1`). I needed to replace it with my actual production API Invoke URL so the website could send requests to the correct API Gateway endpoint.

### Updating the website script

I updated `script.js` on my local computer, deleted the old file from my S3 bucket and uploaded the updated version. I then created a CloudFront invalidation using the path `/*` to clear the cached files, ensuring CloudFront delivered the latest version of my website.

## Troubleshooting and Validating the Full Web App

### End-to-end validation plan

I tested my CloudFront website again to verify that the updated JavaScript file was working. I then checked the browser for any remaining errors and worked on resolving the final issue.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_a1b2c3d5)

### Diagnosing the browser error

I encountered a CORS error because API Gateway was not configured to allow requests from my CloudFront website's domain. The browser blocked the cross-origin request because the API did not return the required CORS headers.

### Resolving CORS in the API

I enabled CORS in API Gateway under the `/users` resource. I selected `GET` and `OPTIONS` under allowed methods and added my CloudFront distribution domain to the `Access-Control-Allow-Origin` header. This allowed my website to make cross-origin requests to the API.

![Troubleshooting and Validating the Full Web App](https://nextwork.ai/sammy769/uploads/f10f5983-0a15-5628-94b2-1cc37b19cb8c_1qthryj2)

### Updating Lambda for CORS

I updated my Lambda function to include the `Access-Control-Allow-Origin` header in its response. Since I was using Lambda Proxy Integration, API Gateway forwarded the request to Lambda, which needed to return the complete HTTP response, including the CORS headers. This allowed the browser to accept responses from my CloudFront website.

### Verifying the completed connection

I copied the CloudFront distribution domain name into my browser to load the website. I then clicked the **Get User Data** button, and the website successfully retrieved and displayed the user data from DynamoDB.

## Reflecting on the Serverless Build

### Services and concepts learnt

I learnt how to build a three-tier serverless architecture using Amazon S3, CloudFront, Lambda, API Gateway and DynamoDB. I also learnt how these services communicate, how to make API requests using JavaScript, how to configure CORS, and how CloudFront caching and invalidations work.

### Project experience and challenges

Less than 2 hours. Since I had already completed previous projects in the same series, most of the concepts and services were familiar, making this project easier and quicker to complete.

### Learning reflection

I wanted to gain practical experience connecting multiple AWS services to build a complete web application. It helped me understand how the presentation, logic and data tiers work together in a real-world architecture.

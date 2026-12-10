<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# APIs with Lambda + API Gateway

**Project Link:** [View Project](https://nextwork.ai/projects/2af91800-3f42-5fc1-b405-c5069180c0df)

**Author:** Sammy Shah Saleh

---

## Introducing Today's Project!

Today, I built a serverless API using AWS Lambda and Amazon API Gateway. I created a Lambda function to handle requests, configured an API Gateway endpoint, and connected the two services so the API could invoke the function. I also created JSON documentation to describe the API's structure and functionality.

### ✍️ What are we doing in this step?

In this step, I created a new AWS Lambda function, configured its settings and added code to retrieve user data when the function was invoked.

### Tools and concepts

I learnt how to use AWS Lambda to run serverless code and Amazon API Gateway to create and manage APIs. I also explored API resources, HTTP methods, Lambda integrations, stages, deployments and JSON API documentation using the Swagger 2.0 specification.

### Project reflection

It took me approximately 1.5 hours to complete this project.

I wanted to gain practical experience building serverless APIs and understand how different AWS services work together. This project helped me learn how to expose Lambda functions through API Gateway and document APIs for other developers.

## Lambda functions

AWS Lambda is a serverless compute service that runs code without requiring you to manage servers. It automatically scales and charges based on the number of requests and execution time.

The code retrieves user data from a DynamoDB table using a specific `userId`. If the user is found, it returns their data; otherwise, it handles the error and returns an appropriate error message. The DynamoDB table and user IDs will be created in a later project.

### ✍️ What are we doing in this step?

In this step, I created a new API in Amazon API Gateway and configured its settings to prepare it for connecting with my Lambda function.

![Lambda functions](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_a1b2c3d5)

## API Gateway

An API (Application Programming Interface) is a way for two software applications to communicate and exchange data through a defined set of rules.

Amazon API Gateway allows me to create, manage and expose APIs so applications can communicate with backend services.

API Gateway receives an API request and invokes the connected Lambda function. Lambda processes the request and returns a response through API Gateway to the client.

![API Gateway](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_m3n4o5p6)

### ✍️ What are we doing in this step?

In this step, I created a new resource in API Gateway to define a path for accessing my API's functionality.

## API Resources and Methods

An API resource is a specific path or endpoint within an API that represents something the API can access or manage, such as `/users` or `/products`.

![API Resources and Methods](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_u1v2w3x4)

### ✍️ What are we doing in this step?

In this step, I created a GET method for the `/users` resource and integrated it with my Lambda function so API requests could trigger the function to retrieve user data.

API methods define the actions clients can perform on a resource. Common methods include GET (retrieve data), POST (create data), PUT (update data) and DELETE (remove data).

I set up a GET method for the `/users` resource and connected it to my Lambda function. When a client sends a GET request, API Gateway invokes Lambda, which retrieves the requested user data from DynamoDB and returns the response.

### ✍️ What are we doing in this step?

In this step, I deployed my API to a new stage to make it accessible through an API endpoint.

![API Resources and Methods](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_c9d0e1f2)

## API Deployment

A stage is a named version of an API deployment, such as dev, test or prod. It allows me to manage and expose different API deployments separately.

I copied the API's Invoke URL from API Gateway and pasted it into my browser to test the endpoint. However, I received an error because the API did not have the required permissions to invoke my Lambda function.

![API Deployment](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_3ethryj2)

## API Documentation

I wrote API documentation to explain how my API works, including its endpoints, methods and expected responses. This makes it easier for other developers to understand and use my API.

I published my API documentation by selecting the **Publish** option in the AWS Console.

I downloaded the API documentation in JSON format. It contained information about my API, including:

- **API details:** Name, version and host URL.
- **Base path:** The deployed stage (`/prod`).
- **Resources and methods:** The `/users` resource and its GET method.
- **Responses:** The expected HTTP response format and status code.
- **Lambda integration:** The ARN of my connected Lambda function and its integration settings.
- **Documentation details:** The API description and base URL.

The JSON file followed the Swagger 2.0 specification and also included AWS-specific API Gateway configuration details.

![API Documentation](https://nextwork.ai/sammy769/uploads/2af91800-3f42-5fc1-b405-c5069180c0df_z9a0b1c2)

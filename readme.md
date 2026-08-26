# AWS Bedrock Blog Generation

A serverless blog generation application using AWS Lambda, Amazon API Gateway,
Amazon Bedrock, and Amazon S3.

## Project Overview

This project generates a blog based on a topic provided through an HTTP API.

The user sends a blog topic using a POST request. API Gateway triggers an AWS
Lambda function. Lambda sends the topic to Amazon Bedrock, receives the
generated blog, and stores the blog as a `.txt` file in Amazon S3.

## AWS Services Used

- AWS Lambda
- Amazon API Gateway
- Amazon Bedrock
- Amazon S3
- Amazon CloudWatch

## Architecture

Postman
   ↓
API Gateway
   ↓
AWS Lambda
   ↓
Amazon Bedrock
   ↓
Generated Blog
   ↓
Amazon S3

CloudWatch is used to monitor Lambda execution logs.

## Lambda Function

Lambda function name:

`AWSBED`

Runtime:

`Python`

The Lambda function:

1. Receives the blog topic.
2. Calls Amazon Bedrock.
3. Generates the blog content.
4. Creates a `.txt` file name.
5. Uploads the generated blog to S3.
6. Returns a success response.

## API Gateway

API name:

`bedrockapidemo`

Method:

`POST`

Route:

`/blog-generation`

## Testing

The API was tested using Postman by sending a POST request containing the
blog topic.

Example request:

```json
{
    "blog_topic": "Artificial Intelligence"
}
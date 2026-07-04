# Serverless Cloud File Storage & Sharing System

A serverless web application that allows users to securely upload, store, download, and share files — built entirely using AWS cloud services without managing traditional servers.

           
  ## Tech Stack
- *AWS S3* – File storage
- *AWS Lambda* – Backend logic (serverless functions)
- *API Gateway* – REST API endpoints
- *Amazon Cognito* – User authentication
- *DynamoDB* – File metadata storage
- *CloudFront* – Fast content delivery (frontend hosting)

## Features
- User signup/login with secure authentication
- Upload files directly to cloud storage
- Download files anytime
- Generate shareable links for files
- Delete files from storage

## Architecture
User → Frontend (S3 + CloudFront) → API Gateway → Lambda → S3 / DynamoDB
(Authentication handled separately via Cognito)

## How It Works
1. User logs in via Cognito
2. Frontend requests a secure upload link from Lambda (via API Gateway)
3. File uploads directly to S3 using a presigned URL
4. File metadata (name, size, owner) is stored in DynamoDB
5. Users can view, download, or share their files anytime

## Status
Currently in development as a learning project to explore serverless AWS architecture.

## Author
Kashish Agrawal

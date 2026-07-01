# React (Vite) Deployment to AWS S3 + CloudFront + GitHub Actions

## Table of Contents

1.  Project Overview
2.  Architecture
3.  Prerequisites
4.  Create React Application
5.  Build the Application
6.  Push Code to GitHub
7.  Create an S3 Bucket
8.  Upload Build Files
9.  Enable Static Website Hosting
10. Configure Bucket Policy
11. Verify S3 Website
12. Create CloudFront Distribution
13. Configure Default Root Object
14. React Router Configuration
15. GitHub Actions CI/CD
16. Create IAM User
17. Create GitHub Secrets
18. GitHub Actions Workflow
19. Deployment Flow
20. Challenges Faced
21. Troubleshooting
22. Best Practices
23. Interview Questions

------------------------------------------------------------------------

# 1. Project Overview

This project demonstrates how to deploy a React (Vite) application to
AWS using:

-   React + Vite
-   Amazon S3
-   Amazon CloudFront
-   GitHub
-   GitHub Actions (CI/CD)

------------------------------------------------------------------------

# 2. Architecture

``` text
Developer
    │
    ▼
Git Push
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── npm install
    ├── npm run build
    ├── Upload dist/ to S3
    └── CloudFront Cache Invalidation
    │
    ▼
Amazon S3
    │
    ▼
CloudFront
    │
    ▼
End Users
```

------------------------------------------------------------------------

# 3. Prerequisites

-   AWS Account
-   GitHub Account
-   Git Installed
-   Node.js Installed
-   AWS CLI Installed
-   VS Code

------------------------------------------------------------------------

# 4. Create React Application

``` bash
npm create vite@latest my-first-react
```

Choose:

-   React
-   JavaScript

``` bash
cd my-first-react
npm install
npm run dev
```

Build for production:

``` bash
npm run build
```

Output:

``` text
dist/
├── assets/
├── index.html
└── vite.svg
```

------------------------------------------------------------------------

# 5. Push Code to GitHub

``` bash
git init
git add .
git commit -m "Initial Commit"
git branch -M main
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

------------------------------------------------------------------------

# 6. Create an S3 Bucket

1.  AWS Console
2.  S3
3.  Create Bucket
4.  Enter bucket name
5.  Create Bucket

Example:

``` text
my-first-react-app-cup
```

------------------------------------------------------------------------

# 7. Upload Build Files

Run:

``` bash
npm run build
```

Upload **contents of dist**, not the dist folder.

Correct:

``` text
index.html
assets/
```

Wrong:

``` text
dist/
  index.html
```

------------------------------------------------------------------------

# 8. Enable Static Website Hosting

Properties → Static Website Hosting

Index document

``` text
index.html
```

Error document

``` text
index.html
```

------------------------------------------------------------------------

# 9. Bucket Policy (Learning)

``` json
{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Effect":"Allow",
      "Principal":"*",
      "Action":"s3:GetObject",
      "Resource":"arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

> Production recommendation: Keep the bucket private and use CloudFront
> Origin Access Control (OAC).

------------------------------------------------------------------------

# 10. Verify Website

Open the S3 Website Endpoint.

If it loads, continue to CloudFront.

------------------------------------------------------------------------

# 11. Create CloudFront Distribution

Origin: S3 Bucket

Viewer Protocol:

``` text
Redirect HTTP to HTTPS
```

Origin Access:

``` text
Origin Access Control (OAC)
```

Wait until Status = **Deployed**.

------------------------------------------------------------------------

# 12. Default Root Object

Go to:

CloudFront → General → Edit

Enter:

``` text
index.html
```

Without this, the root URL may return **AccessDenied**.

------------------------------------------------------------------------

# 13. React Router Configuration

CloudFront → Error Pages

  Error   Response      Code
  ------- ------------- ------
  403     /index.html   200
  404     /index.html   200

------------------------------------------------------------------------

# 14. Create IAM User

IAM → Users → Create User

Example:

``` text
github-actions-user
```

Permissions (learning):

-   AmazonS3FullAccess
-   CloudFrontFullAccess

Generate:

-   Access Key
-   Secret Access Key

------------------------------------------------------------------------

# 15. GitHub Secrets

Repository → Settings → Secrets and variables → Actions

Create:

``` text
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
S3_BUCKET_NAME
CLOUDFRONT_DISTRIBUTION_ID
```

------------------------------------------------------------------------

# 16. GitHub Actions Workflow

Create:

``` text
.github/workflows/deploy.yml
```

``` yaml
name: Deploy React App

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm install

      - run: npm run build

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - run: aws s3 sync dist/ s3://${{ secrets.S3_BUCKET_NAME }} --delete

      - run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*"
```

------------------------------------------------------------------------

# 17. CI/CD Flow

``` text
Code Change
     │
git push
     │
     ▼
GitHub
     │
     ▼
GitHub Actions Runner
     │
     ├── Checkout
     ├── npm install
     ├── npm run build
     ├── Login to AWS
     ├── Upload dist to S3
     └── Invalidate CloudFront
     │
     ▼
Website Updated
```

------------------------------------------------------------------------

# 18. Challenges Faced

## AccessDenied

**Reason**

Default Root Object was empty.

**Solution**

``` text
index.html
```

------------------------------------------------------------------------

## Uploaded Wrong Folder

Wrong:

``` text
dist/
```

Correct:

``` text
Contents of dist/
```

------------------------------------------------------------------------

## NoSuchDistribution

Possible reasons:

-   Wrong Distribution ID
-   Wrong AWS Account
-   Wrong GitHub Secret

------------------------------------------------------------------------

## Changes Not Visible

Reason:

CloudFront Cache

Solution:

``` bash
aws cloudfront create-invalidation \
--distribution-id YOUR_DISTRIBUTION_ID \
--paths "/*"
```

------------------------------------------------------------------------

# 19. Best Practices

-   Keep S3 bucket private.
-   Use CloudFront OAC.
-   Store AWS credentials in GitHub Secrets.
-   Never commit secrets.
-   Enable HTTPS.
-   Use cache invalidation after deployment.

------------------------------------------------------------------------

# 20. Common Interview Questions

**Why S3?**

Stores static website files.

**Why CloudFront?**

Caches files closer to users, making the site faster.

**Why GitHub Actions?**

Automates build and deployment.

**Why npm run build?**

Creates an optimized production build.

**Why upload dist folder contents?**

The compiled application lives inside `dist`.

**Why invalidate CloudFront?**

To serve the latest files instead of cached ones.

------------------------------------------------------------------------

# 21. Summary

You learned:

-   Create React App
-   Build React App
-   Git & GitHub
-   Amazon S3
-   Static Website Hosting
-   CloudFront
-   Origin Access Control
-   Default Root Object
-   React Router Support
-   IAM User
-   GitHub Secrets
-   GitHub Actions
-   CI/CD Pipeline
-   CloudFront Cache Invalidation
-   Troubleshooting

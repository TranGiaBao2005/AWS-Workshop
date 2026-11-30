---
title : "Workshop"
date : 2024-01-01
weight : 5
chapter : false
pre : " <b> 5. </b> "
---

# Deploying AWS Infrastructure for the AI Exam Maker Platform

#### Overview

In this workshop, we architect, provision, validate, and tear down the end-to-end cloud infrastructure on **AWS (`ap-southeast-1` — Singapore)** for **AI Exam Maker** — an AI-assisted question bank and exam authoring platform — aligned with the **AWS Well-Architected Framework** (Least Privilege IAM, zero NAT Gateways, no open SSH port 22, zero long-lived Access Keys) within a **$200.00/Quarterly** budget ceiling.

#### Workshop Structure (FCAJ Standard)

1. [5.1. Overview, Architecture & Cost](5.1-Workshop-overview/)
2. [5.2. Prerequisites](5.2-Prerequisites/)
3. [5.3. Amazon Cognito Setup (User Pool, SPA PKCE & 3 Groups)](5.3-Cognito/)
4. [5.4. Amazon RDS PostgreSQL 16 Database Setup](5.4-RDS-PostgreSQL/)
5. [5.5. Amazon SQS & Dead-Letter Queue Setup](5.5-SQS-And-DLQ/)
6. [5.6. Centralized Configuration with SSM Parameter Store](5.6-SSM-Parameter-Store/)
7. [5.7. Amazon SNS Alerts & CloudWatch Monitoring Setup](5.7-CloudWatch-And-SNS/)
8. [5.8. Cost Control with AWS Budgets ($200/Quarter)](5.8-AWS-Budgets/)
9. [5.9. IAM Roles & S3 Artifact Bucket Setup for CI/CD](5.9-IAM-And-S3-CD/)
10. [5.10. Testing, Validation & Demo](5.10-Testing-And-Demo/)
11. [5.11. Foundation Network & Security Evidence](5.11-foundation-network/)
12. [5.12. EC2, EBS, Elastic IP & SSM Runtime](5.12-ec2-ssm-runtime/)
13. [5.13. Domain, S3 & Delivery Architecture](5.13-domain-s3-delivery/)
14. [5.14. GitHub OIDC & CI/CD Evidence](5.14-github-oidc-cicd/)
15. [5.15. Cognito Authentication & Verification](5.15-cognito-auth-verification/)
16. [5.16. Clean up](5.16-Cleanup/)

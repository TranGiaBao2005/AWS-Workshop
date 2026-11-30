---
title: "Blogs Posted"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section indexes in-depth technical blogs and cloud architectural analyses published to the [AWS Study Group - First Cloud Journey](https://www.facebook.com/groups/awsstudygroupfcj) community.

---

### [3.1. Blog 1: Introducing AWS Continuum for Code Vulnerabilities](3.1-Blog1/)

- **Original Publication Source:** [AWS News Blog (October 22, 2026)](https://aws.amazon.com/blogs/aws/aws-continuum-for-code-vulnerabilities-is-now-generally-available/)
- **Author:** Esra Kayabali (Principal Solutions Architect at AWS)
- **Community Post Proof:** [View published post on AWS Study Group Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2319591015472524/)
- **Summary:** An in-depth architectural exploration of **AWS Continuum for code vulnerabilities**, generally available as of October 22, 2026. Continuum establishes an autonomous DevSecOps paradigm by constructing a bidirectional Context Graph merging repository source code with live AWS infrastructure telemetry (AWS Config, VPC routing, IAM). It actively validates exploitable vulnerabilities inside isolated sandboxes with reproducible proof-of-concept tests and leverages frontier AI models to synthesize code patches delivered directly as automated Pull Requests on GitHub/GitLab, upholding strict human-in-the-loop review controls.

---

### [3.2. Blog 2: When CloudFront Is Not Available: A Fallback with S3, Systems Manager, and EC2](3.2-Blog2/)

- **Team Authors:** AI Exam Maker Engineering Team (First Cloud AI Journey).
- **Summary:** Practical guide to a controlled static frontend fallback pipeline (`GitHub Actions → Amazon S3 → AWS Systems Manager → Amazon EC2 → Nginx`) when CloudFront is unavailable, leveraging keyless GitHub OIDC, SHA-256 checksum verification, and atomic `current` symlink rollback.

---

### [3.3. Blog 3: Introducing AI Exam Maker: AI-Assisted Question Generation and Exam Management on AWS](3.3-Blog3/)

- **Team Authors:** AI Exam Maker Engineering Team (First Cloud AI Journey).
- **Community Post Proof:** [View published post on AWS Study Group Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351215095643449/)
- **Summary:** Architectural walkthrough and engineering trade-offs behind **AI Exam Maker** on AWS (`ap-southeast-1`) within a USD 200 credit budget — combining Next.js static export, .NET 10 API & Worker, Amazon RDS PostgreSQL 16, Amazon SQS + DLQ, Amazon Bedrock, and department-level exam approval workflows.

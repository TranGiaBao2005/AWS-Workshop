---
title: "Blog 3: Introducing AI Exam Maker: AI-Assisted Question Generation and Exam Management on AWS"
menuTitle: "Blog 3: Introducing AI Exam Maker: AI-Assisted Question Generation and Exam Management on AWS"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## 1. Background & The Exam Preparation Challenge

Preparing an exam involves more than writing questions. Teachers must select appropriate topics, balance cognitive levels, verify answers, and coordinate reviews within their subject department. When questions and exam documents are scattered across separate files, reusing content and identifying the approved version becomes difficult.

Generative AI can accelerate question drafting, but its output still requires careful inspection. A generated question may contain an incorrect answer, an inconsistent explanation, or content that does not match the requested learning objectives.

Our team is building **AI Exam Maker** to connect AI-assisted drafting with a controlled exam preparation workflow. The application provides question generation, a reusable question bank, question approval, exam versioning, publication, and export for Vietnamese high school teachers.

The project is developed within the FCJ/FCAJ program, with a **USD 200 AWS credit budget for development and demonstration**. This constraint influences both the deployment architecture and the controls around AI consumption.

---

## 2. Architectural Design: How AI Exam Maker Operates

AI Exam Maker combines a static frontend, a .NET API, an asynchronous worker, and PostgreSQL. Its frontend screens and backend services cover the workflow from question generation to exam publication and export.

![AI Exam Maker AWS architecture numbered 1–16](/images/3-BlogsPosted/3.3-Blog3/ai-exam-maker-aws-numbered.png)

*Figure 1. Proposed AI Exam Maker architecture in AWS Asia Pacific (Singapore).*

The architecture consists of five core components:

- **Static Frontend Delivery:** The frontend uses Next.js App Router, TypeScript, and Tailwind CSS, built as a static export. Nginx on the EC2 instance serves these files directly and forwards `/api/*` requests to the .NET API, so the web application and API share one domain. Amazon S3 stores release packages used during deployment.
- **Authentication and Authorization:** Amazon Cognito handles sign-in. The API validates access tokens and checks the user's role, department, and active status in PostgreSQL. Authorization also considers resource ownership and workflow state.
- **Backend and Persistent Storage:** ASP.NET Core Web API on .NET 10 implements business operations, with Entity Framework Core handling persistence. The API and a separate .NET Worker share one EC2 instance. Amazon RDS for PostgreSQL runs Single-AZ in a private subnet.
- **Asynchronous AI Generation:** The API creates a generation job and sends its identifier to Amazon SQS. The worker calls Amazon Bedrock, validates the response, and saves generated questions as drafts. The frontend polls the API to display job status. Controlled retries and a dead-letter queue support failure recovery.
- **Deployment and Operational Controls:** The deployment workflow uses GitHub Actions with OIDC and SSM Run Command, avoiding long-lived AWS access keys and inbound SSH access. Parameter Store supplies sensitive configuration, IAM limits permissions, and CloudWatch supports monitoring. CloudWatch alarms connect to Amazon SNS for email notifications.

Users reach the application through a domain pointing to the EC2 instance's Elastic IP. Nginx terminates HTTPS using a Let's Encrypt certificate.

To fit the demonstration budget, the deployment does not use a CDN, an Application Load Balancer, a NAT Gateway, or Multi-AZ. These choices limit availability and would need reassessment for a larger production deployment.

---

## 3. Workflow Tour: From AI-Generated Questions to Published Exams

The application connects generation, review, approval, exam assembly, and publication through explicit workflow states.

**Step 1 — Configure a generation request**
A teacher selects the subject, grade, chapter, question type, and cognitive level. A free-text note allows additional instructions. Before accepting the request, the API checks permissions and the daily request quota: **10 requests per user, with up to 10 questions each**. The worker also enforces per-user and system-wide token ceilings **before every model call**. The interface warns users not to enter personal data or copyrighted material because the configured Bedrock `global.*` inference profile can route processing outside Singapore.

**Step 2 — Process the request in the background**
The API records the job and sends a message to SQS. The worker claims the job, calls Bedrock, validates the output, and stores the results. The interface displays queued, running, successful, or failed states. Because SQS can deliver a message more than once, the worker uses job-level safeguards and database constraints to prevent duplicate processing and duplicate writes.

**Step 3 — Review generated questions**
AI-generated questions remain drafts. Teachers inspect the question text, answer options, correct answers, explanations, and mathematical notation. Duplicate filtering automatically drops repeated questions within the generated batch and questions that match the existing bank for the same subject and chapter. The teacher must explicitly select **"Đã rà soát" — "Reviewed"** before submitting an AI-generated question for approval.

An optional answer verification step calls the model again to solve the question independently, without showing the original answer, recording whether the answers agree or disagree (supported for **multiple-choice, true/false, and short-answer questions**; essays require human assessment).

**Step 4 — Approve questions within the department**
A department head approves or rejects submitted questions. Rejected questions return with feedback for revision. Users cannot approve their own content. If the author is a department head, another head in the same department performs the review (or an administrator when no other head is available). Approved questions become available for reuse within the department.

**Step 5 — Assemble and submit an exam version**
Teachers select questions from the bank and assemble an exam. Before an exam version can be submitted, **every included question must already be approved**. Submission freezes the version's content through snapshots so later edits to source questions do not silently change the exam under review. A department head in the same department, or an administrator, then approves the version or returns it with feedback.

**Step 6 — Publish and export**
An administrator publishes an approved version. **Publication marks an approved version as the official one; each exam has at most one published version at a time.** Only **submitted, approved, or published versions** can be exported, subject to access permissions. The MVP exports PDF through the browser's print functionality, with KaTeX rendering mathematical formulas. The student paper is constructed from an explicit whitelist of permitted fields so answers and explanations are never included; a separate answer document is served according to access permissions.

---

## 4. Engineering Challenges & Design Trade-offs

- **Keeping AI output under human control:** Output validation checks structure, automatic duplicate filtering removes repeated questions, and optional independent answer verification provides an additional review signal. Teachers must mark AI-generated questions as reviewed, and an independent reviewer approves them before use in submitted exams.
- **Preserving exam integrity:** Question approval, exam approval, and publication are separate operations. Snapshots preserve the exact content under review, while the publication rule identifies one official version per exam.
- **Protecting private content and answers:** Permissions depend on role, department, ownership, and content state, enforced on every API operation. Student export applies data minimization using a field whitelist.
- **Handling retries without duplicate content:** Job claiming, database constraints, bounded retries, and DLQ tracking prevent repeated SQS delivery from writing duplicate records.
- **Balancing inference access and data location:** The `global.*` Bedrock inference profile provides routing flexibility outside Singapore; the interface makes this trade-off visible and warns teachers against entering personal or copyrighted data.
- **Controlling cost within a small deployment:** Sharing EC2 between API and worker and running Single-AZ RDS reduces infrastructure cost while trading off availability. Request quotas, token ceilings, and AWS Budgets alerts keep spending under USD 200.

---

## 5. Key Takeaways for Cloud and Application Developers

1. **AI generation needs an accountable workflow.** Drafting, teacher review, independent approval, versioning, and publication each serve a distinct purpose.
2. **Asynchronous processing requires explicit recovery rules.** A queue separates generation from interactive requests, while duplicate delivery and retries require idempotent handling.
3. **Security includes both access control and output construction.** Resource-level permissions protect content, and whitelisted student exports prevent answer leakage.
4. **Infrastructure choices should expose their trade-offs.** A compact demonstration deployment lowers cost and simplifies operations while clearly documenting availability and data-residency boundaries.

Future extensions include document-grounded generation, automatic exam assembly from blueprints, multiple exam variants, and DOCX export.

---

### References & Community Post

- **Community Post Proof:** [Facebook AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2351215095643449/)
- **Project Repository:** [AI Exam Bank project repository](https://github.com/flwndyy/new-ai-exam-maker.git)
- **AWS Docs:** [Amazon SQS standard queue delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)
- **AWS Docs:** [AWS Budgets alerts and actions](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html)

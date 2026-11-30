---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at the **AWS – First Cloud AI Journey Program** as a **Student Intern (Referred by FPT University)** from **September 14, 2026** to **November 30, 2026**, I had the opportunity to learn, practice, and apply the **Software Engineering** knowledge acquired at **FPT University** to a real-world cloud computing environment.  
I completed an intensive **11-week hands-on AWS curriculum** (spanning VPC networking, EC2 Auto Scaling, RDS Multi-AZ, DynamoDB, ElastiCache Redis, Route 53 Hybrid DNS, Service Quotas governance, serverless cost optimization with AWS Lambda & Slack, and observability with Grafana & CloudWatch Advanced, as well as IaC, Migration, Containers, Data Lakes, and Amazon Bedrock), published a technical community article on **AWS Continuum**, and attended in-person technical workshops at the AWS Vietnam Office—significantly strengthening my skills in **cloud architecture design, AWS CLI/Boto3 automation, FinOps cost control, troubleshooting, and bilingual technical reporting**.  

In terms of work ethic, I consistently completed weekly tasks on schedule, complied with account security guidelines, and actively engaged with Mentors and fellow interns to improve learning efficiency.

To objectively reflect on my internship period, I evaluate my performance based on the **8 official FCAJ criteria** with specific commentary:

| No. | Evaluation Criteria (FCAJ Criteria) | Specific Commentary | Good | Fair | Average |
| :-: | :--- | :--- | :-: | :-: | :-: |
| 1 | **Technical knowledge** | Mastered core AWS cloud infrastructure (VPC, EC2, RDS, S3, IAM, SQS), Well-Architected design principles, AI services (Amazon Bedrock), and successfully deployed the end-to-end AI Exam Maker system. | ✅ | ☐ | ☐ |
| 2 | **Self-learning & research** | Proactively read official AWS Documentation, researched new services (AWS Continuum for code vulnerabilities), and analyzed AgentCore memory architectures. Complex multi-VPC hybrid routing initially required additional study time. | ☐ | ✅ | ☐ |
| 3 | **Proactiveness** | Independently constructed test labs, investigated CloudWatch Logs to isolate root causes before requesting help, and proposed fallback CI/CD mechanisms using SSM and S3. | ✅ | ☐ | ☐ |
| 4 | **Discipline & compliance** | Maintained daily bilingual worklogs, strictly adhered to resource teardown procedures (preventing surprise charges beyond the $200 budget), and attended all on-site sessions. | ✅ | ☐ | ☐ |
| 5 | **Communication skills** | Reported technical progress clearly, authored comprehensive bilingual (EN/VI) technical documentation, and actively engaged with Mentors and guest speakers during live tech talks. | ✅ | ☐ | ☐ |
| 6 | **Teamwork** | Collaborated seamlessly with teammates on the AI Exam Maker project, maintained clear Dev-Ops separation of concerns, and assisted peers in testing and observability measurement. | ✅ | ☐ | ☐ |
| 7 | **Problem-solving** | Applied systematic layered troubleshooting (Network ➔ Compute ➔ Security ➔ Application), successfully resolving SSL/Nginx configuration issues, SQS DLQ redrive, rate limiting, and IAM Least Privilege boundaries. | ✅ | ☐ | ☐ |
| 8 | **Contribution to Workshop** | Directly designed the AWS-standard architecture diagram, authored automated infrastructure verification scripts, and completed the 14-section workshop guide from initial setup to cleanup and cost governance. | ✅ | ☐ | ☐ |

### Needs Improvement

* **Shortening Ramp-Up Time on Complex Architectures:** When approaching advanced multi-service topologies for the first time (such as multi-VPC Hybrid DNS forwarding, cross-service IAM/Lake Formation permissions, or two-door AI Agent authentication), it initially took me extra time reading documentation and running trial tests to fully understand the underlying mechanics. Moving forward, I aim to sketch end-to-end data and permission flows before configuring resources so I can grasp new services faster.
* **Maintaining Strict Post-Lab Teardown & Cost Audits:** Continue enforcing a multi-region check after every lab session to ensure hidden resources (such as unassociated Elastic IPs, WAF Web ACLs, or snapshots) are cleaned up immediately.

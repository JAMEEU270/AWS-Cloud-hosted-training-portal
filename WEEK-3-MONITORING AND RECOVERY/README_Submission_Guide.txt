WEEK 3 — FINAL ALIGNMENT TO ORIGINAL WEEK 2 PROJECT

Files:
1. Week3_Monitoring_and_Recovery_Plan.pdf
2. Week3_Architecture_Improvement.png
3. Week3_Monitoring_Alert_Matrix.csv
4. Week3_Recovery_Test_Checklist.pdf

This version uses the exact Week 2 architecture and operating assumptions supplied by the student:
- Region assumption: Africa (Cape Town), af-south-1, subject to latency/service availability validation for Nigerian users.
- 100 registered users and approximately 20 concurrent users.
- Route 53 -> CloudFront -> AWS WAF -> ALB -> private EC2 app.
- EC2 Auto Scaling Group, 2 x t3.small initial, one per AZ.
- Amazon RDS for PostgreSQL, db.t3.small Multi-AZ initial.
- Private S3, SSE-KMS, versioning, lifecycle, pre-signed URLs.
- Cognito, IAM/MFA, Secrets Manager, KMS, CloudWatch, CloudTrail.
- Week 2 recovery objectives RPO <=1 hour / RTO <=4 hours.
- Week 3 target RPO <=30 minutes / RTO <=2 hours.
- Week 2 indicative monthly estimate USD 231.56; Week 3 incremental costs are identified, not guessed.

Important:
- This is a design-only proposal. No AWS deployment or live recovery is claimed.
- A tabletop test is not the same as a technical restore.
- Verify current af-south-1 service availability and AWS Pricing Calculator estimates before implementation.
- Student and Cohort/Class fields and assessment deadline are intentionally not included.

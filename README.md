# AWS & DevOps Internship Portfolio

A structured portfolio of AWS and DevOps internship learning, practical exercises, and project evidence. The repository brings together day-wise notes, class PDFs, screenshots, a VPC peering project report, and LinkedIn updates.

**Browse:** [Learning timeline](#learning-timeline) · [VPC peering project](#featured-project-aws-vpc-peering) · [Technology overview](#technology-overview) · [Repository map](#repository-map) · [LinkedIn updates](#linkedin-updates)

## Internship overview

The documented sessions cover cloud computing and AWS pricing, AWS global infrastructure, EC2, IAM and security, storage, DevOps practices, CI/CD, and Docker. Practical records include an EC2 web-server and file-transfer exercise and a mini project connecting private workloads across two VPCs.

## Learning timeline

The table lists only sessions and dates represented in this repository; gaps in day numbers are intentional.

| Day | Class date | Session | Notes and materials | Practical evidence |
|---:|---|---|---|---|
| 1 | 3 November 2026 | Cloud computing basics and AWS pricing | [Session notes](01_Cloud_Fundamentals/README.md) · [Class PDF](01_Cloud_Fundamentals/Cloud_Computing_Basics_and_AWS_Pricing.pdf) | — |
| 2 | 4 November 2026 | EC2 web-server deployment and file transfer | [Session notes](02_AWS_Services/README.md) | [10 screenshots](02_AWS_Services/evidence/) |
| 3 | 5 November 2026 | AWS global infrastructure | [Session notes](03_AWS_Infrastructure/README.md) · [Class PDF](03_AWS_Infrastructure/AWS_Global_Infrastructure_Day_3.pdf) | — |
| 7 | 9 November 2026 | IAM: Identity and Access Management (Class 4) | [Session notes](07_AWS_Security/README.md) · [Class PDF](07_AWS_Security/IAM_Day_7_Class_4.pdf) | — |
| 8 | 10 November 2026 | EC2 launch concepts, instance types, pricing, and security groups | [Session notes](08_EC2_Launch_Concepts/README.md) · [Class PDF](08_EC2_Launch_Concepts/EC2_Day_8.pdf) | — |
| 9 | 11 November 2026 | IAM, MFA, shared responsibility, and EC2 basics | [Session notes](09_AWS_Security_EC2_Basics/README.md) · [Study PDF](09_AWS_Security_EC2_Basics/Day_09_IAM_MFA_Shared_Responsibility_EC2_Basics.pdf) | — |
| 10 | 12 November 2026 | EC2 lab: Apache, EBS volumes, and snapshots | [Session notes](10_EC2_Hands_On_Lab/README.md) · [Learning notes PDF](10_EC2_Hands_On_Lab/Day_10_EC2_Apache_EBS_Learning_Notes.pdf) | — |
| 11 | 13 November 2026 | Introduction to DevOps | [Session notes](11_Introduction_to_DevOps/README.md) · [Learning notes PDF](11_Introduction_to_DevOps/Day_11_Introduction_to_DevOps_Learning_Notes.pdf) | — |
| 14 | 16 November 2026 | DevOps lifecycle, CI/CD, and Docker | [Session notes](14_DevOps_CI_CD_Containerization_Docker/README.md) · [Learning notes PDF](14_DevOps_CI_CD_Containerization_Docker/Day_14_DevOps_CI_CD_Containerization_Docker_Learning_Notes.pdf) | — |
| 15 | 17 November 2026 | Docker components, images, and containers | [Session notes](15_Docker_Components_Images_Containers/README.md) · [Learning notes PDF](15_Docker_Components_Images_Containers/Day_15_Docker_Components_Images_Containers_Notes.pdf) | — |

## Featured project: AWS VPC Peering

The mini project documents private IPv4 connectivity between two non-overlapping VPCs. A public bastion host provides the administration path to private EC2 instances; VPC peering and routes support connectivity between the application instances.

- [Project overview, architecture, implementation, and validation](Mini_Project_1/README.md)
- [Full 31-page implementation and evidence report](Mini_Project_1/EWB_VPC_Peering.pdf)
- [Architecture diagram](Mini_Project_1/evidence/01-architecture.png)
- [All project screenshots and evidence](Mini_Project_1/evidence/)

The project notes report successful connectivity tests in both directions, a captured interruption and recovery, bastion-based SSH access, and cleanup evidence.

## Technology overview

Services and tools listed here appear in the repository’s notes or practical documentation. Mention in class notes does not imply hands-on implementation.

**Practical records and project evidence:** Amazon EC2, Amazon Linux 2023, Apache HTTP Server, SSH, WinSCP/SFTP, Elastic IP, VPCs, subnets, internet gateways, route tables, VPC peering, and security groups.

**Covered in session notes and learning materials:** AWS IAM, MFA, KMS, S3, EBS, EFS, RDS, Aurora, DynamoDB, Lambda, Elastic Beanstalk, Lightsail, Outposts, Elastic Load Balancing, CloudWatch, CloudFormation, CloudFront, ECS, ECR, EKS, and Fargate; Git, GitHub, Bitbucket, CI/CD, Ansible, Puppet, Prometheus, Grafana, CloudTrail, Docker, and Docker Desktop.

## Repository map

```text
.
├── 01_Cloud_Fundamentals/                 # Day 1 notes and PDF
├── 02_AWS_Services/                       # Day 2 practical notes and screenshots
├── 03_AWS_Infrastructure/                 # Day 3 notes and PDF
├── 07_AWS_Security/                       # Day 7 notes and PDF
├── 08_EC2_Launch_Concepts/                # Day 8 notes and PDF
├── 09_AWS_Security_EC2_Basics/            # Day 9 notes and PDF
├── 10_EC2_Hands_On_Lab/                   # Day 10 notes and PDF
├── 11_Introduction_to_DevOps/             # Day 11 notes and PDF
├── 14_DevOps_CI_CD_Containerization_Docker/ # Day 14 notes and PDF
├── 15_Docker_Components_Images_Containers/  # Day 15 notes and PDF
├── Mini_Project_1/                        # VPC peering report, notes, evidence
└── LinkedIn_Posts/                        # Post copies and links to updates
```

## LinkedIn updates

- [Day 1 – Cloud Computing Basics and AWS Pricing](LinkedIn_Posts/Day_01.md) · [Published post](https://lnkd.in/p/gR9t_mtx) · [Post copy](LinkedIn_Posts/Day_01_Post.md)
- [Day 2 – EC2 Web Server Deployment & File Transfer](LinkedIn_Posts/Day_02.md) · [Published post](https://lnkd.in/p/gKSxdrJq) · [Post copy](LinkedIn_Posts/Day_02_Post.md)
- [Day 3 – AWS Global Infrastructure](LinkedIn_Posts/Day_03.md) · [Published post](https://lnkd.in/p/gGZVW7sc) · [Post copy](LinkedIn_Posts/Day_03_Post.md)
- [Day 7 – IAM: Identity and Access Management (Class 4)](LinkedIn_Posts/Day_07.md) · [Published post](https://lnkd.in/p/g_PGHxsm) · [Post copy](LinkedIn_Posts/Day_07_Post.md)
- [Day 8 – EC2 Launch Concepts](LinkedIn_Posts/Day_08.md) · [Published post](https://lnkd.in/p/gCVJ_KYq) · [Post copy](LinkedIn_Posts/Day_08_Post.md)
- [Day 9 – IAM, MFA, Shared Responsibility Model and EC2 Basics](LinkedIn_Posts/Day_09.md) · [Published post](https://lnkd.in/p/gJUGmzRz) · [Post copy](LinkedIn_Posts/Day_09_Post.md)
- [Day 10 – EC2 Hands-On Lab: Apache, EBS and Snapshots](LinkedIn_Posts/Day_10.md) · [Post copy](LinkedIn_Posts/Day_10_Post.md) · Not published yet
- [Mini Project 1 – AWS VPC Peering](LinkedIn_Posts/Mini_Project_1.md) · [Published post](https://lnkd.in/p/gMusnbMH) · [Post copy](LinkedIn_Posts/Mini_Project_1_Post.md)

---

*This portfolio reflects the sessions, materials, and evidence currently included in the repository.*

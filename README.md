<p align="center">
  <img src="koi/koi.gif" width="256" alt="My koi" />
</p>

# Hi, I'm Rishekesh 👋

**Freelance AWS Cloud & Generative AI Engineer · Bedrock · Serverless · Backend APIs · Melbourne, Australia (remote worldwide)**

I help startups and small businesses put AI and the cloud to work: AI features grounded in your own data, serverless backends that cost little to run, and AWS setups that are secure, monitored and documented. I take projects from an empty AWS account to a production system you can hand to anyone.

[![Hire me](https://img.shields.io/badge/Available%20for-freelance%20projects-2ea44f?style=flat)](mailto:rishekeshris@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rishekesh--b-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rishekesh-b-95641120b)
[![Email](https://img.shields.io/badge/Email-rishekeshris%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:rishekeshris@gmail.com)
![AWS Certified Cloud Practitioner](https://img.shields.io/badge/AWS-Certified%20Cloud%20Practitioner-FF9900?style=flat&logo=amazonwebservices&logoColor=white)

---

## 🧰 What I can build for you

- **AI features on AWS Bedrock:** document analysis, AI assistants and LLM-powered workflows that work from your own data
- **Serverless backends & APIs:** Lambda, API Gateway, DynamoDB and PostgreSQL, tested and fast
- **AWS setup done right:** least-privilege IAM, multi-account structure, budget alerts, CloudWatch alarms and dashboards
- **CI/CD & deployment:** GitHub Actions pipelines, containerised services and automatic rollback
- **Rescue & hardening:** finding the root cause of production issues, reducing cost and closing security gaps

**How I work:** a clear plan and fixed milestones up front, everything built in *your* AWS account, and handover docs so you're never locked in.

---

## 🚀 Case studies

### [AI Resume Analyzer](https://github.com/RisheDubs/ai-resume-analyzer) · [▶ Live demo](https://d13hnc4jdk2cj2.cloudfront.net/)
**Problem:** job seekers can't tell why their resume gets filtered out by applicant tracking systems.
**Solution:** an event-driven serverless pipeline that reads an uploaded resume and returns an ATS score, missing keywords and specific fixes in about 30 seconds.

- **Architecture:** S3 → Lambda → Textract → Bedrock → DynamoDB, behind API Gateway and CloudFront, all as Infrastructure as Code (AWS SAM)
- **Cost & security:** layered file validation rejects bad uploads *before* any paid AI call; least-privilege IAM, private storage, throttling and automatic 30-day data deletion
- **Observability:** CloudWatch metric filters, alarms and a dashboard, which I used to diagnose and fix a real production failure

`Python` `Amazon Bedrock` `Textract` `Lambda` `DynamoDB` `API Gateway` `CloudFront` `AWS SAM` `Cognito`

### [AI-Powered Cake Ordering Platform](https://github.com/RisheDubs/cake-shop) · *in progress*
**Problem:** a small business answering the same price and delivery questions by hand.
**Solution:** an ordering platform with an AI assistant that uses tool calling to answer from the live menu and prices only, never invented facts.

- **Foundation:** secure multi-account AWS setup (Organizations, IAM Identity Center SSO, budget alerts) designed for low running cost
- **Quality gates:** a test-driven REST API, with GitHub Actions running linting, formatting and race-enabled tests on every pull request

`Go` `Lambda` `DynamoDB` `Claude tool calling` `AWS Organizations` `GitHub Actions` `TDD`

### [Inkwell](https://github.com/RisheDubs/inkwell) · *in progress*
A private journal app with Cognito auth, encrypted S3 storage, Docker, CI and a full unit and integration test suite. Opt-in Bedrock AI features and Terraform infrastructure are next.

`Go` `MongoDB` `Docker` `Cognito` `S3` `GitHub Actions`

---

## 💼 Production experience

- **Ploviti:** owned the AWS infrastructure and backend API for a new product, from an empty account to a monitored production system
  - Sustained **99.7% uptime** by investigating every CloudWatch alarm to root cause
  - Kept API responses **under 200 ms** through PostgreSQL schema design and query tuning
  - Built CI/CD in GitHub Actions with containerised services and **automatic rollback**
- **Confidential client:** built, deployed and supported backend services and REST APIs end to end, traced production issues from logs to root cause, and wrote the design, API and deployment docs the team relied on

---

## 🛠️ Tech I work with

**AI**
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-01A88D?style=flat&logo=amazonwebservices&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![Textract](https://img.shields.io/badge/Textract-232F3E?style=flat&logo=amazonwebservices&logoColor=white)

**Cloud & infrastructure**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Languages & backend**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)

**AWS services I use most:** Bedrock · Lambda · API Gateway · S3 · DynamoDB · RDS · Cognito · CloudFront · CloudWatch · IAM · VPC · EC2

---

## 🌱 Right now

- **Available for freelance and contract projects:** AI features, serverless backends and AWS setup
- Building a FastAPI + Bedrock RAG chatbot (chat with your own documents) as an open-source reference project
- Studying for the **AWS Solutions Architect – Associate**

## 🎓 Education

- **M.S. Information Technology**, RMIT University, Melbourne (2025): Cloud Computing, Distributed Systems, Cybersecurity
- **B.E. Computer Science**, Kumaraguru College of Technology, India (2023): Operating Systems, Computer Networks

---

<p align="center"><b>Have something manual, slow or expensive you'd like to fix with AI or the cloud?</b><br/><i>Message me on <a href="https://www.linkedin.com/in/rishekesh-b-95641120b">LinkedIn</a> or <a href="mailto:rishekeshris@gmail.com">email</a>. I'll reply with a plan and timeline.</i></p>

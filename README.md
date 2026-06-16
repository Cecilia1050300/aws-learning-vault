# My AWS Cloud Journey 🚀

[![AWS Certified](https://img.shields.io/badge/AWS-Solutions%20Architect%20--%20Associate-orange?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📝 Description / 專案簡介

### 🌐 English
Welcome to my AWS project vault! This repository serves as my hands-on cloud portfolio and a practical laboratory for mastering AWS architecture. Moving beyond pure theoretical exam preparation, I am building over 15 real-world cloud projects—ranging from core infrastructure to advanced serverless applications and automation workflows. 

Every project in this repository includes comprehensive architecture diagrams, step-by-step implementations, and detailed troubleshooting logs. Through this journey, I aim to bridge the gap between cloud theory and production-grade engineering while systematically preparing for the AWS Solutions Architect - Associate (SAA) certification.

### 繁體中文
歡迎來到我的 AWS 雲端實戰庫！這個 Repository 是我個人的雲端作品集，也是我淬鍊 AWS 架構設計的實作實驗室。為了擺脫單純考證照的「紙上談兵」，我給自己安排了 15 個以上的真實雲端專案挑戰——涵蓋基礎網路、核心儲存、Serverless（無伺服器）架構、自動化運維以及高可用性系統。

這裡的每個專案都包含我親自繪製的系統架構圖（Architecture Diagram）、實作指南，以及寶貴的踩坑與除錯紀錄（Troubleshooting Logs）。我希望透過這種「肌肉記憶」的動手實作，將雲端理論真正轉化為解決現實問題的工程能力，並全面備考 AWS Solutions Architect - Associate (SAA) 認證。

---

## 🗺️ Learning Roadmap & Progress (學習進度條)

### 📌 Phase 1: Cloud Foundation (基礎打底篇)
- [ ] **01-kickstart-s3-cloudfront**  
  *Static Website Hosting with global CDN speedup.*
- [ ] **02-vpc-ec2-ssh-basics**  
  *Custom VPC layout with Public Subnets, Route Tables, and secure SSH configuration.*

### ⚡ Phase 2: Serverless Core & Automation (無伺服器與自動化篇)
- [ ] **03-s3-event-lambda-sns**  
  *Event-Driven Architecture: Automated pipeline triggered by S3 uploads to send SNS alerts.*
- [ ] **04-serverless-url-shortener**  
  *Scalable URL shortener application powered by API Gateway, Lambda, and DynamoDB.*
- [ ] **05-automated-image-processing**  
  *Media processing workflow using Lambda and S3 events for on-the-fly image optimization.*

### 🛡️ Phase 3: High Availability & Monitoring (高級運維與監控篇)
- [ ] **06-realtime-log-dashboard**  
  *Centralized log management via CloudWatch Logs with custom metric filters and alarms.*
- [ ] **07-cost-optimization-bot**  
  *Automated Lambda cron job to audit unattached EBS volumes and alert via SNS.*
- [ ] **08-disaster-recovery-simulation**  
  *Multi-region backup and failover simulation for business continuity.*

---

## 🛠️ Project Structure Template (專案目錄範例)

Each project folder is organized as follows to ensure absolute clarity:

```text
📂 project-name/
├── 🗺️ architecture.png     # System architecture diagram (built with Eraser.io / Draw.io)
├── 📝 README.md             # Project goal, AWS concepts learned, and troubleshooting log
└── 📂 src/                  # Source code (Lambda functions, HTML/CSS, scripts)

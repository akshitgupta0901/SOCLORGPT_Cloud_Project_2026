# SOCLORGPT

**LLM-Based Cloud Log Intelligence Platform for Security Operation Centers using Retrieval-Augmented Generation**

## Project Title
SOCLORGPT — LLM-Based Cloud Log Intelligence Platform for Security Operation Centers using Retrieval-Augmented Generation

## Course
BCSE355L — Cloud Architecture Design
Instructor: Dr. Priya V

## Team Members
Akshit Gupta (Reg No: 24BIT0397) — individual project, all components completed solely by this student

## Problem Statement
Security Operation Centers (SOCs) face an escalating volume of cloud-native log data — AWS CloudTrail API events, VPC Flow Logs, GuardDuty findings, and application logs — that far exceeds what analysts can manually triage. Existing SIEM tools rely on static, rule-based correlation, producing high false-positive rates and burying genuine attack signals under routine activity. Most existing LLM-based approaches analyze a single log source in isolation or apply generic text-chunking methods poorly suited to structured, high-volume log formats.

## Objectives
1. Design and implement a RAG pipeline that correlates CloudTrail, VPC Flow Logs, and GuardDuty findings within a single retrieval index.
2. Develop a log-aware chunking strategy that preserves structured log semantics (entity, timestamp, event type) during embedding.
3. Reduce SOC analyst query response time by enabling natural-language question-answering over correlated logs instead of manual log searching.
4. Achieve measurable retrieval precision/recall on a labeled evaluation dataset, targeting improvement over a single-source retrieval baseline.
5. Store and process all log data securely within AWS using least-privilege IAM roles and encryption at rest.
6. Automate incident summary generation from GuardDuty/Security Hub findings via an event-driven pipeline.

## Proposed Architecture / Framework
Two architecture diagrams are provided in `architecture/`:
- **AWS_Architecture.png** — shows AWS service-level data flow, storage, processing, authentication, notifications, and monitoring.
- **System_Architecture.png** — shows the overall project workflow: Ingestion → Log-aware Chunking → Hybrid Retrieval → LLM Generation → Auto-Triage Action.

## Technology Stack
- **Cloud:** Amazon Kinesis Data Firehose, Amazon S3, AWS Lambda, Amazon Bedrock, Amazon OpenSearch Serverless, Amazon API Gateway, Amazon DynamoDB, Amazon EventBridge, Amazon SNS, AWS IAM, Amazon Cognito, Amazon CloudWatch
- **Frontend:** React
- **Backend:** Node.js / Python (Lambda-based)
- **AI/ML:** Amazon Bedrock (embeddings + generation), Retrieval-Augmented Generation (RAG)

## Dataset Details
See `dataset/dataset_description.md` for full details. Primary dataset: AIT Log Data Set v2.0. Secondary/validation dataset: BETH Dataset. A supplementary synthetic CloudTrail/GuardDuty dataset will be generated in a sandbox AWS account.

## Repository Structure
```
SOCLORGPT_Cloud_Project_2026/
├── README.md
├── docs/                  — literature survey, research gap, objectives, novelty, work distribution
├── architecture/          — AWS and system architecture diagrams
├── dataset/               — dataset details, raw/, processed/
├── src/                   — frontend/, backend/, ml_model/, aws/ (implementation — Phase-II)
├── results/                — evaluation results (Phase-II onward)
└── presentation/          — slide decks and presentation material
```

## Individual Contribution
This project is being completed by a single student, who is responsible for all components: literature survey, research gap analysis, proposed architecture, dataset selection, and (in later phases) implementation and evaluation. See `docs/Work_Distribution.md` for details.

## Project Status
Phase-I: Literature survey, research gap analysis, proposed architecture, and dataset selection completed. Code implementation not yet started (planned for Phase-II).

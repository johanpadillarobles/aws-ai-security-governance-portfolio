# AWS Cloud AI Security & Governance Portfolio

Reference architectures, Compliance-as-Code policies, and AI Risk Management artifacts bridging enterprise business domains (Compensation & High-Risk Workforce Systems) with AWS cloud security and global AI regulation (**EU AI Act**, **NIST AI RMF 1.0 / 600-1**, **ISO/IEC 42001**, **OWASP Top 10 for LLM**).

## Portfolio Roadmap & Projects

| # | Project | Security & Governance Focus | Core Stack & Frameworks | Status |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [Secure Enterprise RAG Architecture](./01-secure-rag-aws/) | Least-privilege IAM, private networking, encryption at rest/in transit for sensitive compensation data | AWS IAM, VPC, S3, KMS, API Gateway, Lambda, Amazon Bedrock | In Progress |
| **02** | [Amazon Bedrock Guardrails & Red Teaming](./02-bedrock-guardrails-redteam/) | PII filtering, prompt injection mitigation, blast-radius testing & security telemetry | Amazon Bedrock Guardrails, CloudTrail, GuardDuty, OWASP LLM Top 10 | Planned |
| **03** | [AIIA & Compliance-as-Code (Compensation AI)](./03-aiia-compliance-as-code-aws/) | Mapping EU AI Act Annex III & NIST AI RMF controls directly to enforceable AWS guardrails | AWS Config, Organizations SCPs, KMS, EU AI Act, NIST AI RMF | Planned |
| **04** | [ISO/IEC 42001 AIMS Continuous Evidence Blueprint](./04-iso42001-aws-aims/) | Automated audit evidence collection for enterprise AI governance programs | AWS Audit Manager, Security Hub, ISO/IEC 42001 & 42005 | Planned |

## Certifications & Technical Baseline
* **Active:** Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900) | Azure AI Fundamentals (AI-900)
* **In Progress (2027 Track):** AWS Certified Solutions Architect – Associate (SAA-C03) → AWS Certified Security – Specialty (SCS-C03) → IAPP AI Governance Professional (AIGP)

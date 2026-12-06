# Aryan Tripathi

Cloud architect and Microsoft Certified Trainer, based in Gurugram, India.

I design and deploy systems on Azure, and I write open training material for Microsoft certification exams. Most of what I build is either a production system or something that teaches people how to build one.

[Website](https://www.arytripathi.com) · [Writing](https://aryantripathi.dev) · [LinkedIn](https://www.linkedin.com/in/ary-tripathi/) · [ORCID](https://orcid.org/0009-0007-8157-715X)

---

## Selected work

### [Architecture X-Ray](https://github.com/EricKart/Architecture-X-Ray)
A tool for reasoning about system architectures. Load a design (as a description, a diagram image or a JSON graph) and six independent engines look for ways it fails: reliability, scalability, security, cost, operations and AI. You can take down a component to see the blast radius, trace a request hop by hop, and compare a fix against the original. A second mode generates a full architecture from a one-line brief, including decision records and a cost model.

The analysis is deterministic and runs over a typed graph, so it needs no external services. It is deployed on Azure Container Apps and scales to zero when idle. CI/CD runs through GitHub Actions with OIDC federation and least-privilege roles, so the pipeline stores no long-lived secrets.

`TypeScript` `Next.js` `React Flow` `Vitest` `Azure Container Apps` · [Live](https://architecture-x-ray.greendune-d957aeeb.centralindia.azurecontainerapps.io)

### [AI-200 Prep](https://github.com/EricKart/ai-200-prep)
A free course for the Azure AI Cloud Developer Associate exam: 28 lessons (one per module of the official course), 730 practice questions with hints and per-option explanations, 3 weighted mock exams, cheat sheets, and hands-on Azure labs for all 9 learning paths, each with a cost note and a clean-up step. Content changes go through documented quality gates and review.

`Azure` `AKS` `Container Apps` `Cosmos DB` `PostgreSQL` `Redis` · [Course site](https://aryantripathi.dev/ai-200)

### [AI-901 Study Kit](https://github.com/EricKart/AI901-Study-Kit) · [AI-901 FDP](https://github.com/EricKart/AI901_FDP) · [AZ-900 Study Kit](https://github.com/EricKart/AZ-900_RE)
Teaching kits for faculty and students, written from public Microsoft Learn documentation. Each has study notes, slide decks, original diagrams, PDFs, and a timed quiz portal with a review mode that explains every option. The FDP kit was used to run a three-day AI-901 faculty development programme in July 2026, with runnable Python labs on Microsoft Foundry.

`Microsoft Foundry` `Python` `JavaScript` · [Quiz portal](https://erickart.github.io/AI901-Study-Kit/)

### [CampusConnect](https://github.com/EricKart/campusconnect)
The capstone application for a DevOps and Cloud bootcamp. It is a college networking platform with a Next.js frontend, a FastAPI API, an RQ worker and Postgres. Students take it to production: they containerise it, provision AKS, ACR, private Postgres and Key Vault with Terraform, deploy it with a scan-gated CI/CD pipeline, and monitor it with Prometheus and Grafana.

`FastAPI` `Next.js` `PostgreSQL` `Redis` `Terraform` `Kubernetes`

---

## Tools I use

- **Cloud and infrastructure:** Azure (Container Apps, AKS, ACR, Key Vault, Microsoft Foundry), Terraform, Docker, Kubernetes, GitHub Actions
- **Backend:** Python, FastAPI, SQLAlchemy, Node.js, Express
- **Frontend:** TypeScript, React, Next.js
- **Data:** PostgreSQL, Redis, Cosmos DB, Azure SQL
- **ML:** PyTorch, TensorFlow, scikit-learn

## Certifications

Microsoft Certified Trainer · Azure AI Fundamentals (AI-900) · Azure Data Fundamentals (DP-900)

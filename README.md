# Aryan Tripathi

**Engineer working on AI-native systems: how LLM applications are designed, where they fail, and what they cost to run.**

I started in full-stack and cloud engineering, and that is still the foundation: APIs, databases, infrastructure, and the system design that connects them. Now I work where those layers meet AI, on retrieval pipelines, caches, tokenizers and evaluation. I design applications with the model as part of the architecture from the start, not as a feature added later.

Gurugram, India · Microsoft Certified Trainer

[![Website](https://img.shields.io/badge/arytripathi.com-0d1117?style=flat-square&logo=googlechrome&logoColor=white)](https://www.arytripathi.com)
[![Writing](https://img.shields.io/badge/writing-0d1117?style=flat-square&logo=substack&logoColor=white)](https://aryantripathi.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ary-tripathi/)
[![ORCID](https://img.shields.io/badge/ORCID-0d1117?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0007-8157-715X)

---

### Currently building

**[ragtomb](https://github.com/EricKart/ragtomb)** · *in progress, week 2 of 5*\
Measures how long a RAG application keeps serving a document after it has been deleted or a user's access has been revoked, and finds which layer is leaking it: the semantic cache, the vector index, a read replica, the sync worker, or session memory. It works as a black box against any HTTP endpoint. It ships with a deliberately leaky reference stack where each failure mode can be switched on or off, so every measurement is checked against a known answer.\
`Python` `FastAPI` `Postgres + pgvector` `Redis` `Docker` `pytest`

**[tokenfair](https://github.com/EricKart/tokenfair)** · *in progress*\
Most LLM tokenizers were trained mainly on English, so a sentence in Hindi, Tamil or Bengali can take several times as many tokens as the same sentence in English. Users pay for that in cost, latency and context window. tokenfair is a byte-level BPE tokenizer built to measure and reduce this "tokenizer tax" (the benchmark is next). It trains with incremental pair counts and a lazily invalidated max-heap instead of re-scanning the corpus, and its pre-tokenizer understands Indic scripts, so it keeps syllables whole instead of splitting them at vowel signs.\
`Python` `BPE` `pytest`

### Also

- **[Architecture X-Ray](https://github.com/EricKart/Architecture-X-Ray):** describe or upload a system architecture, and six analysis engines show how it fails (reliability, scalability, security, cost, operations, AI). It can also generate a full architecture from a short brief. Deterministic, unit-tested engines, with a CI/CD pipeline to Azure Container Apps.
- **[AI-200 Prep](https://github.com/EricKart/ai-200-prep):** a free course for the Azure AI Cloud Developer exam, with 28 lessons, 730 practice questions, 3 mock exams and hands-on labs.
- **[AI-901](https://github.com/EricKart/AI901-Study-Kit) and [AZ-900](https://github.com/EricKart/AZ-900_RE) study kits:** teaching material and timed quiz portals for faculty and students.

---

### Stack

[![Stack](https://skillicons.dev/icons?i=python,ts,fastapi,nextjs,react,postgres,redis,docker,kubernetes,terraform,azure,aws,githubactions)](https://skillicons.dev)

**AI:** LLM applications, RAG, embeddings and vector search (pgvector), tokenization, evaluation, Microsoft Foundry

**Certifications:** Azure Solutions Architect Expert (AZ-305) · Azure Administrator Associate (AZ-104) · Azure Fundamentals (AZ-900) · Azure AI Fundamentals (AI-900) · Microsoft Certified Trainer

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

**ragtomb** · *in progress, not yet public*\
Measures how long a RAG application keeps serving a document after it has been deleted or a user's access has been revoked, and finds which layer is leaking it: the semantic cache, the vector index, a read replica, the sync worker, or session memory. It works as a black box against any HTTP endpoint. It ships with a deliberately leaky reference stack where each failure mode can be switched on or off.\
`Python` `FastAPI` `Postgres + pgvector` `Redis` `Docker`

**tokenfair** · *in progress, not yet public*\
Most LLM tokenizers were trained mainly on English, so a sentence in Hindi, Tamil or Bengali can take several times as many tokens as the same sentence in English. Users pay for that in cost, latency and context window. tokenfair is a byte-level BPE tokenizer with a benchmark to measure this "tokenizer tax". It trains with incremental pair counts, and its pre-tokenizer understands Indic scripts, so it keeps syllables whole instead of splitting them at vowel signs.\
`Python` `BPE` `tiktoken` `Hugging Face`

**CodersZ LMS** · *private, in production*\
A multi-tenant learning platform for universities covering courses, coding practice, placement workflows and proctored exams. Access is scoped by role, from super admin through university admins, instructors and proctors down to students. The stack is a FastAPI backend and Next.js frontend on PostgreSQL, a separate Judge0 service for running code, and an Electron exam app released as [installers for Windows, macOS and Linux](https://github.com/CodersZ-dev2/lms-exam-releases). I'm the main contributor on a team of about fifteen.\
`FastAPI` `Next.js` `PostgreSQL` `Electron` `Judge0` `AWS`

### Also

- **[Architecture X-Ray](https://github.com/EricKart/Architecture-X-Ray):** describe or upload a system architecture, and six analysis engines show how it fails (reliability, scalability, security, cost, operations, AI). It can also generate a full architecture from a short brief. [Live on Azure Container Apps](https://architecture-x-ray.greendune-d957aeeb.centralindia.azurecontainerapps.io).
- **[AI-200 Prep](https://github.com/EricKart/ai-200-prep):** a free course for the Azure AI Cloud Developer exam, with 28 lessons, 730 practice questions, 3 mock exams and hands-on labs.
- **[AI-901](https://github.com/EricKart/AI901-Study-Kit) and [AZ-900](https://github.com/EricKart/AZ-900_RE) study kits:** teaching material and timed quiz portals for faculty and students.

---

### Stack

[![Stack](https://skillicons.dev/icons?i=python,ts,fastapi,nextjs,react,postgres,redis,docker,kubernetes,terraform,azure,aws,githubactions,pytorch,electron)](https://skillicons.dev)

**AI:** LLM applications, RAG, embeddings and vector search (pgvector), tokenization, evaluation, Microsoft Foundry

**Certifications:** Microsoft Certified Trainer · Azure AI Fundamentals (AI-900) · Azure Data Fundamentals (DP-900)

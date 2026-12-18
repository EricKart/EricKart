# Aryan Tripathi

**AI engineer. I build scalable AI backends and the data, evaluation and infrastructure around them. Then I break them on purpose and write about what I find.**

AI backend · MLOps · Data engineering · SRE · Gurugram, India

[Articles and experiments](https://aryantripathi.dev) · [Work with me](https://www.arytripathi.com) · [LinkedIn](https://www.linkedin.com/in/ary-tripathi/) · [ORCID](https://orcid.org/0009-0007-8157-715X)

<br>

<a href="https://aryantripathi.dev/posts/ai-production-ready-test">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ai-services-dark.svg">
    <img src="assets/ai-services-light.svg" width="880" alt="Chart of 100 services written by AI. 17 passed all 15 checks, 60 worked but failed at least one check, and 23 started and then failed the first real request.">
  </picture>
</a>

I asked five AI models for the same small service, 20 times each. Then I built every answer, ran it, attacked it and scanned it. [Read what failed, and the checks to run on yours →](https://aryantripathi.dev/posts/ai-production-ready-test)

## What I work on

| Area | Something you can check |
|---|---|
| **AI backend** | [multi-tenant-rag](https://github.com/EricKart/multi-tenant-rag): many organisations share one document assistant, and Postgres itself keeps their data apart. No cross-tenant result in 144,730 checked. |
| **MLOps and evaluation** | The same project has [answer-quality and retrieval benchmarks](https://github.com/EricKart/multi-tenant-rag#results), Prometheus alerts and a Grafana dashboard. The weak result is published too: it declines only 60% of trick questions. |
| **Data engineering** | [LinkedIn's live impression counter, rebuilt on Azure](https://aryantripathi.dev/posts/linkedin-impressions-system-design): at 5,000 views a second, each view reached the count in under a second. |
| **SRE and platform** | [campusconnect](https://github.com/EricKart/campusconnect): a bootcamp capstone taken to AKS with Terraform, autoscaling and Argo CD. The pipeline refuses to publish an image with a fixable critical vulnerability. |
| **AI experiments** | [ragtomb](https://github.com/EricKart/ragtomb) and [tokenfair](https://github.com/EricKart/tokenfair), both below. |

## Things people assume, and what I measured

| People assume | What I measured |
|---|---|
| "We deleted it, so it's gone." | My demo RAG app, with caches that are never cleared, was **still quoting a deleted document 60 seconds later**. [ragtomb](https://github.com/EricKart/ragtomb) |
| "AI costs the same in any language." | The same text takes **4.8x as many tokens in Hindi** as in English on GPT-4's tokenizer. [The experiment](https://aryantripathi.dev/posts/hindi-pays-a-tax-on-ai) |
| "Set the language to Hindi and you get Hindi." | One speech-to-text service returned **50 of 390 Hindi clips in another script**, mostly Urdu's. [The experiment](https://aryantripathi.dev/posts/hindi-in-urdu-out-voice-ai) |
| "Just add 1 to a counter in the database." | On popular posts, that stalled at about **1,100 updates a second**. Adding one row per view did 14,677. [The experiment](https://aryantripathi.dev/posts/linkedin-impressions-system-design) |
| "If a worker crashes, the queue still has the job." | It depends on one setting. I crashed a worker in both modes: one request **came back after 60.7 seconds, the other was gone**. [The experiment](https://aryantripathi.dev/posts/azure-service-bus-for-ai) |

## Building now

**[ragtomb](https://github.com/EricKart/ragtomb)** · Measures how long a RAG app keeps leaking a document after it is deleted, and names the layer to blame, without seeing inside the app.<br>
`Python` `Postgres replication` `pgvector` `Redis` `Docker`

**[tokenfair](https://github.com/EricKart/tokenfair)** · A tokenizer written from scratch that stops cutting Indian words in half. It used 38-47% fewer tokens on six Indian languages in a controlled test.<br>
`Python` `BPE` `Unicode`

Earlier: **[Architecture X-Ray](https://github.com/EricKart/Architecture-X-Ray)**, which takes a system design and shows how it would fail, from reliability and scale to security and cost.

## Writing

More than 20 long articles in plain English, many with interactive diagrams. Good places to start:

- **AI backends:** [Check retrieval before you touch the model](https://aryantripathi.dev/posts/debugging-rag-check-retrieval-first) · [5 fixes for slow vector search, measured](https://aryantripathi.dev/posts/why-is-my-vector-search-slow) · [What breaks when you cache](https://aryantripathi.dev/posts/caching-rag-with-redis)
- **Data and messaging:** [Redis Pub/Sub or Streams for AI pipelines](https://aryantripathi.dev/posts/redis-pubsub-vs-streams) · [I crashed my AI worker twice](https://aryantripathi.dev/posts/azure-service-bus-for-ai)
- **Infrastructure:** [Kubernetes, from apply to packets](https://aryantripathi.dev/posts/kubernetes-from-apply-to-packets) · [Containers, from source to syscalls](https://aryantripathi.dev/posts/containers-from-source-to-syscalls)
- **When it goes wrong:** [Why an AI sent 155 people someone else's data](https://aryantripathi.dev/posts/ai-shared-memory-leak)

## Teaching

I'm a Microsoft Certified Trainer and have delivered more than 250 sessions for companies, universities and professional programs. See [training](https://www.arytripathi.com/training), [consulting](https://www.arytripathi.com/consulting) and [talks](https://www.arytripathi.com/speaking).

Free Microsoft exam prep, no sign-up: [AI-200](https://aryantripathi.dev/ai-200) (28 lessons, 730 practice questions, 3 mock exams) · [AZ-900](https://aryantripathi.dev/az-900) · [DP-900](https://aryantripathi.dev/dp-900)

## Stack and certifications

[![Python, TypeScript, FastAPI, Next.js, React, Postgres, Redis, Docker, Kubernetes, Terraform, Azure, AWS, GitHub Actions, Prometheus and Grafana](https://skillicons.dev/icons?i=python,ts,fastapi,nextjs,react,postgres,redis,docker,kubernetes,terraform,azure,aws,githubactions,prometheus,grafana)](https://skillicons.dev)

Azure Solutions Architect Expert (AZ-305) · Azure Administrator Associate (AZ-104) · Azure Fundamentals (AZ-900) · Azure AI Fundamentals (AI-900)

---

Hiring, or stuck on an AI system that won't behave? **[Get in touch](https://www.arytripathi.com/contact)**.

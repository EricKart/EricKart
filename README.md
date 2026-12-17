# Aryan Tripathi

**I test what people assume about AI systems, build ones that hold up, and teach teams to run them.**

AI engineer · Cloud architect · Corporate trainer (Microsoft Certified Trainer) · Gurugram, India

**[arytripathi.com](https://www.arytripathi.com)** for training and consulting · **[aryantripathi.dev](https://aryantripathi.dev)** for experiments and free courses · [LinkedIn](https://www.linkedin.com/in/ary-tripathi/) · [ORCID](https://orcid.org/0009-0007-8157-715X)

<br>

<a href="https://aryantripathi.dev/posts/ai-production-ready-test">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ai-services-dark.svg">
    <img src="assets/ai-services-light.svg" width="880" alt="Chart of 100 services written by AI. 17 passed all 15 checks, 60 worked but failed at least one check, and 23 started and then failed the first real request.">
  </picture>
</a>

I asked five AI models for the same small service, 20 times each. Then I built every answer, ran it, attacked it and scanned it. [Read what failed, and the checks to run on yours →](https://aryantripathi.dev/posts/ai-production-ready-test)

## Things people assume, and what I measured

| People assume | What I measured |
|---|---|
| "We deleted it, so it's gone." | My demo RAG app, with caches that are never cleared, was **still quoting a deleted document 60 seconds later**. [ragtomb](https://github.com/EricKart/ragtomb) |
| "AI costs the same in any language." | The same text takes **4.8x as many tokens in Hindi** as in English on GPT-4's tokenizer. [The experiment](https://aryantripathi.dev/posts/hindi-pays-a-tax-on-ai) |
| "Set the language to Hindi and you get Hindi." | One speech-to-text service returned **50 of 390 Hindi clips in another script**, mostly Urdu's. [The experiment](https://aryantripathi.dev/posts/hindi-in-urdu-out-voice-ai) |
| "Just add 1 to a counter in the database." | On popular posts, that stalled at about **1,100 updates a second**. Adding one row per view did 14,677. [The experiment](https://aryantripathi.dev/posts/linkedin-impressions-system-design) |

## What I build

**[multi-tenant-rag](https://github.com/EricKart/multi-tenant-rag)** · Many companies share one AI document assistant, and none can see another's data. The database itself enforces the separation, and a script breaks the security controls on purpose to prove the tests notice.<br>
`FastAPI` `Postgres + pgvector` `LangGraph` `Ollama` `React` `Docker`

**[ragtomb](https://github.com/EricKart/ragtomb)** · Finds how long a RAG app keeps leaking a document after it is deleted, and which layer is to blame, without seeing inside the app. *In progress.*<br>
`Python` `Postgres replication` `Redis` `Docker`

**[tokenfair](https://github.com/EricKart/tokenfair)** · A tokenizer written from scratch that stops cutting Indian words in half. It used 38-47% fewer tokens on six Indian languages in a controlled test. *In progress.*<br>
`Python` `BPE` `Unicode`

**[Architecture X-Ray](https://github.com/EricKart/Architecture-X-Ray)** · Describe a system design, and six analysis engines show how it would fail: reliability, scale, security, cost, operations and AI.<br>
`Azure Container Apps` `CI/CD`

## Where to find me

### [arytripathi.com](https://www.arytripathi.com): work with me

I teach people to understand systems, not to memorise steps. I have delivered more than 250 sessions for companies, universities and professional programs.

| For | What I do |
|---|---|
| **Engineering teams** | [Hands-on training](https://www.arytripathi.com/training) in cloud architecture, generative AI and RAG, DevOps and Kubernetes |
| **Universities** | Faculty development programs, student workshops and curriculum design |
| **CTOs and engineering managers** | [Architecture reviews and AI consulting](https://www.arytripathi.com/consulting) on Azure and AWS |
| **Events** | [Talks and workshops](https://www.arytripathi.com/speaking) |

### [aryantripathi.dev](https://aryantripathi.dev): learn with me

More than 20 long articles in plain English, many with interactive diagrams and experiments I ran myself. Good places to start:

- **Building with RAG:** [Check retrieval before you touch the model](https://aryantripathi.dev/posts/debugging-rag-check-retrieval-first) · [5 fixes for slow vector search, measured](https://aryantripathi.dev/posts/why-is-my-vector-search-slow) · [What breaks when you cache](https://aryantripathi.dev/posts/caching-rag-with-redis)
- **How things really work:** [Git is a database of hashes](https://aryantripathi.dev/posts/git-is-a-database-of-hashes) · [Kubernetes, from apply to packets](https://aryantripathi.dev/posts/kubernetes-from-apply-to-packets) · [Containers, from source to syscalls](https://aryantripathi.dev/posts/containers-from-source-to-syscalls)
- **When it goes wrong:** [Why an AI sent 155 people someone else's data](https://aryantripathi.dev/posts/ai-shared-memory-leak) · [I crashed my AI worker twice](https://aryantripathi.dev/posts/azure-service-bus-for-ai)

**Free Microsoft exam prep, no sign-up:** [AI-200](https://aryantripathi.dev/ai-200) (28 lessons, 730 practice questions, 3 mock exams) · [AZ-900](https://aryantripathi.dev/az-900) · [DP-900](https://aryantripathi.dev/dp-900)

## Stack and certifications

[![Python, TypeScript, FastAPI, Next.js, React, Postgres, Redis, Docker, Kubernetes, Terraform, Azure, AWS and GitHub Actions](https://skillicons.dev/icons?i=python,ts,fastapi,nextjs,react,postgres,redis,docker,kubernetes,terraform,azure,aws,githubactions)](https://skillicons.dev)

Microsoft Certified Trainer · Azure Solutions Architect Expert (AZ-305) · Azure Administrator Associate (AZ-104) · Azure Fundamentals (AZ-900) · Azure AI Fundamentals (AI-900)

---

Hiring, planning a training, or stuck on an AI system that won't behave? **[Get in touch](https://www.arytripathi.com/contact)**.

# Hi, I'm Mohd Rizwan
 
### Full Stack + AI Engineer | Java • Spring Boot • Angular • Python • FastAPI • PostgreSQL • RAG • AI Agents (LangGraph) • Docker • AWS
 
Full Stack Engineer (Java, Spring Boot, Angular, Python) who adds RAG, LLM chatbots and AI agents to real products. 3 years of experience, 1.5 in development.
 
[![Profile Views](https://komarev.com/ghpvc/?username=RIZWAN1428&label=Profile%20Views&color=0e75b6&style=flat)](https://github.com/RIZWAN1428)
 
---
 
## 🚀 About Me
 
- 💼 Software Engineer at **MatheSis Labs**, with 3 years of experience across software engineering and enterprise application support (HCLTech)
- 🖥️ Build and maintain healthcare web applications and dashboards with **Angular, TypeScript and Python**, used by **500+ daily active users**
- 🔄 Co-developed a **Django, PostgreSQL and Redis** data platform with ETL pipelines and Celery async tasks
- 🤖 Deployed a **YOLO** model, fine-tuned on 25,000+ images, to production with Docker and connected it to the UI
- 🎙️ Built a real-time **voice diagnostic assistant** and its Python REST API (speech-to-text, Neo4j rules engine, text-to-speech) that starts replying in about 0.85 s on CPU only
- 🪪 Upgraded an open-source **ID-scanning project** into an internal REST service with a fine-tuned model and regex validation
- 🗄️ Working with Java, Spring Boot, FastAPI, PostgreSQL, MySQL, Redis, Kafka, Neo4j, Docker and AWS
- 📍 Based in Delhi NCR, India
---
 
## 🏥 Featured Project: SwasthyaQueue

> **Live Demo:** [http://65.0.99.240](http://65.0.99.240) (HTTP) | HTTPS available via Cloudflare Tunnel (login: `admin` / `admin123`)

A multi-tenant hospital queue and triage system with 18 REST endpoints and an AI layer, deployed on AWS.
[View the repo →](https://github.com/RIZWAN1428/SwasthyaQueue)
 
- **Priority queue** that mixes severity with waiting time ("aging"), so critical patients go first and nobody waits forever
- **AI triage assistant**: staff type symptoms, an LLM (Groq/Qwen) suggests department + severity (1–5). The suggestion auto-fills the form but staff can override
- **Patient chatbot (LangGraph)**: a conversational assistant on the public landing page — patients ask about wait times or departments, and the LLM calls tools (`check_queue`, `list_departments`) that hit the Spring Boot API for real-time data. Built as a LangGraph state machine with tool calling
- **Public landing page & live queue board**: patients see a chatbot and a TV-screen-style board showing all departments with waiting patients, token numbers, and severity labels — auto-refreshes every 15 seconds, no login needed
- **Document OCR & RAG**: upload a prescription photo, OCR extracts text, staff ask questions about it — grounded in the extracted content
- **Kafka alerts**: wait-time alerts moved from `@Async` threads to a Kafka topic — messages survive restarts, backpressure is handled, and consumers scale independently
- **Observability**: Spring Actuator → Prometheus → Grafana dashboards (JVM heap, HTTP rate, response time, Kafka alerts counter)
- **Dashboard**: metric cards + charts (tokens per department bar chart, severity distribution color-coded green-to-red)
- **Pre-checkup router**: prerequisite departments must be completed before a patient can join the next one
- **Multi-tenancy**: hospital ID in the JWT, never from the request body — each hospital sees only its own data
- **Concurrency**: optimistic locking, database unique constraints, Postgres sequences. Each race condition was reproduced on purpose before fixing
- **Redis** caches live priority scores, with a scheduled sync back to PostgreSQL
- **AWS deployment**: EC2 (t3.micro, Mumbai) running Spring Boot + nginx reverse proxy for Angular
- **CI/CD**: GitHub Actions on every push, Jenkins pipeline (Jenkinsfile) with 5 stages
- **Kubernetes**: manifests run on Minikube (Deployment with 2 replicas, Service, ConfigMap, Secret, health probes)

Built with Java 17, Spring Boot 4, PostgreSQL, Redis, Kafka, Angular, FastAPI, LangGraph, LangChain, Docker Compose, AWS EC2, Prometheus and Grafana.
 
---
## 🔬 Featured Project: ResearchBot

An AI research agent built on LangGraph: give it a topic, it plans search queries, searches the web, decides whether it has enough, and writes back a cited summary — then answers follow-up questions from the same sources.
[View the repo →](https://github.com/RIZWAN1428/researchbot)

- **LangGraph state machine**: the agent is a graph of nodes (plan → search → summarize) with a **conditional edge** that loops back to search when sources are thin — a real state machine, not a fixed chain
- **Tool-using pipeline**: Groq generates the search queries, Tavily runs them and returns page text, then Groq writes a structured summary with the source URL cited after each claim
- **Persistence**: every run — session, summary and all its sources — saved to PostgreSQL via SQLAlchemy
- **Follow-up Q&A**: ask deeper questions about a past run, answered from the stored sources with no new search
- **FastAPI backend**: clean endpoints with auto Swagger docs at `/docs`
- **In progress**: RAGAS evaluation, and an LLM-judged "is this enough?" decision in place of a fixed source count

Built with Python, FastAPI, LangGraph, LangChain, Groq, Tavily, PostgreSQL and SQLAlchemy.

---
## 🤖 Featured Project: Code Explainer (LoRA Fine-Tuning)

My end-to-end LLM fine-tune: teaching a small model to explain code in one plain sentence, trained on a free Colab T4 with LoRA/PEFT.
[View the repo →](https://github.com/RIZWAN1428/model-finetune-lora) · [Model on Hugging Face →](https://huggingface.co/Rizz342/code-explainer-lora)

- **LoRA/PEFT**: froze the 494M-param base (Qwen 2.5 0.5B) and trained a ~540K-param adapter (~0.1%), so the whole run fits on a free T4; final adapter is only ~2 MB
- **Why fine-tune**: the base model rambled and invented details not in the code — I wanted short, accurate, consistent explanations
- **Data pipeline**: 50 hand-written code→explanation pairs, then scaled to 85 with Groq-generated examples, spot-checked for quality
- **Evaluation**: held-out test set scored by semantic similarity (sentence-transformers cosine), averaged across 10 snippets
- **Result**: expanding the dataset lifted average similarity from **0.724 → 0.840**, with weak cases improving sharply (one jumped 0.57 → 0.94)

![Code Explainer evaluation](./eval_before_after.png)

Built with Hugging Face transformers, PEFT, datasets, sentence-transformers and the Groq API.

---
## 🔎 Featured Project: RAG Evaluation with RAGAS

A retrieval-augmented generation pipeline over a Wikipedia article, built with two vector stores and evaluated properly with RAGAS — not just eyeballed.
[View the repo →](https://github.com/RIZWAN1428/rag-ragas-eval)

- **Two vector stores**: FAISS (fast, in-memory) and ChromaDB (persistent to disk) — same ranked results, different speed/persistence trade-off
- **Pipeline**: Wikipedia → chunk → embed (MiniLM) → retrieve → augment the prompt → generate with Groq
- **RAGAS evaluation**: scored faithfulness, answer relevancy, context precision and context recall using an LLM-as-judge
- **Debugging the scores**: context_recall first came out at 0.67 — per-sample scores traced it to a wrong date in my reference answer, not the pipeline; fixing the ground truth took it to 1.00
- **Final scores**: faithfulness 1.00 · answer_relevancy 0.97 · context_precision 0.94 · context_recall 1.00

Built with sentence-transformers, FAISS, ChromaDB, RAGAS and the Groq API.

---
## 🎯 Current Focus
 
- Building **ResearchBot** — a tool-using AI agent on LangChain/LangGraph (web search, multi-source summarization, follow-up Q&A)
- **Agentic RAG** and LLM tool-calling patterns
- Optimizing **SwasthyaQueue**: role-based views (admin vs staff vs public), chatbot improvements, UI polish
- Learning **Rust** from scratch — building a port-scanner CLI (`portwatch`)
- Sharpening **DSA** fundamentals (NeetCode 150 in Java)
---
 
## 🛠️ Tech Stack
 
### Languages
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
 
### Frontend
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
 
### Backend
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
 
### Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
 
### AI / ML
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![YOLO / CV](https://img.shields.io/badge/YOLO%20%2F%20CV-000000?style=for-the-badge&logo=opencv&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-412991?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-5A3E8C?style=for-the-badge)
![OCR](https://img.shields.io/badge/OCR-2E7D32?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
 
### Cloud, DevOps & Testing
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
 
---
 
## 📊 GitHub Statistics
 
![](https://github-readme-stats.vercel.app/api?username=RIZWAN1428&show_icons=true&theme=tokyonight&hide_border=true)
 
![](./profile/streak.svg)
 
![](https://github-readme-stats.vercel.app/api/top-langs/?username=RIZWAN1428&layout=compact&theme=tokyonight&hide_border=true)
 
---
 
## 🤝 Connect With Me
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohd-rizwan-a71981194/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mr659612@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-555555?style=for-the-badge&logo=readthedocs&logoColor=white)](./Resume_Rizwan.pdf)
 
---
 
⭐️ Open to **Full Stack + AI Engineer** and **Full Stack Engineer** roles · Hybrid or remote · Can join immediately

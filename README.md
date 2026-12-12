# Hi, I'm Mohd Rizwan
 
### Software Engineer | Full Stack & Applied AI | Angular • TypeScript • Python • Java/Spring Boot • FastAPI • RAG • Computer Vision • AWS
 
I build full-stack healthcare applications and ship the AI inside them: computer vision, speech and NLP pipelines, OCR, and now RAG/LLM features.
 
[![Profile Views](https://komarev.com/ghpvc/?username=RIZWAN1428&label=Profile%20Views&color=0e75b6&style=flat)](https://github.com/RIZWAN1428)
 
---
 
## 🚀 About Me
 
- 💼 Software Engineer at **MatheSis Labs**, with 2.5+ years of experience across software engineering and enterprise application support (HCLTech)
- 🖥️ Full-stack development with **Angular/TypeScript**, **Python (FastAPI, Django)** and **Java/Spring Boot**
- 🤖 Applied AI in production healthcare products: **YOLO** fine-tuned on 25,000+ images (36 disease classes), **R-CNN**, medical imaging (DICOM/CBCT)
- 🎙️ Built a real-time **voice diagnostic assistant**: faster-whisper (STT), a DeBERTa-v3 NLI cross-encoder, a Neo4j Bayesian engine and Edge TTS, running fully offline
- 🪪 Built an **Indian ID validation pipeline**: a PAN vs Aadhaar classifier followed by PaddleOCR field extraction
- 🗄️ Working with PostgreSQL, MySQL, Neo4j, Redis/Celery, Docker and AWS
- 📍 Based in Delhi NCR, India
---
 
## 🏥 Featured Project: SwasthyaQueue
 
A multi-tenant hospital queue and triage system, built to learn backend engineering properly, now growing an AI layer.
[View the repo →](https://github.com/RIZWAN1428/SwasthyaQueue)
 
- **Priority queue** that mixes severity with waiting time ("aging"), so critical patients go first and nobody waits forever
- **Pre-checkup router**: a patient can't join a department until the prerequisite tests (a blood test, for example) are completed
- **Many hospitals, one app**: the hospital ID travels inside the signed JWT, so each hospital only ever sees its own data
- **Concurrency**: optimistic locking, database unique constraints and `@Async` alerts. Each race condition was reproduced on purpose before fixing it. Also removed an N+1 query
- **Redis** caches live priority scores, with a scheduled sync back to PostgreSQL
- **JUnit 5 + Mockito** tests run on every push with GitHub Actions
- **OCR service**: patients' prescriptions and lab reports are uploaded and read by a Python FastAPI service called from Spring Boot
- **In progress, RAG over patient documents**: extracted text is chunked, embedded and searched semantically (done); LLM answer generation is next
Built with Java 17, Spring Boot, PostgreSQL, Redis, Angular and FastAPI.
 
---
## 🤖 Featured Project: Code Explainer (LoRA Fine-Tuning)

My end-to-end LLM fine-tune: teaching a small model to explain code in one plain sentence, trained on a free Colab T4 with LoRA/PEFT.
[View the repo →](https://github.com/RIZWAN1428/model-finetune-lora) · [Model on Hugging Face →](https://huggingface.co/Rizz342/code-explainer-lora)

- **LoRA/PEFT**: froze the 494M-param base (Qwen 2.5 0.5B) and trained a ~540K-param adapter (~0.1%), so the whole run fits on a free T4; final adapter is only ~2 MB
- **Why fine-tune**: the base model rambled and invented details not in the code — I wanted short, accurate, consistent explanations
- **Data pipeline**: 50 hand-written code→explanation pairs, then scaled to 85 with Groq-generated examples, spot-checked for quality
- **Evaluation**: held-out test set scored by semantic similarity (sentence-transformers cosine), averaged across 10 snippets
- **Result**: expanding the dataset lifted average similarity from **0.724 → 0.840**, with weak cases improving sharply (one jumped 0.57 → 0.94)

![Code Explainer evaluation](./code-explainer-eval.png)

Built with Hugging Face transformers, PEFT, datasets, sentence-transformers and the Groq API.

---
## 🎯 Current Focus
 
- Finishing **RAG** in SwasthyaQueue: LLM answers grounded in the retrieved documents, with tenant-safe search per hospital
- **Vector databases** (pgvector, FAISS) for retrieval systems
- **Cloud**: deploying SwasthyaQueue on **AWS** with Docker and a GitHub Actions pipeline
- **Agent frameworks** (LangChain, LangGraph) for building tool-using AI agents
- **Fine-tuning** (LoRA/PEFT) — shipped a code-explainer; next: RAGAS-style LLM eval
- Sharpening **DSA** fundamentals (NeetCode 150)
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
 
### Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
 
### AI / ML
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![YOLO / CV](https://img.shields.io/badge/YOLO%20%2F%20CV-000000?style=for-the-badge&logo=opencv&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-412991?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-5A3E8C?style=for-the-badge)
![OCR](https://img.shields.io/badge/OCR-2E7D32?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
 
### Cloud, DevOps & Testing
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
 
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
 
⭐️ Open to **Full-Stack Engineer**, **AI/ML Full-Stack Engineer** and **Applied AI Engineer** roles · Hybrid or remote · Can join immediately
 

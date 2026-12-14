<h1 align="center">Hi, I'm Shruti Gupta 👋</h1>
<h3 align="center">Backend Engineer @ Spinny · Python · Django · DRF · Celery · MongoDB · Applied LLM/RAG</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shruutiguptaa/"><img src="https://img.shields.io/badge/LinkedIn-shruutiguptaa-0A66C2?style=flat&logo=linkedin" alt="LinkedIn"></a>
  <a href="https://www.spinny.com" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/SDE-Spinny-2ea44f?style=flat" alt="SDE at Spinny"></a>
  <a href="https://www.linkedin.com/in/shruutiguptaa/" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/Based%20in-Gurugram%2C%20India-555?style=flat" alt="Gurugram, India"></a>
  <a href="https://www.lpu.in" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/MCA-LPU%20·%20CGPA%209.0-8A2BE2?style=flat" alt="MCA, LPU"></a>
  <a href="https://github.com/Shruutigupta" target="_blank" rel="noreferrer"><img src="https://komarev.com/ghpvc/?username=Shruutigupta&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views"></a>
</p>

I'm a backend engineer with **~2 years** of experience designing, owning and running **production systems** in Python, Django, DRF, Celery and MongoDB at **consumer scale** (millions of orders and leads), plus hands-on **LLM / RAG** work.

I care about the things that keep production calm: **idempotency and concurrency control**, **backward-compatible APIs**, **safe data migrations**, and **data-driven root-cause debugging**.

---

## 💼 Experience

**Software Development Engineer, Spinny** · *Jan 2026 – Present · Gurugram*
- Sole full-time backend owner of **five Django/MongoDB services** for two months with no handover; closed **104 of 105 tickets** at a ~1.7-day median turnaround
- Shipped a **backward-compatible cancellation-retention flow** (no app release needed) that retained hundreds of orders
- Built an **idempotent cross-service callback queue** (Node.js → Django) for missed escalation calls, with every query plan index-backed
- Fixed a **Razorpay settlement race** with an atomic unique-index claim (25 concurrent webhooks → 1 ledger entry) and added a **wallet guard across 51 write paths**
- Found silent production failures from live data and cut **duplicate escalation tickets from 214 to 0**
- Hardened **WhatsApp NPS/feedback** with idempotency guards and a staged 50% → 100% rollout; prototyping an **LLM + RAG template assistant**

**AI/ML Engineer, Realcoderz** · *Sep 2025 – Dec 2025 · Noida*
- Automated **5+ internal workflows** by integrating LLM APIs into DRF backend modules
- Built a real-time **face-recognition verification** system with InsightFace embeddings and cosine similarity

**Software Developer, Weboapp Discovery** · *Feb 2025 – Jul 2025 · Punjab*
- Built an **HRMS platform with 20+ REST APIs** (Django, DRF, PostgreSQL) with JWT, token and session authentication

---

## 🚀 Featured Projects

### 📄 [AI Resume Parser & ATS Checker](https://github.com/Shruutigupta/resume_parser)
A resume-parsing API that turns PDF/DOCX resumes into structured candidate data with an **LLM (Groq · Llama 3.3 70B)** and ranks candidates through **fuzzy skill matching**, with **90% agreement with manual shortlisting**. Uploads are **AES-encrypted**, files go to **Google Cloud Storage**, and the service ships with **Docker** and Cloud Build.

`Django` `DRF` `LLM` `Groq` `GCS` `MySQL` `Docker`

### 🧑‍💼 [HR Management System](https://github.com/Shruutigupta/HR-management-system)
A hiring backend that covers candidates, interviews, internships, and selection & joining. It has **JWT auth with HR and Interviewer roles**, automatic status updates through signals, email notifications, CSV export, and **OCR-based resume screening** (Tesseract + OpenCV).

`Django` `DRF` `SimpleJWT` `PostgreSQL` `OCR`

### 🤖 [RAG Chatbot](https://github.com/Shruutigupta/RAG_Chatbot)
Ask plain-English questions about large CSV logs. It is a from-scratch **RAG pipeline** using **Sentence-Transformers**, **FAISS** and a **local Llama 3.2** model, with hybrid (vector + keyword + numeric) retrieval served through Django.

`Python` `RAG` `FAISS` `Sentence-Transformers` `Llama 3.2` `Django`

### 🔎 AI Job Discovery & Outreach Agent *(in progress)*
A fully **local** job-search agent that discovers, deduplicates and ranks openings with an embedding prefilter and a **local LLM classifier**, at zero running cost. Outreach is **human-in-the-loop**: every email needs explicit approval bound to a content hash, and outcomes are tracked.

`Python` `Ollama` `Playwright` `SQLite` `Gmail API`

---

## 🛠 Tech Stack

<p align="center">
  <a href="https://www.python.org" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=py" alt="Python" title="Python" width="48" height="48" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=js" alt="JavaScript" title="JavaScript" width="48" height="48" /></a>
  <a href="https://isocpp.org" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=cpp" alt="C++" title="C++" width="48" height="48" /></a>
  <a href="https://www.djangoproject.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=django" alt="Django" title="Django" width="48" height="48" /></a>
  <a href="https://nodejs.org" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=nodejs" alt="Node.js" title="Node.js" width="48" height="48" /></a>
  <a href="https://www.mongodb.com/docs/" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=mongodb" alt="MongoDB" title="MongoDB" width="48" height="48" /></a>
  <a href="https://www.postgresql.org" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=postgres" alt="PostgreSQL" title="PostgreSQL" width="48" height="48" /></a>
  <a href="https://www.mysql.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=mysql" alt="MySQL" title="MySQL" width="48" height="48" /></a>
  <a href="https://redis.io" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=redis" alt="Redis" title="Redis" width="48" height="48" /></a>
  <br/>
  <a href="https://www.docker.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=docker" alt="Docker" title="Docker" width="48" height="48" /></a>
  <a href="https://cloud.google.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=gcp" alt="Google Cloud" title="Google Cloud" width="48" height="48" /></a>
  <a href="https://git-scm.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=git" alt="Git" title="Git" width="48" height="48" /></a>
  <a href="https://github.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=github" alt="GitHub" title="GitHub" width="48" height="48" /></a>
  <a href="https://gitlab.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=gitlab" alt="GitLab" title="GitLab" width="48" height="48" /></a>
  <a href="https://www.postman.com" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=postman" alt="Postman" title="Postman" width="48" height="48" /></a>
  <br/>
  <a href="https://en.cppreference.com/w/c" target="_blank" rel="noreferrer"><img src="https://skillicons.dev/icons?i=c" alt="C" title="C" width="48" height="48" /></a>
  <a href="https://www.django-rest-framework.org" target="_blank" rel="noreferrer"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/djangorest/djangorest-original.svg" alt="Django REST Framework" title="Django REST Framework" width="48" height="48" /></a>
  <a href="https://docs.celeryq.dev" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/celery" alt="Celery" title="Celery" width="48" height="48" /></a>
  <a href="https://ollama.com" target="_blank" rel="noreferrer"><img src="https://cdn.simpleicons.org/ollama/808080" alt="Ollama" title="Ollama" width="48" height="48" /></a>
  <a href="https://playwright.dev" target="_blank" rel="noreferrer"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/playwright/playwright-original.svg" alt="Playwright" title="Playwright" width="48" height="48" /></a>
  <a href="https://www.atlassian.com/software/jira" target="_blank" rel="noreferrer"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jira/jira-original.svg" alt="Jira" title="Jira" width="48" height="48" /></a>
</p>

| Area | Tools |
|---|---|
| **Languages** | Python, JavaScript, SQL, C++, C |
| **Backend** | Django, Django REST Framework, Celery, Node.js |
| **Databases** | MongoDB (aggregation pipelines, index design, query plans), PostgreSQL, MySQL, Redis |
| **AI / ML** | LLM APIs, RAG, embeddings, semantic search, structured outputs, prompt design, Ollama, InsightFace, FAISS |
| **Integrations** | Razorpay & WhatsApp webhooks, Gmail API, Google Cloud Storage |
| **Engineering** | Idempotency & concurrency control, async task processing, backward-compatible API design, data migrations, RBAC, JWT/OAuth2, query optimization, production RCA, automated testing |
| **Tools** | Git, GitHub, GitLab, Jira, Postman, pgAdmin, Docker, Playwright |

---

## 📊 GitHub Stats

<p align="center">
  <a href="https://github.com/Shruutigupta?tab=repositories" target="_blank" rel="noreferrer"><img src="https://github-readme-stats.vercel.app/api?username=Shruutigupta&show_icons=true&hide_border=true" alt="GitHub stats" height="165" /></a>
  <a href="https://github.com/Shruutigupta?tab=repositories" target="_blank" rel="noreferrer"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shruutigupta&layout=compact&hide_border=true" alt="Top languages" height="165" /></a>
</p>
<p align="center">
  <a href="https://github.com/Shruutigupta" target="_blank" rel="noreferrer"><img src="https://streak-stats.demolab.com?user=Shruutigupta&hide_border=true" alt="GitHub streak" /></a>
</p>

---

## 🎓 Education

**Master of Computer Applications (MCA)**, Lovely Professional University · *2023 – 2025* · CGPA **9.0 / 10**

---

<h3 align="center">Connect with me</h3>
<p align="center">
  <a href="https://www.linkedin.com/in/shruutiguptaa/" target="_blank"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" height="40" /></a>
  &nbsp;
  <a href="mailto:shrutidollygupta@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Email" height="40" /></a>
</p>

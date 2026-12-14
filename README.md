<h1 align="center">Hi, I'm Shruti Gupta 👋</h1>
<h3 align="center">Backend Engineer @ Spinny · Python · Django · DRF · Celery · MongoDB · Applied LLM/RAG</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shruutiguptaa/"><img src="https://img.shields.io/badge/LinkedIn-shruutiguptaa-0A66C2?style=flat&logo=linkedin" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/SDE-Spinny-2ea44f?style=flat" alt="SDE at Spinny">
  <img src="https://img.shields.io/badge/Based%20in-Gurugram%2C%20India-555?style=flat" alt="Gurugram, India">
  <img src="https://img.shields.io/badge/MCA-LPU%20·%20CGPA%209.0-8A2BE2?style=flat" alt="MCA, LPU">
  <img src="https://komarev.com/ghpvc/?username=Shruutigupta&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views">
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
  <img src="https://skillicons.dev/icons?i=py,js,cpp,django,nodejs,mongodb,postgres,mysql,redis&perline=9" alt="Python, JavaScript, C++, Django, Node.js, MongoDB, PostgreSQL, MySQL, Redis" />
  <br/>
  <img src="https://skillicons.dev/icons?i=docker,gcp,git,github,gitlab,postman&perline=6" alt="Docker, Google Cloud, Git, GitHub, GitLab, Postman" />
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
  <img src="https://github-readme-stats.vercel.app/api?username=Shruutigupta&show_icons=true&hide_border=true" alt="GitHub stats" height="165" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shruutigupta&layout=compact&hide_border=true" alt="Top languages" height="165" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=Shruutigupta&hide_border=true" alt="GitHub streak" />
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

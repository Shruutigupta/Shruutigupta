<h1 align="center">Hi, I'm Shruti Gupta 👋</h1>
<h3 align="center">Backend Developer · Python · Django REST Framework · Applied AI</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/shruutiguptaa/"><img src="https://img.shields.io/badge/LinkedIn-shruutiguptaa-0A66C2?style=flat&logo=linkedin" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Based%20in-Noida%2C%20India-555?style=flat" alt="Noida, India">
  <img src="https://img.shields.io/badge/Backend%20Developer-Realcoderz-2ea44f?style=flat" alt="Realcoderz">
</p>

I build **production-grade backends** with Python and Django: secure REST APIs, clean data models and automation that removes manual work.
Lately I've been adding **LLMs and retrieval (RAG)** to those backends, so HR teams can parse resumes and query their own data in plain English.

---

## 🚀 Featured Projects

### 📄 [AI Resume Parser](https://github.com/Shruutigupta/resume_parser)
An API that turns raw resumes into structured candidate data.
- Accepts **AES-encrypted** PDF/DOCX uploads, decrypts them and extracts the text (PyMuPDF, pdfminer, docx2txt)
- Uses an **LLM (Groq)** to pull out name, contact details, skills, experience and education as clean JSON
- Stores the original files on **Google Cloud Storage** and the results in **MySQL**; containerised with **Docker** and set up for **Cloud Build**

`Django` `DRF` `Groq LLM` `GCS` `MySQL` `Docker`

### 🧑‍💼 [HR Management System](https://github.com/Shruutigupta/HR-management-system)
A complete hiring backend, from a candidate's application to their joining day.
- **25+ REST APIs**: candidates, qualifications, tech areas, interviews, internships, selection and joining
- **JWT authentication** with separate HR and interviewer roles and custom permissions
- Search, filters, bulk delete, data export, and a **resume-match API** that scores candidates against a job. It cut manual shortlisting time by **~85%**

`Django` `DRF` `SimpleJWT` `PostgreSQL`

### 🤖 [RAG Chatbot](https://github.com/Shruutigupta/RAG_Chatbot)
A chatbot that answers questions about your own CSV data, such as attendance and data-logger records.
- Embeds the records with **Sentence-Transformers (all-MiniLM-L6-v2)** and indexes them in **FAISS**
- Retrieves the most relevant rows and answers with **Llama 3.2 1B Instruct** running locally
- Served through a **Django** chat endpoint, with logging across the pipeline

`Python` `Django` `FAISS` `Sentence-Transformers` `Llama 3.2` `RAG`

---

## 🛠 Tech Stack

| Area | Tools |
|---|---|
| **Backend** | Python, Django, Django REST Framework, Node.js |
| **AI / ML** | RAG, FAISS, Sentence-Transformers, Hugging Face Transformers, Groq API, OCR (Tesseract) |
| **Databases** | PostgreSQL, MySQL, SQLite |
| **Auth & Security** | JWT, Token, Session & Basic auth, AES encryption |
| **Cloud & DevOps** | AWS, Google Cloud Storage, Docker, Cloud Build, Linux (Ubuntu), Git |
| **Frontend** | React.js, JavaScript, HTML, CSS, Bootstrap |
| **Tools** | Postman, Figma |

---

## 🌱 Currently

- 🔭 Building smarter resume screening with **NLP and LLMs**
- 📈 Learning **scalable API deployment, monitoring and observability**
- 🤝 Open to **backend and AI-backend roles**, and to collaborating on Django or RAG projects

<p align="center"><i>Let's connect on <a href="https://www.linkedin.com/in/shruutiguptaa/">LinkedIn</a></i></p>

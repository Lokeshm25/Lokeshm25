<!-- HEADER -->
<h1 align="center">👋 Hi, I'm Lokesh Maheshwari</h1>
<h3 align="center">AI/ML Developer | Computer Vision • Generative AI • LLM Agents | 2027 Batch @ MAIT</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/lokesh-maheshwari25/"><img src="https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin"></a>
  &nbsp;
  <a href="https://github.com/Lokeshm25"><img src="https://img.shields.io/badge/GitHub-Profile-black?logo=github"></a>
  &nbsp;
  <a href="https://huggingface.co/Lokeshm25/spaces"><img src="https://img.shields.io/badge/Live%20Demo-Hugging%20Face%20Spaces-brightgreen?logo=huggingface"></a>
  &nbsp;
  <a href="#"><img src="https://img.shields.io/badge/Status-Open%20to%20Internships-yellow"></a>
</p>

---

## 🚀 About Me

I am a CSE student (2027 batch) at Maharaja Agrasen Institute of Technology, Delhi, building end-to-end AI systems across **Computer Vision**, **Generative AI**, and **Agentic AI**.

**Computer Vision is my core passion** — I go deep on architecture decisions through research before building, and I care about shipping models that actually work in production, not just on benchmarks.

Currently investigating cross-dataset generalization failure modes in deepfake detection, with a planned research submission. Alongside that, building and deploying LLM-based agents and RAG systems.

---

## 📌 Current Focus

- 🔬 Deepfake detection research — cross-dataset generalization, explainability (XAI), publication prep
- 🤖 Agentic AI — multi-step reasoning, hybrid retrieval, hallucination control
- 👁️ Computer Vision — detection, recognition, and robust model evaluation
- 🚀 End-to-end deployment — FastAPI, HuggingFace Spaces, cloud (AWS, GCP)

---

## 🛠️ Tech Stack

### **Languages**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/SQL-003B57?logo=mysql&logoColor=white">
</p>

### **ML / AI / Computer Vision**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/YOLO-00FFFF?logo=yolo&logoColor=black">
  &nbsp;
  <img src="https://img.shields.io/badge/FAISS-0085FF">
</p>

### **GenAI / Agents / NLP**
<p>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black">
  &nbsp;
  <img src="https://img.shields.io/badge/Groq%20SDK-111827">
  &nbsp;
  <img src="https://img.shields.io/badge/LLMs-6B4EFF">
  &nbsp;
  <img src="https://img.shields.io/badge/RAG-10B981">
  &nbsp;
  <img src="https://img.shields.io/badge/Pinecone-0085FF">
  &nbsp;
  <img src="https://img.shields.io/badge/Prompt%20Engineering-F59E0B">
</p>

### **Deployment & Tools**
<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/HuggingFace%20Spaces-FFD21E?logo=huggingface&logoColor=black">
  &nbsp;
  <img src="https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/GCP-4285F4?logo=googlecloud&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white">
  &nbsp;
  <img src="https://img.shields.io/badge/ngrok-1F1E2E">
</p>

---

## 🔬 Featured Projects

### 🤖 [Conversational Assessment Recommender Agent](https://github.com/Lokeshm25/SHL_assessment_task) — *July 2026*
> Custom dual-stage reactive agent built from scratch using raw Groq/Llama-3 SDK — no LangChain.

- Architected a **Router Agent** (intent classification + constraint extraction from conversation history) and **Synthesizer Agent** (grounded, hallucination-controlled recommendations)
- Hybrid retrieval: **FAISS semantic search + exact match** with context compression for token window optimization
- Deployed as a **FastAPI endpoint on HuggingFace Spaces** with strict JSON schema adherence
- 🔗 **[Live Demo](https://lokeshm25-shl-assessment-task.hf.space)**

---

### 🎭 [Deepfake Detection System](https://github.com/Lokeshm25/DeepFake_Detection_SIC) — *Ongoing Research*
> CNN-based deepfake detection pipeline with cross-dataset evaluation and planned research submission.

- Built using **PyTorch/TensorFlow** to identify manipulated facial media in video streams
- Trained on **DFDC and FF+**; cross-dataset evaluation on **CelebDF yielded 0.65 AUC**, surfacing a generalization gap now under active investigation
- Currently integrating **explainability methods (XAI)** and investigating failure modes toward a research paper

---

### 🚫 [NSFW Image Detector](https://github.com/Lokeshm25/NSFW_Image_Detector_API) — *April 2025*
> Production-grade FastAPI inference API with full auth, deployed at Vihaan 8.0 hackathon.

- **FastAPI + Hugging Face** vision model with confidence-scored output for downstream moderation
- Key-based authentication, CORS handling, and ngrok tunneling for secure public access
- Integrated into a **Chrome extension** with toxic-text detection and URL filtering — **top 15/200+ teams** at Vihaan 8.0 (DTU)

---

### 📄 [PDF Chatbot](https://github.com/Lokeshm25/PDF_Chatbot) — *Feb 2025*
> RAG pipeline for context-aware document Q&A and summarization.

- **FLAN-T5 + PDFPlumber + Pinecone** — semantic retrieval, text chunking, context-aware generation
- Built and tested on 10–50 page PDFs for accurate Q&A and summarization

---

## 🏆 Achievements

- 🥇 **Vihaan 8.0 (DTU)** — Top 15 / 200+ teams with an AI parental control solution
- 🏅 **Consigliere Case Study Competition** — Finalist
- 🎤 **Pitch Your Idea (MAIT 2.0)** — Finalist; presented to industry investors
- ☁️ **Google Cloud Champion Milestone** — Highest level in Cloud Arcade Facilitator Program

---

## 🎓 Certifications

- 🧠 **IBM SkillsBuild** — AI Agent Architect (2025)
- ☁️ **AWS Academy** — Machine Learning Foundations (2025)
- ☁️ **AWS Academy** — Generative AI Foundations (2025)
- ☁️ **Google Cloud Career Readiness** — Cloud Facilitator Program, Champion Milestone (2024)
- 🏅 **Credly Badges**: [lokesh-maheshwari.33aba167](https://www.credly.com/users/lokesh-maheshwari.33aba167)

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Lokeshm25&show_icons=true&theme=tokyonight&hide_border=true" width="48%">
  &nbsp;
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Lokeshm25&theme=tokyonight&hide_border=true" width="48%">
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Lokeshm25&layout=compact&theme=tokyonight&hide_border=true" width="48%">
</p>

---

## 📫 Connect with Me

<p align="left">
  <a href="https://www.linkedin.com/in/lokesh-maheshwari25/"><img src="https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin"></a>
  &nbsp;
  <a href="https://github.com/Lokeshm25"><img src="https://img.shields.io/badge/GitHub-Lokeshm25-black?logo=github"></a>
  &nbsp;
  <a href="https://www.credly.com/users/lokesh-maheshwari.33aba167"><img src="https://img.shields.io/badge/Credly-Badges-orange"></a>
</p>

🚀 Open to **Computer Vision**, **AI/ML**, and **GenAI** internships and entry-level roles.  
Feel free to explore my pinned projects and reach out!

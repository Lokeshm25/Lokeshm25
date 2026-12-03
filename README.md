<h1 align="center">Hi, I'm Lokesh Maheshwari 👋</h1>
<h3 align="center">AI/ML Engineer · Computer Vision · GenAI & RAG · B.Tech CSE '27 @ MAIT Delhi</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/lokesh-maheshwari25/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white"></a>
  <a href="mailto:l.maheshwari2023@gmail.com"><img src="https://img.shields.io/badge/Email-l.maheshwari2023%40gmail.com-EA4335?logo=gmail&logoColor=white"></a>
  <a href="https://huggingface.co/Lokeshm25"><img src="https://img.shields.io/badge/Hugging%20Face-Live%20demos-FFD21E?logo=huggingface&logoColor=black"></a>
  <img src="https://img.shields.io/badge/Open%20to-Jan%202027%20internships-2EA44F">
</p>

---

### About me

I build AI systems end to end and I care about one question more than the model: **does it still work when it meets real data and real users?**
That means hybrid retrieval with LLM explanations that have to cite their evidence, video deepfake detectors that I test on data they have never seen, and the tests and measurements that keep both honest.

- 🎓 B.Tech CSE at Maharaja Agrasen Institute of Technology, Delhi · GPA 8.7 · graduating June 2027
- 💼 Former **AI Tech Intern @ Autokryx** (Aug – Sep 2026)
- 🔬 Main interest: **Computer Vision**, alongside applied ML and Generative AI
- 📍 Delhi, India · open to Jan 2027 internships (Delhi NCR or remote)

---

### What I'm working on now

| | |
|---|---|
| 🧠 **Candidra** · explainable AI recruitment screening (3-person team, I own the matching engine) | Hybrid retrieval (pgvector + PostgreSQL full-text, Reciprocal Rank Fusion) → Qwen3 cross-encoder reranking → Qwen3-4B explanations that may only use computed evidence. 143 tests on real models; a reranker memory fix cut screening 33 resumes from ~300 s to **16 s** with identical ranking. *Repo is private, happy to demo.* |
| 🎭 **Deepfake detection research** | Reliability-conditioned fusion: per-frame degradation estimates (blur, compression, noise) decide how much a Mamba model trusts each evidence stream. Targeting *Information Fusion* (Elsevier). |
| 📱 **Pre-launch startup (stealth)** | Mobile + backend: offline upload queue, encrypted storage with sync and restore, CI with 13 test suites, 39 reviewed pull requests. |

---

### Experience

**AI Tech Intern · Autokryx Technologies** · Remote · Aug – Sep 2026
- Built the knowledge base for the company's multimodal RAG pipeline (3 subjects, 45,000+ words, 284 chunks); passed the 5-stage audit at 100% and fixed a vocabulary-truncation bug in the provided TF-IDF indexer.
- Wrote ~26 Python generator scripts that produced **5,880+ validated questions** for 3 companies; curated 7 more with an AI agent and human review of every draft.
- Tested the Kryx AI platform over 10 sessions and logged **28 bugs** (8 Critical, 8 High) in a 34-page report, including voice-interview answers that never reached scoring.

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| 🎭 [**Deepfake Detection System**](https://github.com/Lokeshm25/DeepFake_Detection_SIC) | Video detector: EfficientNet-B3 frames + Bi-LSTM with attention + calibrated stacked ensemble, trained on 5,083 FF++/DFDC videos. **~0.97 AUC** in-domain; honestly reported **0.65** (95% CI 0.62–0.68) on unseen Celeb-DF v2. Reproducible stack with provenance manifests and 190+ tests. | PyTorch · EfficientNet · Bi-LSTM · scikit-learn |
| 🤖 [**Conversational Recommender Agent**](https://github.com/Lokeshm25/SHL_assessment_task) · [Live demo](https://lokeshm25-shl-assessment-task.hf.space) | Router–Synthesizer agent built without LangChain: the router extracts intent and constraints as strict JSON, the synthesizer answers only from retrieved context (FAISS + exact match). | Groq · Llama-3 · FAISS · FastAPI · HF Spaces |
| 🚦 [**OmniGuard-Vision**](https://github.com/Shivu384/gridlock-_flipkart2.0) · [Live demo](https://huggingface.co/spaces/Lokeshm25/OmniGuard-Vision) | Edge-to-cloud AI traffic-enforcement platform for Flipkart Gridlock 2.0 (Round 2). I was team lead and systems architect: architecture, proposal and deployment. | YOLO · EasyOCR · Kafka · MongoDB · FastAPI · React · Docker |
| 🛰️ [**OrbitDesk Support Agent**](https://github.com/Lokeshm25/OrbitDesk_Support_Agent) | Local-first support agent in LangGraph: triage → hybrid BM25 + dense retrieval → grounded JSON answers → deterministic verifier that checks schema, citations and guardrails, with one revision retry before a safe fallback. No remote LLM APIs; routing and end-to-end tests. | LangGraph · Qwen2.5-1.5B · sentence-transformers · BM25 · pytest |
| 🚫 [**NSFW Image Detector**](https://github.com/Lokeshm25/NSFW_Image_Detector_API) | FastAPI image classifier with confidence scores and API-key auth, inside a Chrome extension with toxic-text and URL filtering. Top 15 / 200+ at Vihaan 8.0 (DTU). | FastAPI · Hugging Face · JavaScript |

<details>
<summary><b>Earlier projects</b></summary>

- [**PDF Chatbot**](https://github.com/Lokeshm25/PDF_Chatbot) (Oct – Dec 2024): RAG question answering over PDFs with PDFPlumber, FLAN-T5 and Pinecone.
- [**Face Recognition System**](https://github.com/Lokeshm25/Face_Recognition_System) (Feb 2025): MTCNN detection, FaceNet embeddings and an SVM classifier.
- [**Vehicle Detection**](https://github.com/Lokeshm25/Vehicle_Detection) (Sep 2024): YOLOv3 + OpenCV on images and video.
- **SSD object detection** (May 2025): SSD with a MobileNetV2 backbone on Pascal VOC.
- Also on my profile: [ml-from-scratch](https://github.com/Lokeshm25/ml-from-scratch) (learning repo for ML fundamentals: logistic regression with gradient descent and a 2-layer neural network with backprop, built from scratch) and [resume_matching_engine](https://github.com/Lokeshm25/resume_matching_engine) (hackathon challenge).

</details>

---

### Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,ts,js,swift,pytorch,tensorflow,sklearn,opencv,fastapi,postgres,redis,mongodb,react,docker,aws,gcp,git,githubactions&perline=10" />
</p>

**AI / ML:** PyTorch · TensorFlow · scikit-learn · EfficientNet · Bi-LSTM / attention · Mamba · YOLO · OpenCV · FaceNet
**GenAI:** LLMs · RAG · hybrid retrieval (RRF) · cross-encoder reranking · grounded generation · Qwen3 · Llama-3 (Groq) · Hugging Face · FAISS · Pinecone
**Backend:** FastAPI · Celery · Redis · PostgreSQL / pgvector · Supabase · Docker · GitHub Actions
**Testing & evaluation:** unit / E2E / load testing · mutation testing · bootstrap CIs · stability studies

---

### Achievements & certifications

- 🏅 **NPTEL Cloud Computing (IIT Kharagpur)**: 94%, top 1% of 46,098 candidates (2026)
- 🚦 **Flipkart Gridlock 2.0**: Round 2, team lead
- 🥇 **Vihaan 8.0 (DTU)**: top 15 / 200+ teams
- 🎤 **Pitch Your Idea (MAIT 2.0)**: finalist, presented to industry investors · **Consigliere Case Study**: finalist · **Tally Code Brewers**: semi-finalist
- 🧑‍🏫 **IEEE MAIT Student Branch**: Mentor (previously Technical Head and AI/ML SIG Lead), 6+ events organised
- 📜 IBM SkillsBuild AI Agent Architect · AWS Academy ML Foundations · AWS Academy Generative AI Foundations · Google Cloud Facilitator (Champion milestone) · [Credly badges](https://www.credly.com/users/lokesh-maheshwari.33aba167)

---

### GitHub activity

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Lokeshm25&theme=tokyonight&hide_border=true" width="60%">
</p>

---

<p align="center">
  <b>Hiring for a Jan 2027 AI/ML, computer vision or GenAI intern?</b> Let's talk:
  <a href="https://www.linkedin.com/in/lokesh-maheshwari25/">LinkedIn</a> · <a href="mailto:l.maheshwari2023@gmail.com">Email</a>
</p>

# Hi, I'm Vansh Mittal 👋

<p align="center">
  <b>AI Evaluation | LLM Benchmarking | Agentic Systems | Voice AI</b><br/>
  B.Tech CSE (Data Science), ABES Engineering College · 2027
</p>

<p align="center">
  <a href="https://linkedin.com/in/vanshmittal18"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:mittalvansh21@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://vansh-18-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-7C3AED?style=flat&logo=vercel&logoColor=white" /></a>
</p>

---

## About

I'm a Computer Science undergraduate focused on evaluating AI systems and building practical AI applications. My work includes authoring benchmark tasks, reviewing model outputs, testing LLM agents, and building evaluation pipelines for voice and retrieval-based systems.

Current interests: LLM evaluation, benchmark design, agent reliability, speech AI, RAG, and multimodal systems.

## Internship and Freelance Experience

### Computer Vision Intern · Subk Impact Solutions
- Engineering prompts for a vision LLM to detect and transcribe agent-customer interviews in field-verification videos,
with start/end timestamp detection.
- Building a YOLO/OpenCV people-tracking pipeline with zone-based dwell-time analysis, applied to bakery CCTV to
analyze cash-counter service time, queues and staff presence through an interactive dashboard.

### AI Systems Evaluation Intern · AirDawg Labs
- Authored 19 tasks for Terminal-Bench 2.1 and 3, an LLM agent benchmark (9 accepted after review), each with a
verifiable test harness targeting reasoning gaps in CLI and Linux problem-solving.
- Designed correctness and efficiency rubrics and revised tasks from reviewer feedback to resolve ambiguity, missing
information and grading issues.
- Stress-tested tasks against frontier models (GPT 5.6, Opus 5) to validate difficulty and surface failure modes.

### AI Evaluation Freelancer · Deccan AI
- Completed 4 Gemini App Benchmark (GAB) evaluation tasks, with all 4 accepted after quality review.
- Evaluated multi-turn interactions across two AI models using identical user intents, assessing instruction fulfilment,
response quality and generated artifacts.
- Verified conversation records, generated artifacts and evaluation evidence, documenting key turns and model
failures.

### AI Rsearch Intern · DEAL, DRDO
- Built a production RAG pipeline processing 10,000-100,000 defence-relevant records with intelligent retrieval and
analysis.
- Engineered LangGraph agentic workflows for multi-step decisions, improving retrieval accuracy and cutting manual
intervention.

---

## Featured Projects

### [VoiceCrashLab](https://github.com/vanshhh18/VoiceCrash-Lab)
**Black-box testing framework for Indic voice agents**

Generates Hinglish scenarios, applies realistic audio disturbances, tests external voice agents, and evaluates their responses.
- Tests traffic, crowd, fan, phone-line, muffled-speech, and audio-dropout conditions.
- Uses Gnani Timbre for speech generation and Gnani Prisma for transcription.
- Uses an LLM judge to assess goal completion, key-fact accuracy, clarification, hallucination, and safety.
- Produces failure categories, scorecards, and suggested improvements.

**Stack:** Python, FastAPI, Groq, Gnani Timbre, Gnani Prisma

### [Spoken-Audio Grammar Scoring Engine](https://github.com/vanshhh18/Grammar-Scoring-Engine)
**Speech representation learning and model evaluation**

Predicts grammar scores from spoken audio using frozen speech-model embeddings and a stacked ensemble.
- Worked with 769 training clips and 216 test clips.
- Combined 13 model/feature blocks using non-negative linear stacking.
- Achieved 0.4735 repeated-CV RMSE and ranked 48/463 on the competition leaderboard.
- Documented experiments that did not improve performance and the limits of the validation setup.

**Stack:** Python, PyTorch, WavLM, Whisper, HuBERT, XLS-R, scikit-learn, CatBoost

### [OpsCopilot](https://github.com/vanshhh18/OpsCopilot)
**LLM agent with tool-use evaluation and human approval**

A LangGraph ReAct agent for business operations across memberships, users, bookings, and revenue.
- Separates read operations from data-changing actions.
- Requires human approval before executing write operations.
- Includes input validation and adversarial edge-case tests.
- Recorded 100% intent-to-tool accuracy across 12 test queries; also documents a validation gap found during testing.

**Stack:** Python, FastAPI, LangGraph, LangChain, SQLAlchemy, SQLite, Groq

### [RAG Chatbot with Evidence Checks](https://github.com/vanshhh18/hallucination-detector-rag)
**Document Q&A with citations and abstention**

Answers questions from uploaded documents, cites supporting chunks, abstains when evidence is missing, and flags potentially unsupported or conflicting claims.
- Includes a repeatable 13-case evaluation covering answerable, unanswerable, follow-up, conflict, and adversarial inputs.
- Documents retrieval-threshold calibration and the limitations of heuristic evidence checks.

**Stack:** Python, Streamlit, FAISS, Sentence Transformers, Groq

### [RecoverAI](https://github.com/vanshhh18/RecoverAI)
**Payment failure diagnosis and revenue recovery**

Uses a classifier and adaptive policy engine to choose recovery actions, with guardrails and an audit trail.
- Achieved 88.9% classifier accuracy on a held-out test set.
- On 180 synthetic held-out payment cases, reported a 61.0% recovery rate versus 40.4% for blind retry.

**Stack:** Python, scikit-learn, Streamlit, Groq, Razorpay Test Mode

### [Hybrid RAG System](https://github.com/vanshhh18/hybrid-rag-system)
**Technical documentation assistant**

Combines BM25 keyword retrieval and FAISS semantic search in a LangGraph workflow to generate grounded responses.

**Stack:** Python, LangChain, LangGraph, FAISS, BM25, Groq

---

## Technical Skills

- **Languages:** Python, SQL, JavaScript
- **AI / ML:** scikit-learn, PyTorch, NLP, speech AI, computer vision, Pandas, NumPy
- **LLM Systems:** LLM evaluation, benchmark design, prompt engineering, LangChain, LangGraph, RAG, FAISS, ChromaDB, Hugging Face
- **Backend / Tools:** FastAPI, Streamlit, SQLAlchemy, Docker, Git, GitHub, n8n

## Education

**B.Tech, Computer Science and Engineering (Data Science)**  
ABES Engineering College | 2023–2027  
CGPA: 7.32 / 10

---

<p align="center">
  <i>Open to AI evaluation, benchmark engineering, LLM quality, and applied AI opportunities.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=vanshhh18&style=flat&color=0A66C2&label=Profile+Views" />
</p>

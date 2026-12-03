<h1 align="center">Ziad Mazloum Mohammed</h1>

<p align="center">
  <strong>AI / ML Engineer</strong> · B.Sc. Computer Science (AI), First Class Honours, The Open University (UK) · Cairo, Egypt
</p>

<p align="center">
  I build systems that put language models to work — retrieval pipelines, agents that
  answer with their sources, and fine-tuned models that run on hardware people actually own.
</p>

<p align="center">
  <a href="https://github.com/ze2322?tab=repositories"><img src="https://img.shields.io/badge/Open_to-AI_%2F_ML_Engineer_roles-2ea44f?style=flat-square" alt="Open to AI / ML Engineer roles"></a>
  <a href="mailto:ziadmazloum@outlook.com"><img src="https://img.shields.io/badge/Email-ziadmazloum@outlook.com-informational?style=flat-square&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/ziad-mazloum-mohammed-925b83171"><img src="https://img.shields.io/badge/LinkedIn-Ziad_Mazloum-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## What I work on

**Retrieval-augmented generation.** Most of my projects come back to the same
question: how do you get a useful answer out of a model *and* show the user where
it came from? That shows up as FAISS and TF-IDF retrievers, chunking strategies,
citation tracking, and confidence scoring.

**Running models locally.** Ollama, 4-bit quantization, LoRA adapters. An 8B model
on a consumer GPU, or a document assistant where the document never leaves the
machine, is more interesting to me than an API call to someone else's cluster.

**Making it hold together.** Injected dependencies so pipelines can be tested
without a GPU, CI that runs on every push, and error types that produce a message
rather than a stack trace. A model is one component of a working system.

---

## Selected projects

| Project | What it does | Built with |
|---|---|---|
| **[Deepfake Detection for Multimedia](https://github.com/ze2322/deep-fake-detection-for-multimedia)** | Detects AI-generated images, video and audio with three models — one per medium — reporting the probability and threshold behind every verdict, and saying *inconclusive* rather than guessing. 96.1% / 86.0% / 98.6% test accuracy. | TensorFlow · Keras · MTCNN · Flask · PostgreSQL |
| **[AI Legal Document Assistant](https://github.com/ze2322/AI-Legal-Document-Assistant)** | Ask questions about a PDF or DOCX contract and get streamed answers with the source chunks that produced them. Fully local — the document never leaves the machine. | FAISS · Sentence Transformers · Llama 3.2 · Ollama · Streamlit |
| **[Retail Analytics Copilot](https://github.com/ze2322/retail-analytics-copilot)** | Routes each business question to SQL, to document retrieval, or to both, and returns the answer with the query it ran, its citations and a confidence score. Degrades from LLM-generated SQL to vetted templates to retrieval, so one missing component never fails a question. | LangGraph · DSPy · SQLite · Streamlit |
| **[Medical Q&A Assistant](https://github.com/ze2322/medical-Q-A-assisstant)** | LLaMA 3.1 8B fine-tuned on MedQuAD with LoRA and served in 4-bit, behind a prompt layer that refuses individualised diagnosis and flags emergency language. | PEFT · Transformers · bitsandbytes · Streamlit |
| **[Electro Pi Technical Test](https://github.com/ze2322/ai-engineer-technical-test)** | Four-part AI engineering submission: a LiveKit voice agent, a RAG pipeline, an LLM quantization benchmark, and a Dockerised FastAPI service. | LiveKit · FastAPI · Transformers · Docker |
| **[Ziad API Plugin](https://github.com/ze2322/ziad-api-plugin)** | A WordPress plugin exposing an external REST API three ways — a Gutenberg block, an admin screen and a WP-CLI command — with transient caching. | PHP · Gutenberg · Composer · WP-CLI |

---

## Tools

**Languages** — Python, PHP, SQL, JavaScript, Dart

**ML & LLM** — PyTorch, TensorFlow, Keras, Transformers, PEFT / LoRA, bitsandbytes, Sentence Transformers, scikit-learn

**LLM systems** — RAG, LangChain, LangGraph, DSPy, FAISS, Ollama, llama.cpp-class local inference, prompt design, quantization

**Backend & data** — FastAPI, Flask, Streamlit, PostgreSQL, SQLite, Docker, REST APIs

**Practice** — pytest / unittest, GitHub Actions, ruff, git

---

## Currently

Graduated with a First Class Honours B.Sc. in Computer Science (AI) from The Open University (UK);
my graduation project is the deepfake detection system above. Since mid-2024 I have worked as a
freelance AI engineer on Upwork, delivering LLM, RAG and agent solutions for startup clients.
Looking for **AI / ML Engineer roles** — in Egypt, the Gulf, or remote.

The fastest way to see how I work is the
[Retail Analytics Copilot](https://github.com/ze2322/retail-analytics-copilot) README:
it explains why the agent falls back the way it does, and what the design does not
cover.

<p align="center">
  <a href="mailto:ziadmazloum@outlook.com">ziadmazloum@outlook.com</a>
</p>

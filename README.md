# Hi, I'm Sean Bugarin 👋

**AI Engineer.** I build AI agents and RAG systems that work in real settings, and I make them trustworthy with evaluation, guardrails, and human-in-the-loop controls.

Dual degree in Computer Science from **Duke University** (USA) and **Duke Kunshan University** (China). I've worked in Shanghai, Hong Kong, and remotely with a US team.

[LinkedIn](https://www.linkedin.com/in/sasalfreid) · [Website](https://siegera.com/)

---

## What I work on

- **AI agents in production:** tool-calling LLM agents with human approval, autonomy limits, and blocking of untrusted input.
- **Evaluation:** test sets, eval frameworks, and failure analysis that catch AI that fails quietly.
- **RAG you can verify:** cited answers, quotes checked against the source in code, and refusal when the documents don't have the answer.
- **Automation and integrations:** APIs, webhooks, and test rigs that reproduce failures without touching production.

## Featured projects

### 🔁 [GroundLoop](https://github.com/sieguerra/signature-work): agentic RAG that checks its own answers
Signature Work at Duke Kunshan University (mentor: Prof. Bing Luo). Each answer is judged, failures are diagnosed, a bounded repair is applied, and every step is saved as a trace.
- Thin-retrieval accuracy **0.81 → 0.97** in an 88-question, 3-collection study.
- Self-diagnosis matched ground truth on **76 of 98** failures.
- Prompt-injection guardrails: retrieved text is treated as data, planted documents are blocked, deterministic span and source checks back up the LLM judge.
- **532 automated tests** in GitHub Actions CI. Python, FastAPI, JavaScript.
- **[Live read-only demo](https://sieguerra.github.io/groundloop/)** · [Code](https://github.com/sieguerra/signature-work)

### 📄 Supplier Document Intelligence: cited answers from pharmaceutical documents
Started in my Pfizer externship, then extended on my own. OCR, hybrid dense + BM25 retrieval, a React viewer that highlights each cited quote on the PDF, and a LangGraph verify-and-retry loop that rejects invented quotes and lot numbers.
- Correct answers **73.9% → 96.2%** (mean of 3 runs, 96-question eval set), errors cut about **7x**, with the same LLM.
- Refused every unanswerable question.
- *Private repository; walkthrough available on request.*

### 🎯 [Winnow](https://github.com/sieguerra/Winnow): score a freelance job post, draft a proposal, grade it
Paste a job post: Winnow scores the fit, drafts from your real projects, and grades the draft against a rubric. FastAPI + React.

## Experience

| | |
|---|---|
| **Ivey** (US) · Software Engineer, Independent Contractor | Hardened autonomous tool-calling agents (human-in-the-loop, autonomy limits, sender verification); built an eval framework across 208 production runs that caught a silent 50.5% failure; 86K-line-item ground-truth dataset that cut false positives from 72% to 0%. |
| **Pfizer** · AI Engineer (Extern) | RAG pipeline for supplier documents (OCR, LlamaIndex, BGE, Gradio) with cited sources. |
| **Steelcase** · GenAI Engineer (Intern), Shanghai | Automated QA for AI-generated images (GPT-4o vision, DINOv2); the team adopted it in place of most manual review. |
| **ChatDKU** · AI Researcher | University-wide Qwen3-8B agentic RAG assistant: relevance +30%, hallucination −25% on a test set (RAGAs, DeepEval). |

## Tech

**AI:** LLM agents · tool calling · RAG · evals · LangGraph · LlamaIndex · LangChain · ChromaDB · RAGAs · DeepEval · Claude Code  
**ML:** PyTorch · Hugging Face Transformers · scikit-learn · OpenCV · GPT-4o vision · DINOv2  
**Engineering:** Python · JavaScript · Node.js · React · FastAPI · PostgreSQL · Docker · GitHub Actions · Linux

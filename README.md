<h1 align="center">Mohamed Elashri</h1>
<p align="center"><b>AI &amp; ML Engineer | Backend Developer | Python, PyTorch, RAG &amp; FastAPI</b></p>
<p align="center">Delta University for Science and Technology, Egypt<br>Open to AI/ML engineering and Python backend internships</p>
<p align="center"><a href="Mohamed_Elashri_CV.pdf"><b>Download my CV (PDF)</b></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Cfastapi%2Cdjango%2Cflask%2Cdocker%2Cgit%2Cgithubactions%2Csqlite&theme=dark&perline=9">
    <img alt="Python, PyTorch, FastAPI, Django, Flask, Docker, Git, GitHub Actions, SQLite" src="https://skillicons.dev/icons?i=py,pytorch,fastapi,django,flask,docker,git,githubactions,sqlite&theme=light&perline=9">
  </picture>
</p>

## About

I am a third-year Artificial Intelligence student focused on shipping machine learning, NLP, and LLM features inside reliable Python backend services. I build end-to-end systems—from fine-tuning transformers and evaluating RAG pipelines to serving models behind tested FastAPI, Django, and Flask APIs with CI and Docker. I prefer reproducible benchmarks, clear documentation, and honest reporting of model limitations.

## Core expertise

| Area | What I use |
|------|------------|
| AI & ML | PyTorch, Hugging Face Transformers, Fine-tuning (MARBERT, CAMeLBERT-Mix), Computer Vision (MediaPipe 3D Landmarks), scikit-learn, NLP, Demand Forecasting |
| LLM & RAG | Retrieval-Augmented Generation (RAG), Hybrid BM25 + Dense Retrieval, ChromaDB, LLM API Integration, Citation Grounding |
| Backend & Serving | Python, FastAPI, Django, Django REST Framework, Flask, REST API design, input validation, Redis rate limiting |
| Data & Storage | Pandas, NumPy, SQL, Django ORM, SQLite |
| Testing & Delivery | pytest, unittest, GitHub Actions CI, Docker, Docker Compose, Bandit |

## Featured projects

### [EsharaAI — Arabic & Egyptian Sign Language Recognition](https://github.com/mohmamed-elashri/EsharaAI-Sign-Language)
Real-time 32-class Arabic & Egyptian Sign Language recognition powered by MediaPipe 3D hand landmarks and a lightweight PyTorch Residual MLP (`SignResMLP`, 1.25 MB).
- Engineered an 88-dim translation-, scale-, and handedness-invariant geometric feature pipeline trained on `202,957` real landmark samples across 4 datasets (`ASLAD`, `ArASL`, `ArSL21L`, `AASL`)
- Achieved **`98.78%` Top-1 Accuracy** (**`98.79%` Macro-F1**, **`99.74%` Top-3**) on `25,347` unseen official test samples with sub-millisecond CPU inference via FastAPI
- Bilingual (Arabic RTL / English LTR) live webcam studio with 32-sign interactive test deck, Arabic word builder, `ar-EG` speech synthesis, Docker, and GitHub Actions CI

### [InsightAI Platform](https://github.com/mohmamed-elashri/InsightAI-Platform)
Bilingual (Arabic RTL / English LTR) Aspect-Based Sentiment Analysis platform for real-world Arabic and Egyptian dialect customer reviews.
- Progressed from base MARBERT (`51.79%` Joint Micro-F1) → calibrated decoding (`74.37%`) → hybrid n-gram + clause refinement (`76.17%`) → partial token-attention fine-tuning (`78.78%`) → full 12-block BF16 CUDA fine-tuning (`79.76%`, `97/155` exact matches on internal validation split)
- FastAPI inference service with automatic Demo Mode fallback (runs immediately without binary weights), CSV/XLSX batch import, and interactive OpenAPI `/docs`
- Zero-dependency bilingual dashboard with interactive aspect filtering, span-level evidence inspection, CSV/JSON/PDF export, Docker support, and GitHub Actions CI

### [AI Clinical Decision Support](https://github.com/mohmamed-elashri/ai-clinical-decision-support)
Team project: retrieval-augmented question answering over WHO hypertension guidelines. See the repository's `ATTRIBUTION.md` for team credit and my specific contributions.
- Flask REST API with API-key authentication and Redis-based rate limiting
- Hybrid BM25 and dense retrieval (ChromaDB); paraphrase `PageRecall@3` improved from `80%` to `100%` on a 30-question benchmark (`Precision@3` is `60%`; small self-built benchmark, not clinical validation)
- Schema-validated, citation-grounded answers; API contract tests; Docker Compose and GitHub Actions

### [SYNCORE Forecasting](https://github.com/mohmamed-elashri/syncore-forecasting)
Team project: demand forecasting paired with a deterministic inventory decision engine.
- Combines statistical/ML demand forecasting with structured business-rule inventory optimization
- Designed for transparent, reproducible operational decision-making rather than black-box predictions

### [Gym Assistant System](https://github.com/mohmamed-elashri/Gym_Assistant_System)
Django and Django REST Framework platform for fitness assessment and planning.
- Scikit-learn models for fitness level and calorie estimates behind REST endpoints
- LLM-generated workout plans with provider fallback
- Authenticated API (session auth with CSRF), secure production defaults, structured JSON logging
- GitHub Actions: lint, pytest on Python 3.11 and 3.12, mypy, coverage reporting (`82%` line coverage in CI), Bandit, pip-audit, Docker build

## Engineering interests

- Putting NLP, fine-tuned transformers, and RAG pipelines into production APIs
- Reliable AI systems: grounding, quantitative evaluation, and graceful fallback modes
- Clean REST API design, automated testing, CI/CD, and security basics for Python services

## More work

- [Luqya](https://github.com/mohmamed-elashri/luqya): Arabic Lost & Found web platform (TypeScript)
- [Tourism in Egypt](https://mohmamed-elashri.github.io/tourism-in-egypt/): Arabic (RTL) static site on GitHub Pages (Lighthouse: Accessibility 100, SEO 100)
- [C# coursework](https://github.com/mohmamed-elashri/csharp-coursework): six introductory console exercises, built in GitHub Actions

## Connect

- LinkedIn: [Mohamed Elashri](https://www.linkedin.com/in/mohamed-elashri-7a020036b)
- GitHub: [mohmamed-elashri](https://github.com/mohmamed-elashri)

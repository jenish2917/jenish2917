# Jenish Barvaliya

**AI/ML engineer building production software end to end** — real-time computer vision, multi-modal GenAI systems, FastAPI backends, and the React front ends on top.

Surat, Gujarat, India · Open to freelance and remote roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jenish--barvaliya-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/jenish-barvaliya-4b5312369)
[![GitHub](https://img.shields.io/badge/GitHub-jenish2917-181717?logo=github&logoColor=white)](https://github.com/jenish2917)
[![Email](https://img.shields.io/badge/Email-jenishbarvaliya2012@gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:jenishbarvaliya2012@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-%2B91%2095100%207247-25D366?logo=whatsapp&logoColor=white)](tel:+919510007247)

---

## Summary

AI/ML engineer with 8+ months building real-time computer vision systems, multi-modal GenAI engines and scalable ML infrastructure. Production work spans zero-latency visual inspection (DINOv2, YOLO, high-speed screen capture), rubric-grounded LLM evaluation, scraping and SEO intelligence pipelines, and FastAPI microservices on cloud GPU clusters. I care about the unglamorous parts: honest error handling, real tests, and systems that say when they are unsure instead of quietly producing something wrong.

---

## Experience

**Freelance AI & Full-Stack Engineer — Independent** · Remote · Aug 2026 – Present

- Built **CADFlow** ([cad-converter](https://github.com/jenish2917/cad-converter)): CAD conversion where every file gets a preflight report with specific warning codes, hard blockers are refused instead of producing silently broken output, and accuracy is never claimed without measured ground truth — backed by a golden regression suite
- Delivered **NODALALI** ([realestalePlatform](https://github.com/jenish2917/realestalePlatform)), a real estate platform spanning a FastAPI backend (async SQLAlchemy, Alembic, Celery, Redis, Elasticsearch), a React 19 web app and an Expo mobile app from one monorepo
- Shipped a [social media scheduler](https://github.com/jenish2917/social_media_app) across 13+ platforms with a Gemini + Imagen 4 image pipeline, 24 marketing strategies, per-platform cropping and social listening
- Built the **[Ashraya Architects](https://architects.ashrayacorporation.com/)** site ([ashraya-architects](https://github.com/jenish2917/ashraya-architects)) for **[Ashraya Corporation](https://ashrayacorporation.com/)** on Next.js 16 / React 19 / Tailwind v4 with client-managed content and a palette derived from the brand logo
- Built **HisaabKaroo** — GST billing, khata ledger, inventory and accounting SaaS for Indian businesses (tax invoices with CGST/SGST/IGST, Rule 46 layouts, party ledgers, day book, GST reports): React + Vite + TypeScript web app, Expo mobile workspace and Postgres backend, built for small businesses replacing Tally/Busy/Zoho Books — 1,700+ commits
- Client work is under NDA; architecture and code walkthroughs available on request

**AI/ML Engineer — [Krira AI](https://kriraai.com)** · Surat, India · Jan 2026 – Aug 2026

- Architected an end-to-end real-time visual inspection pipeline ([positional printing QC](https://www.kriraai.com/case-studies/positional-printing-qc-automation)): high-speed screen capture, fabric localisation with YOLO, DINOv2/DINOv3 visual encoders and a 5-head neural architecture emitting hardware signals at **<0.5s latency**, cutting fabric waste by 35%+ (~₹2.9 Cr annual saving)
- Engineered an asynchronous multi-modal evaluation engine ([OSM AI exam grading](https://www.kriraai.com/case-studies/osm-ai-exam-grading-automation)) combining document OCR, CV page stitching and splitting, and rubric-grounded LLM scoring of handwritten answers — grading turnaround went from weeks to minutes per paper
- Built an automated scraping and SEO intelligence pipeline with Scrapling and NLP classification: backlink discovery, domain authority verification, content categorisation
- Orchestrated batch model inference across Yotta Cloud GPU clusters through high-throughput FastAPI microservices and async task queues; production MLOps and model-serving workflows

**AI/ML Engineer Intern — Elite Technocrats** · Surat, India · May 2025 – Jun 2025

- Built and deployed an AI documentation automation tool with Django and React, cutting manual documentation time by 60%
- Architected a data pipeline for preprocessing and validating large datasets, holding 99% data integrity for downstream NLP and ML work

---

## Projects

### AI, computer vision and document automation

| Repository | What it does | Stack |
|---|---|---|
| **[smartgriev](https://github.com/jenish2917/smartgriev)** | AI civic grievance platform for Indian citizens: complaints in 12 Indian languages, Gemini chatbot, YOLOv8 image defect analysis, multilingual sentiment at 87% accuracy, voice and image input, GPS capture, live tracking. 140+ Playwright E2E tests. | React · TypeScript · Django REST · Gemini |
| **[EasyArch](https://github.com/jenish2917/EasyArch)** *(private)* | Architectural design automation: DINOv2 floorplan vectorisation to DWG with 95%+ category accuracy, multi-task PyTorch model with progressive resolution training (128→384px), 70% loss improvement | PyTorch · DINOv2 · CAD |
| **[cad-converter](https://github.com/jenish2917/cad-converter)** *(private)* | CADFlow — honest CAD conversion: per-file preflight report with specific warning codes, hard blockers refused instead of producing silently broken output, golden regression suite, no accuracy claim without measured ground truth | Python · CAD tooling |
| **[computer-vision](https://github.com/jenish2917/computer-vision)** | Detection, segmentation, training and evaluation experiments | Python · OpenCV · PyTorch |
| **[ashwam-ml-assessment](https://github.com/jenish2917/ashwam-ml-assessment)** | Evidence-grounded extraction, stability analysis and production monitoring exercises, each with its own CLI package | Python |
| **[mitting_angent](https://github.com/jenish2917/mitting_angent)** *(private)* | Action-item detection dataset — 1M labelled examples across corporate, government, tech, academic and healthcare text, built for BERT training | Python · BERT |
| **[agent](https://github.com/jenish2917/agent)** | Coding assistant running on a free local GLM-4 model, no paid APIs | Python · GLM-4 |
| **[dream11-team-predictor](https://github.com/jenish2917/dream11-team-predictor)** | ML model predicting optimal Dream11 fantasy teams for IPL matches | Python · JavaScript |
| **[movie_recomendation_system](https://github.com/jenish2917/movie_recomendation_system)** | Streamlit app recommending movies by similarity | Python · Streamlit |
| **[Email-sms_spam_detection](https://github.com/jenish2917/Email-sms_spam_detection)** | Spam classification on SMS and email text | Python · scikit-learn |
| **[daily-news-reels](https://github.com/jenish2917/daily-news-reels)** | Automation for turning daily news into short-form reels | Python |

### Full-stack products and platforms

| Repository | What it does | Stack |
|---|---|---|
| **[a2a-registry](https://github.com/jenish2917/a2a-registry)** | Production-ready Agent Registry for the A2A protocol: registration, skill/tag discovery, semantic search over embeddings, health monitoring, Docker deploy, sub-100ms queries | TypeScript · PostgreSQL · pgvector · Redis |
| **[HisaabKaroo](https://hisabkaroo.ashrayacorporation.com)** *([Billing-software](https://github.com/vasantbhaibarvaliya-alt/Billing-software), private — hosted under a partner account)* | GST billing and khata/accounting SaaS for Indian businesses: tax invoices with CGST/SGST/IGST, Rule 46 layout and amount in words, purchase bills, inventory, party ledgers, payments and GST reports. [Live product](https://hisabkaroo.ashrayacorporation.com) | React · Vite · TypeScript · Expo · Postgres |
| **[realestalePlatform](https://github.com/jenish2917/realestalePlatform)** *(private)* | NODALALI real estate monorepo: FastAPI backend with async SQLAlchemy, Alembic, Celery, Redis and Elasticsearch; React 19 web app; Expo mobile app | FastAPI · React 19 · Expo |
| **[social_media_app](https://github.com/jenish2917/social_media_app)** *(private)* | Scheduler across 13+ social platforms with a Gemini + Imagen 4 image pipeline, 24 marketing strategies, media library with per-platform cropping, and social listening | Django · React · Vite · Gemini |
| **[ashraya-architects](https://github.com/jenish2917/ashraya-architects)** *(private)* | Architecture studio site for [Ashraya Corporation](https://ashrayacorporation.com/): Next.js 16 / React 19 / Tailwind v4 with an HCP content structure, client-managed content and a palette derived from the logo. [Live site](https://architects.ashrayacorporation.com/) | Next.js · React 19 · Tailwind |
| **[news-app](https://github.com/jenish2917/news-app)** *(private)* | Privacy-focused Android app with encrypted messaging, calls and media sharing | Python · Android |
| **[code-docgen](https://github.com/jenish2917/code-docgen)** | Upload source code, get structured documentation back | Django REST · React · DeepSeek |
| **[Ashraya_web](https://github.com/jenish2917/Ashraya_web)** | React + Vite build for [Ashraya Architects](https://architects.ashrayacorporation.com/) ([Ashraya Corporation](https://ashrayacorporation.com/)) | React · Vite |

### Coursework, practice and assignments

| Repository | What it is |
|---|---|
| **[Machine-Learning](https://github.com/jenish2917/Machine-Learning)** · **[Deep-Learning](https://github.com/jenish2917/Deep-Learning)** · **[Python](https://github.com/jenish2917/Python)** | Notebook collections — algorithms implemented from scratch and worked through by hand |
| **[summer-internship](https://github.com/jenish2917/summer-internship)** | Internship work: housing-price and Iris datasets, plus trading-strategy backtests (EMA, MACD, RSI, MFI, Keltner, ADX) |
| **[sem_5](https://github.com/jenish2917/sem_5)** · **[sem_6](https://github.com/jenish2917/sem_6)** | Semester project and lab work |
| **[jala_project](https://github.com/jenish2917/jala_project)** | JALA Academy training assignments |
| **[Prodigy-InfoTech-tasks](https://github.com/jenish2917/Prodigy-InfoTech-tasks)** | Web development internship tasks |
| **[CLG_AI](https://github.com/jenish2917/CLG_AI)** | Fork — college AI project collaboration |

---

## Education

**B.Tech, Information Technology** — Sarvajanik College of Engineering and Technology, Surat
Expected graduation May 2026 · CGPA 9.34 / 10

## Certifications

- [Foundation Course on Green Skills and Artificial Intelligence](https://drive.google.com/file/d/1-Y9t-30E50JBxOdNqH-DiH6p8uGiFokG/view) — Skills4Future, AICTE & Edunet Foundation (Mar 2025)
- [GenAI Powered Data Analytics Job Simulation](https://drive.google.com/file/d/1ugUh0pVpMiMgldPnV-DbVi7WWZvwQAip/view) — Forage (Jun 2025)

---

## Find me online

| Platform | Profile |
|---|---|
| LinkedIn | [linkedin.com/in/jenish-barvaliya-4b5312369](https://linkedin.com/in/jenish-barvaliya-4b5312369) |
| GitHub | [github.com/jenish2917](https://github.com/jenish2917) |
| X | [@jenish2917](https://x.com/jenish2917) |
| Reddit | [u/jenish2917](https://www.reddit.com/user/jenish2917/) |
| YouTube | [@jenishbarvaliya4948](https://www.youtube.com/@jenishbarvaliya4948) |
| Email | [jenishbarvaliya2012@gmail.com](mailto:jenishbarvaliya2012@gmail.com) |

---

## Stack

`Python` `FastAPI` `Django REST` `Celery` `Redis` `PostgreSQL` `pgvector` `Elasticsearch`
`PyTorch` `OpenCV` `DINOv2/v3` `YOLO` `Gemini` `OpenAI`
`TypeScript` `React` `Next.js` `Vite` `Tailwind`
`Docker` `Playwright` `Scrapling` `Yotta GPU Cloud` `GitHub Actions`

---

## Currently

- Building CAD conversion tooling with a quality-first pipeline: preflight validation, golden regression tests, honest confidence reporting
- 5,800+ contributions in 2026 across client and personal work
- Taking on freelance projects — AI features, document automation, full-stack builds

<sub>If you are hiring for something involving AI that has to work in production, not just in a demo — that is the work I want.</sub>

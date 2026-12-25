# AI Career Intelligence Platform

An end-to-end, AI-powered career readiness and resume intelligence platform built with **Flask**, **MySQL / TiDB**, **Qwen2.5-7B-Instruct (Hugging Face / Together AI)**, and **Cloudinary**. It helps students and job seekers parse resumes, benchmark ATS & skill match scores against target companies, optimize and build tailored resumes, generate personalized learning roadmaps, practice AI-driven mock interviews, and export professional career reports.

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Workflow](#project-workflow)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Environment Configuration](#environment-configuration)
- [Local Development Setup](#local-development-setup)
- [Deployment](#deployment)

---

## Key Features

- **Authentication & User Settings**: Secure registration, login, password reset flow, and user preferences (`light` / `dark` / `system` themes, notifications) backed by `flask-bcrypt` and `flask-wtf`.
- **Student Profile & Portfolio**: Manage personal details, career objectives, education, technical skills (with categories & proficiency), projects, certifications, work experience, and profile photos with completion tracking.
- **Resume Upload & Smart Parsing**: Upload PDF/DOCX/DOC resumes (up to 5 MB) with automated text extraction (`pdfplumber` / `pypdf` / `PyPDF2` / `python-docx`) and categorized skill detection.
- **Company & Role Intelligence**: Pre-seeded database of 14+ tech companies (Zoho, TCS, Infosys, Wipro, Cognizant, HCL, Accenture, Amazon, Google, Microsoft, Flipkart, Swiggy, Razorpay, Freshworks) with required skills, job roles, salary ranges, and recruitment processes, plus custom company support.
- **AI Resume & ATS Analysis**: Evaluates resumes via Qwen LLM against general engineering standards or specific company/job requirements across 9 metrics (ATS Score, Skill Match, Tech Match, Project Match, Career Readiness, Interview Readiness, Grammar, Formatting, Overall Score) with strengths, weaknesses, missing skills, and actionable suggestions.
- **AI Resume Optimizer & Resume Builder**: Rewrites and tailors resume content for a target company and role, tracks matched/missing ATS keywords, and exports formatted **PDF** and **DOCX** resumes across selectable templates.
- **Personalized Learning Roadmap**: Generates multi-week skill-gap roadmaps prioritized by criticality (`Critical`, `High`, `Medium`, `Low`) with learning resources, documentation links, project ideas, and progress tracking.
- **AI Mock Interview Prep**: Generates company- and role-specific technical/HR interview questions, supports interactive practice sessions, and tracks average scores and readiness.
- **Career Reports & Analytics**: Interactive dashboard powered by **Chart.js** and downloadable **ReportLab PDF** career, ATS, learning, and placement reports.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python `3.12.10`, Flask `3.0.3`, Modular Blueprints (`12` blueprints), Gunicorn `23.0.0` |
| **Security & Forms** | `flask-bcrypt` `1.0.1`, `flask-login` `0.6.3`, `flask-wtf` `1.2.1`, `WTForms` `3.1.2`, `email-validator` `2.1.1` |
| **AI / LLM** | `huggingface_hub` (`>=0.21.0`) `InferenceClient` with `Qwen/Qwen2.5-7B-Instruct` (Together AI / HF Inference), deterministic fallback engine |
| **Database** | MySQL / TiDB Serverless (`mysql-connector-python` `8.4.0`, `certifi` SSL/TLS verification) |
| **Document Parsing** | `pdfplumber` (two-column layout aware), `pypdf` / `PyPDF2` `3.0.1`, `python-docx` `1.1.2` |
| **Document Generation** | `reportlab` `4.2.0` (PDF reports & resumes), `python-docx` `1.1.2` (DOCX export), `Pillow` `10.3.0` |
| **Cloud & File Storage** | `cloudinary` (`>=1.36.0`) with private signed URLs for resumes/reports + local filesystem fallback |
| **Frontend** | Jinja2 Templates, Bootstrap `5.3.2`, Bootstrap Icons `1.11.3`, Chart.js `4.4.4`, Custom CSS & Vanilla JS |
| **Deployment** | Vercel Serverless (`api/index.py`, `vercel.json`, `ProxyFix`) & Render/Heroku (`Procfile`) |

---

## System Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer (Browser)"]
        UI["Jinja2 + Bootstrap 5.3 + Custom CSS"]
        Charts["Chart.js 4.4 Analytics"]
        JS["Vanilla JS (Resume Templates & Question Bank)"]
    end

    subgraph Edge["WSGI / Serverless Entry"]
        Vercel["Vercel Serverless (api/index.py)\nProxyFix + VercelPathFixMiddleware"]
        Gunicorn["Gunicorn WSGI (Procfile)\napp:app"]
    end

    subgraph App["Flask Application (app.py)"]
        direction TB
        BP["12 Blueprints\nauth · dashboard · profile · resumes\ncompany · analysis · optimize · resume_builder\nroadmap · interview · reports · settings"]
        Models["Data Models (models/*)"]
        Services["Service Layer (services/*)"]
        BP --> Models
        BP --> Services
    end

    subgraph ServicesDetail["Core Services"]
        Qwen["qwen_service.py\nCentralized HF InferenceClient + Retry"]
        AI["ai_service.py\nAnalysis, Roadmap, Interview, Company AI + Fallbacks"]
        Parser["resume_parser.py\npdfplumber / PyPDF2 / python-docx"]
        Builder["resume_generation_service.py\nTailored JSON + PDF/DOCX Render"]
        PDF["pdf_service.py\nReportLab Career Reports"]
        Storage["storage_service.py\nCloudinary Signed URLs / Local Fallback"]
        AI --> Qwen
        Builder --> Qwen
    end

    subgraph External["External Services & Persistence"]
        DB[("MySQL / TiDB Serverless\n21 Tables (SSL via certifi)")]
        HF["Hugging Face / Together AI\nQwen/Qwen2.5-7B-Instruct"]
        Cloud[("Cloudinary\nPrivate Raw & Public Media")]
    end

    Client -->|HTTPS| Edge
    Edge --> App
    Models -->|mysql-connector-python| DB
    Qwen -->|API + Token| HF
    Storage -->|Upload / Signed Download| Cloud
```

---

## Project Workflow

```mermaid
flowchart LR
    A["1. Register / Login\n(Bcrypt + Session)"] --> B["2. Build Profile\n(Skills, Education, Projects)"]
    B --> C["3. Upload Resume\n(PDF/DOCX -> Cloudinary/Local)"]
    C --> D["4. Parse & Extract\n(Text + Categorized Skills)"]
    D --> E["5. Select Target\n(Company + Job Role / JD)"]
    E --> F["6. AI ATS Analysis\n(9 Scores + Skill Gaps)"]
    F --> G["7. Optimize & Build\n(AI Rewrite + PDF/DOCX Export)"]
    F --> H["8. Learning Roadmap\n(Prioritized Skill Plan)"]
    F --> I["9. Mock Interview\n(Company Q&A + Scoring)"]
    G & H & I --> J["10. Dashboard & Reports\n(Chart.js + ReportLab PDF)"]
```

### Step-by-Step Pipeline

1. **Authentication & Onboarding**: Users register or log in via `/auth` (`routes/auth.py`). Passwords are hashed with `flask-bcrypt`, and a default `student_profiles` and `settings` record is initialized.
2. **Profile & Portfolio Aggregation**: Users populate education, skills, projects, certifications, and experience in `/profile`. Profile completion percentage is dynamically calculated.
3. **Resume Ingestion & Storage**: Uploaded PDF/DOCX files are validated (`MAX_CONTENT_LENGTH = 5 MB`) and stored privately in Cloudinary (or `uploads/resumes/<user_id>/` locally). `resume_parser.py` extracts clean text and matches skills against a multi-category taxonomy.
4. **Target Company & Role Mapping**: Users pick from pre-seeded companies or enter a custom company/job description in `/company` or `/analysis`.
5. **AI Analysis (`ai_service.py` -> `qwen_service.py`)**: Extracted resume text and target requirements are sent to `Qwen/Qwen2.5-7B-Instruct` with a strict JSON schema. If the LLM is unavailable or times out, deterministic fallback logic ensures uninterrupted operation.
6. **Resume Optimization & Builder**: `/optimize` and `/resume-builder` generate ATS-tailored JSON resumes (`generated_resumes` / `optimized_resumes`) and render downloadable PDF (`reportlab`) or DOCX (`python-docx`) files.
7. **Roadmap & Interview Prep**: Missing skills feed into `/roadmap` (`learning_roadmaps`, `roadmap_items`) while target company/role context powers `/interview` (`interview_sessions`, `interview_questions`).
8. **Reporting & Analytics**: `/dashboard` aggregates readiness metrics with Chart.js, and `/reports` compiles downloadable PDF summaries stored via `storage_service.py`.

---

## Project Structure

```text
AI Career Intelligence Platform/
├── api/
│   └── index.py                     # Vercel WSGI entrypoint + ProxyFix & path middleware
├── database/
│   ├── db.py                        # MySQL/TiDB connection pool, SSL setup, query helpers
│   └── schema.sql                   # Full database DDL + seeded companies, skills & jobs
├── models/                          # Data access models (user, profile, resume, company, etc.)
├── routes/                          # 12 Flask Blueprints (auth, dashboard, analysis, builder, etc.)
├── services/
│   ├── qwen_service.py              # Centralized Hugging Face / Together AI Qwen client
│   ├── ai_service.py                # AI business logic + deterministic fallbacks
│   ├── resume_parser.py             # PDF/DOCX text & skill extraction
│   ├── resume_generation_service.py # AI resume builder + PDF/DOCX rendering
│   ├── pdf_service.py               # ReportLab career report generator
│   └── storage_service.py           # Cloudinary private/public storage + local fallback
├── static/
│   ├── css/                         # style.css, components.css, animations.css, mobile.css
│   └── js/                          # main.js, question_bank.js, resume_templates.js, templates.js
├── templates/                       # Jinja2 HTML views + errors/404.html & 500.html
├── utils/                           # Decorators (@login_required) and file/format helpers
├── app.py                           # Flask app factory (create_app) & Jinja filters
├── config.py                        # Environment-driven Development & Production configs
├── Procfile                         # Gunicorn process file
├── requirements.txt                 # Python dependencies
├── runtime.txt                      # Python 3.12.10 runtime specification
├── vercel.json                      # Vercel serverless routing & 300s maxDuration config
└── .env.example                     # Sample environment variables template
```

---

## Database Schema

Initialized via [`database/schema.sql`](database/schema.sql), the MySQL/TiDB schema includes **21 tables**:

- **Identity & Profile**: `users`, `student_profiles`, `education`, `skills`, `projects`, `certifications`, `experience`, `settings`, `activity_logs`
- **Resumes & Builders**: `resumes`, `optimized_resumes`, `generated_resumes`
- **Company Intelligence**: `companies`, `company_skills`, `company_jobs`
- **AI Career Modules**: `resume_analysis`, `learning_roadmaps`, `roadmap_items`, `interview_sessions`, `interview_questions`, `reports`

---

## Environment Configuration

Copy `.env.example` to `.env` and configure the required variables:

```env
SECRET_KEY=your-super-secret-key-change-this-in-production

# MySQL / TiDB Serverless
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=ai_career_platform
DB_SSL_CA=

# Cloudinary (Required for persistent storage on Vercel)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Hugging Face / Qwen AI
HF_TOKEN=hf_your_token_here
HF_MODEL=Qwen/Qwen2.5-7B-Instruct
HF_PROVIDER=together
QWEN_TOKEN=hf_your_token_here
QWEN_MODEL=Qwen/Qwen2.5-7B-Instruct
QWEN_PROVIDER=together
QWEN_TIMEOUT=90

# Flask Environment
FLASK_CONFIG=development
```

---

## Local Development Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Deivanai-4/ai-resume-optimizer.git
   cd ai-resume-optimizer
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the MySQL database**
   - Ensure MySQL is running locally (or configure TiDB Serverless credentials in `.env`).
   - Run `database/schema.sql` against your MySQL instance to create the tables and seed company data.

5. **Configure `.env`**
   ```bash
   cp .env.example .env
   ```
   Fill in `SECRET_KEY`, database credentials, `HF_TOKEN`/`QWEN_TOKEN`, and optionally Cloudinary credentials.

6. **Run the application**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000` in your browser.

---

## Deployment

### Vercel (Serverless)
- Configured via [`vercel.json`](vercel.json) (routes all traffic to `api/index.py` with `maxDuration: 300`).
- Set `FLASK_CONFIG=production`, `SECRET_KEY`, TiDB/MySQL credentials, `QWEN_TOKEN`/`HF_TOKEN`, and `CLOUDINARY_*` environment variables in the Vercel dashboard.
- Serverless file operations automatically use `/tmp` for transient processing and Cloudinary for persistent storage.

### Gunicorn (Render / Railway / VPS)
- Uses [`Procfile`](Procfile): `web: gunicorn app:app`
- Runtime specified in [`runtime.txt`](runtime.txt): `python-3.12.10`

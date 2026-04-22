# AI Alchemists
## NextRole Reproducibility and Usage Guide

### 1. Project Overview
NextRole is an AI-powered career operations app designed for internship and early-career job seekers. The system combines job-fit analysis, resume selection, tailored application material generation, and application pipeline tracking in one Streamlit application.

The goal of the project is to reduce the friction of job search execution. Instead of forcing a user to manage resumes, job descriptions, generated materials, spreadsheets, and follow-up dates across several tools, NextRole centralizes those actions into a single workflow.

### 2. Core Features
- Secure login, signup, password change, and account deletion
- Job fit scoring against a pasted job description or job URL
- Resume version recommendation and resume library
- AI-generated application materials including role summary, resume bullets, cover letter paragraph, networking message, and interview talking points
- Pipeline tracker for applications, statuses, fit scores, follow-up dates, resume usage, and notes
- Dashboard visuals for pipeline funnel, weekly momentum, fit score outcomes, resume performance, and follow-up workload
- CSV and Excel export, CSV import, de-duplication, inline editing, and admin read-only overview

### 3. Reproducibility Instructions
#### Environment and dependencies
The project runs in Python with Streamlit and Postgres-compatible storage. The main dependencies are listed in `requirements.txt`, including `streamlit`, `openai`, `psycopg2-binary`, `pandas`, `altair`, `pypdf`, `python-docx`, and `beautifulsoup4`.

#### Local setup
Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### Required configuration
Create a local `.env` file or configure equivalent Streamlit secrets. The minimum secrets needed are:

```bash
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-4o-mini
DATABASE_URL=postgresql://...
```

Optional Streamlit secrets:

```toml
admin_users = ["your_username"]
DATABASE_URL = "postgresql://..."
```

#### Database expectations
NextRole uses Postgres-compatible storage. In our implementation, Neon/Postgres is used for:
- `users`
- `applications`
- `resumes`

The application handles table creation and safe schema migration during launch.

#### Run command
Start the app locally with:

```bash
streamlit run app.py
```

#### Verification commands
To verify reproducibility and code health:

```bash
venv/bin/python -m py_compile app.py agent.py auth.py autofill.py db.py db_store.py tools.py
venv/bin/python -m unittest discover -s tests
```

### 4. Deployment Notes
The app can be deployed to Streamlit Cloud or another Python hosting environment. For deployment:
- use a Postgres-compatible database such as Neon
- store secrets in deployment settings rather than in the repo
- configure `DATABASE_URL` and `OPENAI_API_KEY`

The current project is already deployed and can be accessed at:
`https://nextrole.streamlit.app/`

### 5. Usage Guide
#### Step 1: Sign in
Create an account or log in through the sidebar. Each user has private tracker and resume-library data.

#### Step 2: Upload or select a resume
In the Job Agent tab, upload a resume as PDF or TXT, or load a saved resume version from the resume library. The system stores extracted text and the original file for future reuse.

#### Step 3: Analyze a job
Paste a job description or provide a job posting URL. The app analyzes fit, identifies matched and missing skills, and recommends the best resume version when multiple resume versions are saved.

#### Step 4: Generate application materials
Once the job and resume are loaded, the app generates:
- role summary
- must-have and nice-to-have skills
- gap check
- tailored resume bullet suggestions
- a short cover letter paragraph
- a networking message
- interview talking points

These outputs should be reviewed by the user before submission.

#### Step 5: Manage the application pipeline
The Pipeline Tracker is used for jobs and next actions. Users can store company, role, status, fit score, follow-up date, resume used, and notes. The tracker includes filters, metrics, charts, CSV export, Excel export, and import support.

### 6. Responsible Usage Notes
- AI outputs should always be reviewed before submitting externally
- fit scores are decision-support signals, not final judgments
- generated resume bullets should be checked against the user's real experience
- API secrets and database credentials must never be committed to version control

### 7. Submission Summary
This project is reproducible because the repository contains the full Streamlit app, dependency list, database initialization logic, tests, and documented environment configuration. It is usable because the application supports the core workflow of identifying roles, selecting resumes, generating job materials, and tracking applications in one place.

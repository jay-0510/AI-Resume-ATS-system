# AI Resume Screener

An AI-assisted resume review app that helps job seekers understand how their resume may perform in applicant tracking systems (ATS). It provides an overall score, component-level feedback, evidence checks for listed skills, and—optionally—a comparison with a job description.

> **Note:** The score is an informational guide, not a hiring decision or a guarantee of ATS performance. Review all suggestions and keep resume claims accurate.

## What it does

- Accepts resume uploads in PDF or DOCX format (up to 5 MB).
- Extracts resume text and uses an LLM to structure sections such as skills, experience, education, projects, and keywords.
- Scores formatting, keywords, content, skills evidence, and ATS compatibility.
- Optionally compares the resume with pasted job-description text or a `.txt` job-description file.
- Shows matched/missing terms, a skills gap, strengths, and improvement feedback.
- Provides signed-in users with saved analysis history and downloadable PDF reports.
- Includes a resources page with general ATS resume tips.

## Application flow

1. A user signs in and uploads a resume from the Streamlit interface.
2. The FastAPI service validates the file (type and size) and extracts selectable text. PDF extraction tries `pdfplumber`, then falls back to `PyPDF2`; DOCX extraction uses `python-docx`.
3. Groq's Llama model turns the extracted text into structured resume data.
4. The analysis pipeline checks section structure, terms, quantified achievements, and whether listed skills are supported in projects or work experience. Sentence-transformer embeddings and spaCy NLP support semantic comparisons.
5. If a job description was supplied, the app parses it and combines keyword overlap with semantic similarity to estimate a match.
6. The UI presents the result and can request a generated PDF report. When Supabase is configured, the analysis is saved to the signed-in user's history.

## Technology

| Area | Tools |
| --- | --- |
| UI | Streamlit |
| API | FastAPI, Uvicorn, Pydantic |
| Resume parsing | pdfplumber, PyPDF2, python-docx |
| AI and language processing | Groq (Llama 3.3 70B Versatile), spaCy, Sentence Transformers, RapidFuzz |
| Authentication and history | Supabase Auth and Supabase REST/Postgres |
| PDF report output | Jinja2, WeasyPrint |
| Exploration and data preparation | Jupyter notebooks, pandas/ML workflow |

## Repository layout

```text
.
├── backend/                 # FastAPI endpoints, analysis services, auth and data access
├── frontend/                # Streamlit pages, components and API clients
├── jupyter notebooks/       # EDA, data preparation and embedding experiments
├── output/                  # Project diagrams and screenshots
├── requirements.txt
├── README.md
├── Project Explanation.md
└── Interview prep.md
```

The notebooks and datasets are experimentation/supporting material; the running app's scoring pipeline is implemented in `backend/services/`.

## Setup

### Requirements

- Python 3.10+ recommended
- A Groq API key
- Supabase project credentials for sign-in and history
- System libraries required by WeasyPrint on your operating system

### Install

```bash
git clone <your-repository-url>
cd AI-Resume-Screener
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_md
```

The backend attempts `en_core_web_sm` as a fallback if the medium spaCy model is unavailable.

On Debian/Ubuntu, WeasyPrint may need:

```bash
sudo apt install -y libcairo2 libpango-1.0-0 libpangoft2-1.0-0 libffi-dev
```

See the [WeasyPrint installation guide](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation) for platform-specific prerequisites.

### Configure environment

Create a `.env` file in the repository root. Never commit real credentials.

```dotenv
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_KEY=your_server_side_supabase_key
SUPABASE_JWT_SECRET=your_supabase_jwt_secret
# Optional; defaults to all-MiniLM-L6-v2
SENTENCE_TRANSFORMER_MODEL=all-MiniLM-L6-v2
```

`SUPABASE_ANON_KEY` is used by the frontend auth client. `SUPABASE_KEY` is used by the backend for database REST operations; treat it as a secret. The backend verifies Supabase tokens using the configured JWT secret or the project's JWKS endpoint. Configure the `analyses` table and Supabase Auth providers/redirect URLs in Supabase before using account features.

## Run locally

Start the API from the repository root:

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

In a second terminal, start the Streamlit app:

```bash
streamlit run frontend/streamlit_app.py
```

Open the URL printed by Streamlit. FastAPI docs are available at `http://localhost:8000/docs`. The frontend API client defaults to `http://localhost:8000`.

## API overview

All application endpoints are under `/api/v1`. Analysis, history, and report endpoints require a valid Supabase bearer token.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/analyze-resume` | Upload a resume; optional `job_description` form field |
| `GET` | `/health` | Check API and model readiness |
| `GET` | `/history` | List the signed-in user's saved analyses |
| `DELETE` | `/history/{analysis_id}` | Delete a user's analysis |
| `POST` | `/generate-pdf` | Generate a PDF from analysis data |
| `GET` | `/history/{analysis_id}/pdf` | Download a saved analysis as PDF |

## Limitations

- PDF files must contain selectable text; scanned/image-only PDFs are not OCR-processed.
- The resume parser accepts PDF and DOCX. Although the upload widget/API advertises legacy `.doc`, the parser does not support it; convert it to PDF or DOCX first.
- Job-description uploads are `.txt` only; PDF/DOCX job descriptions should be pasted as text.
- Grammar and location checks currently receive default results in the main analysis pipeline, so they should not be treated as complete automated proofreading/privacy audits.
- LLM output and similarity-based matching can be imperfect. Verify extracted details and recommendations yourself.
- Resume text is sent to the configured Groq service for parsing. Avoid uploading information you are not comfortable processing through that provider.
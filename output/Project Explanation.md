# Project Explanation

## What is this project?

AI Resume Screener is a web app that helps a job seeker review a resume before applying. It gives a score and explains what looks strong, what may be missing, and—when a job description is provided—how closely the resume appears to match that role.

It is a guidance tool, not a hiring system. Its score cannot promise that a company’s ATS will accept a resume.

## The journey from upload to result

### 1. The user opens the app and signs in

The user interface is built with Streamlit. It has a home page, an ATS Scorer, analysis history, and a resources page. Users can sign in with email/password or Google through Supabase.

### 2. The user chooses an analysis

There are two options:

- **General ATS Score:** review the resume on its own.
- **Job Description Comparison:** review the resume against a particular role.

For the second option, the user can paste the job description or upload a plain `.txt` file.

### 3. The user uploads a resume

The app accepts PDF and DOCX resumes up to 5 MB. The backend checks the actual file type and size before reading it. A PDF should contain selectable text; scanned image-only PDFs are not read because the project does not include OCR. Legacy `.doc` files are not supported by the parser, so they should be converted to PDF or DOCX.

### 4. The app turns the file into text

For a PDF, the backend first tries `pdfplumber` and can fall back to `PyPDF2`. For DOCX, it reads paragraphs and tables with `python-docx`. It also attempts to retain web links found in the document.

The result is plain text that the analysis steps can work with.

### 5. AI organizes the resume information

The app sends the extracted text to Groq's Llama model. The model is asked to identify information such as:

- Contact details and professional summary
- Skills, keywords, and action words
- Work experience and approximate duration
- Education, certifications, and projects

The response is returned in a structured format so the rest of the application can review it. AI extraction can make mistakes, so users should check important details.

### 6. The app reviews the resume

The analysis looks at several areas:

- **Formatting and structure:** whether familiar sections and useful bullet points are present.
- **Keywords:** whether the resume contains a reasonable range of skills and terms.
- **Content:** whether action words and measurable achievements appear.
- **Skill evidence:** whether a listed skill is also supported by a project or work experience description.
- **ATS compatibility:** signals such as overly complicated characters, section content, and location details.

These checks are combined into a score out of 100, with separate component scores and written feedback. The score is a project-defined estimate, not a score from a specific employer’s ATS. Some checks, including grammar and location results in the current pipeline, use defaults rather than a complete automated review.

### 7. Optional job-description comparison

When the user provides a job description, the AI extracts its requirements and important terms. The app then:

1. Compares resume and job-description keywords, allowing close spellings/phrasing.
2. Measures how similar the overall resume and job-description text are in meaning.
3. Lists matched terms, potentially missing terms, and possible skill gaps.

The displayed match estimate combines keyword overlap (60%) and semantic similarity (40%). This helps explain alignment, but it does not establish that the candidate is qualified or guarantee an interview.

### 8. The user views and saves results

The Streamlit dashboard shows the overall and component scores, strengths, issues, and suggestions. The user can download a PDF report or a plain-text summary.

When Supabase is configured and the user is signed in, the app saves the analysis against that account. The History page lets the user revisit and delete saved entries, and the backend can produce a PDF for a saved result.

## What each main folder is for

### `backend/`

The FastAPI service accepts uploads, extracts text, runs the analysis, verifies signed-in users, stores/retrieves history through Supabase, and generates PDF reports. Its `services/` directory contains the parser, scoring, matching, and feedback logic.

### `frontend/`

The Streamlit app provides the screens users interact with. It handles sign-in UI, resume/JD input, calls the backend, displays the dashboard, and offers downloads.

### `jupyter notebooks/`

These notebooks document data exploration and preparation and embedding experiments using the included resume-related datasets. They support the project’s ML exploration; they are distinct from the live API pipeline used when a user submits a resume.

### `output/`

Contains project diagrams and screenshots that illustrate the app and its flow.

## In one sentence

The user uploads a resume, the app extracts and organizes its text, checks structure and job relevance, and returns understandable feedback the user can act on.
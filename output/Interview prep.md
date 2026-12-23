# Interview Prep — AI Resume Screener

## A simple way to explain the project

> “I built an AI-assisted resume review app for job seekers. A user uploads a resume, and the app extracts its text, reviews areas such as structure, keywords, achievements, and evidence for skills, then gives a score with practical feedback. If the user also shares a job description, it compares the two and highlights matching and missing terms. Users can save results and download a report. The goal is to help people improve their resumes—not to make hiring decisions.”

## Explain the user journey

1. **Upload:** The user signs in and uploads a PDF or DOCX resume.
2. **Read:** The backend checks the file and extracts text. For PDFs it tries one parser and has a fallback.
3. **Understand:** An LLM organizes the text into sections such as skills, experience, education, and projects.
4. **Review:** The app checks resume structure, keywords, achievements, skill evidence, and ATS-related signals.
5. **Compare (optional):** If a job description is supplied, the app checks keyword overlap and similarity in meaning.
6. **Act:** The user sees a score, strengths, gaps, and suggestions, then can download a report or revisit saved results.

## Explain the architecture without jargon

- **Streamlit is the front desk:** it collects the resume and shows the results.
- **FastAPI is the service behind the desk:** it validates uploads and runs the analysis.
- **The AI model is an assistant:** it turns unstructured resume text into organized information.
- **NLP and similarity models are comparison tools:** they help identify terms and related meaning, including when wording is not identical.
- **Supabase is the account and history service:** it handles sign-in and stores users’ past analyses when configured.

## Why this approach?

### Why extract text first?

Resume files have different layouts and formats. Converting them to text gives the analysis one consistent input. Keeping file parsing separate from scoring also makes it easier to troubleshoot a bad upload.

### Why use an LLM to structure the resume?

Resumes do not follow one exact template. An LLM can identify likely sections even when headings or wording differ. The output is structured so the scoring code can review skills, projects, experience, and keywords separately. It still needs validation because an AI can misread details.

### Why combine exact/fuzzy keywords with semantic similarity?

Keyword matching is easy to explain and useful for ATS-style terms, but it can miss equivalent wording. Semantic similarity can recognize that two passages are related even when they do not use identical words. Combining both gives a broader, more useful comparison than relying on only one.

### Why check whether skills have evidence?

A skills list alone does not show how a person used a skill. The app looks for supporting references in project and experience descriptions so the feedback can encourage clearer evidence. This is a signal, not proof of expertise.

### Why use a web app with saved history?

The user can get feedback without running notebook code and can compare or revisit past analyses from an account. Separating the UI and API also keeps presentation and analysis responsibilities clearer.

## How to explain the score

> “The score is a project-defined estimate built from several components: formatting, keywords, content, skill validation, and ATS compatibility. It helps users see where to focus. It is not an official score from a company’s ATS, and it cannot predict whether a recruiter will shortlist someone.”

For a job description, the match estimate combines keyword overlap (60%) and semantic similarity (40%). This makes the comparison more informative, but it still should not be treated as a hiring decision.

## Honest limitations to mention

- Scanned/image-only PDFs are not processed because there is no OCR step.
- The parser supports PDF and DOCX; legacy `.doc` needs conversion.
- Job-description files can be uploaded as `.txt`; other formats should be pasted as text.
- AI extraction and similarity matching can make mistakes, so users should verify results.
- Grammar and location checks currently receive default values in the main pipeline, rather than a full proofreading or privacy scan.
- Resume parsing uses an external Groq service, so privacy and data handling should be considered.

Mentioning limitations shows that you understand where the tool is useful and where it must not overclaim.

## Example interview questions

### “What problem does it solve?”

Job seekers may not know whether a resume clearly presents relevant skills or aligns with a role. The app gives them structured feedback and concrete terms to review before applying.

### “How does the job match work?”

The job description is parsed into important terms and skills. The app uses fuzzy keyword matching to allow close wording and compares the overall texts with sentence embeddings. It combines those signals and reports matched terms and possible gaps.

### “Is the score objective?”

It is consistent according to the project’s scoring rules, but it is not universally objective. Different employers use different ATS systems, and the extraction/model can be imperfect. The score is a guide, with component scores intended to make it more understandable.

### “What would you improve next?”

Possible next steps include adding OCR for scanned resumes, creating automated tests for parsing and scoring, making grammar checks real rather than defaulted, improving file/error handling, and evaluating the scoring approach against a carefully reviewed dataset. I would also review privacy and retention policies before a production launch.

### “Why not use only an LLM?”

The project uses the LLM mainly to organize variable resume text. Explicit scoring rules make the component scores easier to explain, while embeddings and fuzzy matching support comparisons. A hybrid approach balances flexibility with transparent checks, though the result still needs evaluation.

## A concise closing

> “The main value is turning a resume into understandable, actionable feedback. The app combines structured rules with AI-assisted parsing and text comparison, while keeping the user—not the score—in control of the final resume.”

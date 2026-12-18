# ResumeLens AI - AI Resume Screening System (NLP)

Ranks resumes against a job description using TF-IDF similarity, skill matching
and experience extraction. Two modes: **companies** screen many candidates, and
**job seekers** check one resume against a job and get tips to improve it.
Built with Python, scikit-learn and Streamlit.

## Folder structure

```
resume_screener/
├── app.py                  # Entry point (streamlit run app.py)
├── requirements.txt        # Python dependencies
├── README.md               # This file
├── .streamlit/
│   └── config.toml         # Base theme (bright Skyline palette)
│
├── backend/                # All NLP + scoring logic (no UI code)
│   ├── config.py           # Skill dictionary and default weights
│   ├── parser.py           # Step 1: PDF/TXT  ->  text
│   ├── preprocessing.py    # Step 2: clean text
│   ├── extractor.py        # Step 3: skills + experience extraction
│   ├── scorer.py           # Step 4: TF-IDF, cosine similarity, ranking
│   ├── advisor.py          # Candidate mode: one resume -> score + tips
│   └── auth.py             # Accounts (SQLite, hashed passwords) + history
│
├── frontend/               # Streamlit interface
│   ├── theme.py            # Colors and custom CSS (Skyline: navy / sky blue / pink)
│   ├── components.py       # Reusable pieces: hero, metric cards, chips, user card
│   ├── auth_ui.py          # Login / sign-up page and session helpers
│   ├── dashboard.py        # Company and candidate dashboards + history page
│   └── ui.py               # App shell: login gate, menu, screening pages
│
├── data/                   # Sample files for demo and testing
│   ├── sample_job_description.txt
│   └── sample_resumes/     # strong, average and weak sample resumes
│
└── tests/
    └── test_backend.py     # Unit tests for the backend
```

## How scoring works

- **Text match:** TF-IDF cosine similarity between the job description and each resume.
- **Skill match:** share of the job's skills found in the resume. Aliases count
  (`sklearn` = `scikit-learn`, `ML` = `machine learning`). Add your own skills
  in the sidebar. If the job description names no known skill, skill weight is
  shared between the other two signals.
- **Experience:** the larger of explicit statements ("5+ years", "6 months") and
  total length of work date ranges ("Jan 2020 - Present", overlaps counted once).
  Phrases like "founded 15 years ago" and lines about education are ignored.
- Unreadable files (corrupt, password protected, scanned images) are skipped
  with a message; the other resumes are still scored.

This tool supports a human decision; it should not accept or reject candidates on its own.

## Data flow

`frontend/auth_ui.py` (login) -> `frontend/ui.py` -> `backend/parser.py` -> `backend/preprocessing.py`
-> `backend/extractor.py` -> `backend/scorer.py` -> results back to `frontend/ui.py`

## Run

```
pip install -r requirements.txt
streamlit run app.py
```

## Test

```
python -m pytest tests
```

## Accounts and dashboards

On first visit you see the login page. Choose **Candidate** or **Company**, then
log in or create an account. The role is fixed when the account is created, and
a login only works with the matching role.

- **Company dashboard:** screenings run, resumes screened, average and best score,
  score and volume charts, recent screenings. Pages: Dashboard, Screen candidates, History.
- **Candidate dashboard:** resume checks, best / latest / average match, score trend
  over time, recent checks. Pages: Dashboard, Check my resume, History.
- **History** (both roles): table, CSV download and a "delete my history" button.

### What is stored (data/app.db)

- Name, email, role, and a salted PBKDF2-SHA256 hash of the password (never the password).
- Per screening or check: a short job title, scores, resume count and time.
- Resume text and file names are **never** saved.

### Security notes

- Wrong passwords: 5 in a row lock that email for 60 seconds (shared across browser tabs).
- Names and file names are HTML-escaped before display.
- Logging in lasts for the browser tab; refreshing the page logs you out.
- Not included yet: password reset, email verification, "remember me". For a real
  deployment serve the app over HTTPS and consider a hosted login provider.
- Delete `data/app.db` to wipe all accounts. It is listed in `.gitignore`.

## Demo

Paste `data/sample_job_description.txt` into the job description box and upload
the three files from `data/sample_resumes/`.

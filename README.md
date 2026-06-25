# AI Resume & Portfolio Builder

Generate tailored, ATS-aware resumes, cover letters, and portfolio ZIPs from your profile. Built with Streamlit and Groq (Llama 3.1).

## Features
- ATS keyword extraction from job descriptions
- Generative summaries, STAR-format bullets, and cover letters
- Multiple resume templates (Modern, Classic, Professional)
- Export to PDF, DOCX, and portfolio ZIP
- Stateless: download JSON profiles and re-upload later

## Project Structure
```
AI-Resume-Portfolio-Builder/
├── app.py                    # Main Streamlit app
├── requirements.txt
├── README.md
├── .streamlit/
│   └── secrets.toml          # API keys go here (never push to GitHub)
├── utils/
│   ├── ats.py                # ATS keyword extraction & scoring
│   ├── llm.py                # Groq LLM calls (Llama 3.1)
│   ├── generate_docx.py      # Word document export
│   ├── generate_pdf.py       # PDF export via WeasyPrint
│   └── portfolio.py          # Portfolio ZIP generator
└── templates/
    ├── resume_modern.html
    ├── resume_classic.html
    ├── resume_professional.html
    └── protfolio_index.html
```

## Setup
1. Get a free Groq API key from https://console.groq.com
2. Add it to `.streamlit/secrets.toml`:
```toml
GROQ_API_KEY = "gsk_your_key_here"
HF_TOKEN = "hf_your_token_here"
```
## Setup Instructions for users

To run this project locally, you will need to provide your own Groq API Key:

1. Clone or download this repository.
2. Create a folder named `.streamlit` in the root directory.
3. Inside `.streamlit/`, create a file named `secrets.toml`.
4. Add your Groq API key to the file exactly like this:
   ```toml
   GROQ_API_KEY = "gsk_your_private_api_key_here"
## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Tech Stack
- **Streamlit** — web interface
- **Groq API** — AI text generation (Llama 3.1 8B)
- **Jinja2** — resume HTML templating
- **python-docx** — Word document export
- **WeasyPrint** — PDF export
- **requests** — API calls

# AI Resume & Job Matcher

## 🚀 Overview
A web application that analyzes a resume against a job description using a **local Large Language Model (LLM)** via **Ollama** and provides a fit score, strengths, and improvement suggestions.

## 🧠 Key Features
- Resume vs Job Description semantic matching
- Fit score (0–100%)
- Strengths identification
- Missing skills & improvement suggestions
- Fully local LLM (privacy-friendly, no cloud APIs)

## 🛠️ Tech Stack
- Python
- Streamlit
- Ollama (local LLM)
- PyMuPDF (PDF parsing)

## ⚙️ How It Works
1. User uploads resume (PDF) and job description
2. Text is extracted and cleaned
3. LLM analyzes semantic alignment
4. App returns fit score and actionable feedback

## ▶️ Setup Instructions
```bash
pip install -r requirements.txt
ollama pull gpt-oss
python -m streamlit run app.py

# AI Resume & Job Matcher

An AI-powered web application that analyzes resumes against job descriptions, calculates resume match and ATS scores, identifies skill gaps, and provides personalized recommendations to improve job readiness.

[Live Demo](https://ai-resume-job-matcher-one.vercel.app/)

[GitHub Repository](https://github.com/Likhitha1512/AI-Resume-Job-Matcher)

## Features

- Resume upload with PDF and DOCX support
- Automatic resume text extraction
- AI-powered resume and job-description matching
- Match score calculation
- Matched and missing skill identification
- Resume strengths and weaknesses analysis
- Personalized resume improvement suggestions
- ATS compatibility score
- ATS keyword analysis
- Resume analysis history
- Job recommendations
- Skill gap roadmap
- User profile management
- Responsive web interface
- Cloud-based resume storage

## How It Works

1. Upload your resume.
2. Enter the target job description.
3. The backend extracts text from the resume.
4. Gemini AI compares the resume with the job description.
5. The application generates a match score and identifies matched and missing skills.
6. The ATS checker evaluates keyword and job-specific compatibility.
7. The application provides recommendations to improve the resume.
8. Analysis results are stored so they can be accessed later.

## Tech Stack

### Frontend

- React.js
- Vite
- JavaScript
- React Router
- CSS

### Backend

- Python
- Django
- Django REST Framework

### AI

- Google Gemini API

### Database

- PostgreSQL
- Neon

### Cloud & Deployment

- Vercel
- Vercel Blob

### Resume Processing

- PyMuPDF
- python-docx

## Project Architecture

```text
User
  |
  v
React Frontend
  |
  | REST API
  v
Django REST Backend
  |
  +----> Resume Text Extraction
  |
  +----> Gemini AI
  |         |
  |         +----> Match Analysis
  |         +----> Skill Gaps
  |         +----> ATS Analysis
  |
  +----> Neon PostgreSQL
  |
  +----> Vercel Blob
             |
             +----> Resume Storage
```

## Main Modules

### Resume Analysis

Compares the uploaded resume with the target job description and generates:

- Match score
- Matched skills
- Missing skills
- Strengths
- Weaknesses
- Improvement suggestions

### ATS Checker

Evaluates the resume for:

- Relevant keywords
- Technical skills
- Job-specific requirements
- Resume-job alignment
- Missing keywords
- ATS improvement recommendations

### Job Recommendations

Provides job-related recommendations based on the user's target role and resume information.

### Skill Gap Roadmap

Highlights missing skills and provides a structured direction for improving the candidate's technical profile.

### Analysis History

Stores previous resume analyses so users can review their earlier results.

## Deployment

The application is deployed using Vercel.

Frontend and backend are connected through the application's API routes, while:

- Neon PostgreSQL is used for persistent database storage.
- Vercel Blob is used for resume file storage.
- Gemini API powers AI-based resume analysis.

## Environment Variables

The application uses environment variables for sensitive configuration such as:

```text
DATABASE_URL
GEMINI_API_KEY
BLOB_STORE_ID
BLOB_READ_WRITE_TOKEN
```

Sensitive credentials are not stored in the source code.

## Future Improvements

- Authentication with user-specific resume history
- More advanced job recommendation matching
- Resume section-level scoring
- Resume improvement suggestions with AI-generated examples
- Job portal API integration
- Skill learning resource recommendations
- Resume version comparison
- More detailed ATS visualizations

## Author

**Pericherla Likhitha**

B.Tech Computer Science and Engineering  
Vignan's Institute of Information Technology

## Project Links

- Live Demo: https://ai-resume-job-matcher-one.vercel.app/
- GitHub: https://github.com/Likhitha1512/AI-Resume-Job-Matcher

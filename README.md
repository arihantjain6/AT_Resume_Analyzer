<div align="center">

# 📄 AI Resume Analyzer

**Upload a resume, get instant AI-powered feedback, and land more interviews.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://ai-resume-analyzer-nine-fawn.vercel.app)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white)

[Live Demo](https://ai-resume-analyzer-nine-fawn.vercel.app) · [Report a Bug](https://github.com/arihantjain6/AI_Resume_Analyzer/issues) · [Request a Feature](https://github.com/arihantjain6/AI_Resume_Analyzer/issues)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [How It Works](#how-it-works)
5. [Project Structure](#project-structure)
6. [Getting Started](#getting-started)
7. [Environment Variables](#environment-variables)
8. [API Reference](#api-reference)
9. [Available Scripts](#available-scripts)
10. [Deployment](#deployment)
11. [Privacy](#privacy)
12. [Troubleshooting](#troubleshooting)
13. [Roadmap](#roadmap)
14. [Contributing](#contributing)
15. [Author](#author)

---

## Overview

Most resumes are rejected in seconds, often by applicant tracking systems (ATS) before a human ever reads them. **AI Resume Analyzer** gives job seekers the kind of feedback a recruiter or career coach would: what is working, what is missing, and exactly how to improve it.

Users upload their resume, the backend extracts and sends the content to an AI model, and the frontend presents a clear, structured report.

## Features

- **Resume upload:** drag-and-drop or file picker
- **AI analysis:** an LLM reviews the resume and returns structured feedback
- **Actionable suggestions:** concrete rewrites and improvements, not generic advice
- **Strengths and weaknesses:** what to keep and what to fix
- **Skills review:** highlights detected skills and gaps
- **Clean, responsive UI** that works on desktop and mobile
- **Single deployable app:** the Node backend serves both the API and the built React frontend

> Update this list with your exact features, for example ATS score, job-description matching, keyword analysis or PDF and DOCX support.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React (JavaScript), built into static assets |
| Backend | Node.js (Express-style server) |
| AI | LLM API, configured through environment variables |
| Tooling | npm workspaces-style scripts, ESLint |
| Hosting | Vercel |

## How It Works

```mermaid
flowchart LR
    A[User uploads resume] --> B[React frontend]
    B -->|multipart request| C[Node.js backend]
    C --> D[Extract text from file]
    D --> E[Build prompt]
    E --> F[LLM API]
    F --> G[Structured feedback JSON]
    G --> C
    C --> B
    B --> H[Report with scores and suggestions]
```

1. The user uploads a resume in the browser.
2. The backend receives the file and extracts plain text.
3. The text is combined with a carefully designed prompt and sent to the AI model.
4. The model returns structured feedback.
5. The frontend renders it as a readable report.

## Project Structure

```
AI_Resume_Analyzer/
├── Backend/             # Node.js server, routes and AI integration
├── Frontend/            # React application (built during install)
├── .agents/skills/      # Agent skills used during development (frontend-design)
├── skills-lock.json     # Skill version lock file
└── package.json         # Root scripts that orchestrate both apps
```

The root `package.json` runs `npm install` in both folders and builds the frontend automatically:

```json
{
  "postinstall": "npm --prefix Backend install && npm --prefix Frontend install && npm --prefix Frontend run build",
  "start": "npm --prefix Backend start",
  "dev": "npm --prefix Backend run dev",
  "lint": "npm --prefix Frontend run lint"
}
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- An API key for your AI provider

### Installation

```bash
git clone https://github.com/arihantjain6/AI_Resume_Analyzer.git
cd AI_Resume_Analyzer
npm install
```

This installs both apps and builds the frontend.

### Configure

Create `Backend/.env` (see [Environment Variables](#environment-variables)).

### Run

```bash
# Development (backend with auto-reload)
npm run dev

# Production (API and built frontend from one server)
npm start
```

Open the URL printed in the terminal, for example `http://localhost:5000`.

### Working on the frontend

```bash
cd Frontend
npm run dev      # Vite or CRA dev server with hot reload
```

## Environment Variables

Create `Backend/.env`:

```env
PORT=5000
NODE_ENV=development
AI_API_KEY=your_api_key_here
AI_MODEL=your_model_name
MAX_FILE_SIZE_MB=5
```

> Rename these to match your backend code, for example `OPENAI_API_KEY`, `GEMINI_API_KEY` or `ANTHROPIC_API_KEY`. Never commit `.env`.

## API Reference

> Replace with your real routes.

### `POST /api/analyze`

Analyzes an uploaded resume.

**Request:** `multipart/form-data`

| Field | Type | Description |
| --- | --- | --- |
| `resume` | File | PDF or DOCX resume |
| `jobDescription` | string (optional) | Target role, for tailored feedback |

**Response:** `200 OK`

```json
{
  "score": 78,
  "summary": "Strong technical experience, but impact is not quantified.",
  "strengths": ["Clear project descriptions", "Relevant tech stack"],
  "weaknesses": ["No measurable results", "Missing summary section"],
  "suggestions": ["Add metrics to each bullet", "Include a 2-line professional summary"],
  "skills": { "found": ["React", "Node.js"], "missing": ["Docker"] }
}
```

**Errors**

| Status | Meaning |
| --- | --- |
| `400` | No file or unsupported file type |
| `413` | File too large |
| `500` | AI provider or server error |

## Available Scripts

| Command | Description |
| --- | --- |
| `npm install` | Install Backend and Frontend and build the Frontend |
| `npm start` | Start the production server |
| `npm run dev` | Start the backend in development mode |
| `npm run lint` | Lint the Frontend |

## Deployment

**Vercel**

1. Import the repository at [vercel.com/new](https://vercel.com/new).
2. Add the environment variables from `Backend/.env`.
3. Deploy. The `postinstall` script builds the frontend automatically.

**Any Node host (Render, Railway, Fly.io)**

- Build command: `npm install`
- Start command: `npm start`
- Add environment variables in the dashboard.

## Privacy

Resumes contain personal information. Recommended practices:

- Process files in memory and avoid storing them on disk
- Do not log resume contents
- Tell users clearly that their text is sent to a third-party AI provider
- Add a data-retention policy if you ever persist results

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Blank page after `npm start` | Make sure the Frontend build finished (`Frontend/dist` or `Frontend/build` exists) |
| `401` or `403` from the AI provider | Check `AI_API_KEY` and that the key has quota |
| Upload fails for large files | Increase `MAX_FILE_SIZE_MB` and the server body limit |
| Text extraction returns empty | The PDF is likely scanned. Add an OCR step |

## Roadmap

- [ ] Job-description matching with a fit score
- [ ] ATS keyword check
- [ ] Downloadable PDF report
- [ ] Improved resume rewrite suggestions
- [ ] User accounts and analysis history
- [ ] Multiple resume templates

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit and push your changes
4. Open a Pull Request

## Author

**Arihant Jain**, [@arihantjain6](https://github.com/arihantjain6)

If this helped you, please give it a ⭐

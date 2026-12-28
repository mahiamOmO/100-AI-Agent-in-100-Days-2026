<div align="center">
 
# 🤖 100 AI Agents in 100 Days (2026)
 
**Building practical AI agents, one focused problem at a time.**
 
![Progress](https://img.shields.io/badge/Progress-4%2F100-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
 
[Agents](#-agents) · [Quickstart](#-quickstart) · [Structure](#-repository-structure) · [Contributing](#-contributing)
 
</div>
 
---
 
## 📖 Overview
 
This repository documents a challenge to build 100 AI agents. Each agent lives in its own folder with its own code and README, so you can run and study it independently.
 
## 🧠 Agents
 
| # | Agent | What it does | Stack | Status | Links |
| :-: | --- | --- | --- | --- | --- |
| 1 | [Task Prioritization](Daily-task-prioritization-agent/) | Turns a raw task list into prioritized tasks | Next.js, FastAPI, Gemini | 🚧 Prototype ¹ | [Docs](Daily-task-prioritization-agent/README.md) |
| 2 | [Email Summarization](Email-summarization-agent/) | Extracts a summary, key points, action items, deadlines and urgency | FastAPI, Gemini, HTML/JS | ✅ Complete | [Live](https://email-summarization-agent-frontend.vercel.app/) · [Docs](Email-summarization-agent/README.md) |
| 3 | [Grammar Correction](Grammar-correction-agent/) | Fixes grammar, spelling and punctuation, and lists the changes | Flask, Gemini, HTML/JS | ✅ Complete | [Live](https://grammar-correction-agent.onrender.com/) · [Docs](Grammar-correction-agent/README.md) |
| 4 | [LinkedIn Post Ideation](LinkedIn-post-ideation-agent/) | Generates five structured post ideas from a short brief | Flask, Groq, HTML/JS | ✅ Complete | [Live](https://linkedin-post-ideation-agent.onrender.com/) · [Docs](LinkedIn-post-ideation-agent/README.md) |
 
¹ The API currently returns placeholder priorities. The Gemini logic in `backend/agent.py` is not yet connected to it.
 
> Hosted demos may take a little while to respond after a period of inactivity.
 
## 🚀 Quickstart
 
### Prerequisites
 
- Git and Python 3.10+
- Node.js 20.9+ (Task Prioritization frontend only)
- A [Gemini API key](https://aistudio.google.com/apikey) (Email and Grammar agents)
- A [Groq API key](https://console.groq.com/keys) (LinkedIn agent)
 
### 1. Clone and create a virtual environment
 
```bash
git clone https://github.com/mahiamOmO/100-AI-Agent-in-100-Days-2026.git
cd 100-AI-Agent-in-100-Days-2026
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
```
 
### 2. Run an agent
 
Run each block from the repository root.
 
<details>
<summary><b>Task Prioritization</b></summary>
 
Terminal 1 (backend):
 
```bash
cd Daily-task-prioritization-agent
pip install -r requirements.txt
cd backend
uvicorn main:app --reload
```
 
Terminal 2 (frontend):
 
```bash
cd Daily-task-prioritization-agent/frontend
npm install
npm run dev
```
 
Open `http://localhost:3000`.
 
</details>
 
<details>
<summary><b>Email Summarization</b></summary>
 
Create `Email-summarization-agent/Backend/.env`:
 
```env
GEMINI_API_KEY=your_gemini_api_key
```
 
Terminal 1 (backend):
 
```bash
cd Email-summarization-agent/Backend
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```
 
Terminal 2 (frontend):
 
```bash
cd Email-summarization-agent/Frontend
python -m http.server 5500
```
 
Open `http://localhost:5500`.
 
</details>
 
<details>
<summary><b>Grammar Correction</b></summary>
 
Create `Grammar-correction-agent/backend/.env`:
 
```env
GEMINI_API_KEY=your_gemini_api_key
```
 
```bash
cd Grammar-correction-agent/backend
pip install -r requirements.txt
python app.py
```
 
Open `http://127.0.0.1:5000`.
 
</details>
 
<details>
<summary><b>LinkedIn Post Ideation</b></summary>
 
Create `LinkedIn-post-ideation-agent/backend/.env`:
 
```env
GROQ_API_KEY=your_groq_api_key
```
 
```bash
cd LinkedIn-post-ideation-agent/backend
pip install -r requirements.txt
python app.py
```
 
Open `http://127.0.0.1:5000`.
 
</details>
 
## 📁 Repository Structure
 
```text
.
├── Daily-task-prioritization-agent/   # Next.js + FastAPI
├── Email-summarization-agent/         # FastAPI + static frontend
├── Grammar-correction-agent/          # Flask + static frontend
├── LinkedIn-post-ideation-agent/      # Flask + static frontend
├── LICENSE
└── README.md
```
 
## 🗺️ Roadmap
 
- [x] Task prioritization prototype
- [x] Email summarization
- [x] Grammar correction
- [x] LinkedIn post ideation
- [ ] Connect the Gemini logic to the task prioritization API
- [ ] Add automated tests and CI
- [ ] Agents 5 to 100
 
## 🤝 Contributing
 
Contributions are welcome.
 
1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-change`
3. Commit your changes and open a pull request.
 
For bugs or ideas, [open an issue](https://github.com/mahiamOmO/100-AI-Agent-in-100-Days-2026/issues).
 
## 🔐 Security
 
Never commit `.env` files or API keys. The demo APIs have no authentication, so add authentication and rate limiting before any production use.
 
## 📄 License
 
Released under the [MIT License](LICENSE).
 
## 👩‍💻 Author
 
**Mahia Momo**
[GitHub](https://github.com/mahiamOmO) · [LinkedIn](https://linkedin.com/in/mahiamomo12) · [Email](mailto:mahiamomo12@gmail.com)
 
<div align="center">
 
⭐ Star the repository to follow the journey.
 
</div>
 

# 🚀 AI-Resume-Analyser

AI-Resume-Analyser is a web app that **analyzes resumes with AI**, gives an **ATS-style score**, and shares **actionable feedback** matched to a job description.  
Built with **React + React Router v7 + Puter.js + Tailwind + TypeScript + Zustand + Vite**.

---

## ✨ Features

- 🔐 **Auth in the browser** with Puter.js (no custom backend).
- 📂 **Resume upload & storage** (keep multiple versions).
- 🤖 **AI evaluation**: ATS-like score, gap analysis, and suggestions.
- 🎯 **JD match**: paste a job description and get a match score.
- 🧩 **Reusable UI** with responsive design (Tailwind + shadcn/ui).
- ⚡ **Fast DX**: Vite dev server, TypeScript, modular state (Zustand).

---

## 🧰 Tech Stack

- **Frontend:** React, React Router v7, TypeScript, Vite
- **Styling:** Tailwind CSS, shadcn/ui
- **State:** Zustand
- **Cloud & AI (client-side):** Puter.js (auth, storage, DB, AI)

---

## ⚙️ Quick Start

```bash
# 1) Clone
git clone https://github.com/<your-username>/ai-resume-analyser.git
cd ai-resume-analyser

# 2) Install
npm install

# 3) Environment (create .env)
cp .env.example .env

# 4) Dev
npm run dev   # opens http://localhost:5173

# 5) Build
npm run build

# 6) Preview production build
npm run preview

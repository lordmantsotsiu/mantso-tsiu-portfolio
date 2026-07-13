# ⚡ Mantso Tsiu — Engineering Portfolio & "Mantšo" AI Agent

An interactive, high-performance engineering portfolio and local-first browser productivity workspace built to evaluate for software engineering internship capstones. 

Moving away from static digital resumes, this project deploys an asymmetric **Bento Grid dashboard** paired with an embedded, autonomous AI recruiter-advocate named **"Mantšo"**.

---

## 🎯 Capstone Project Pillars

This project is engineered to satisfy three core software engineering milestones:

1. **Master the AI Stack:** Demonstrates full-stack engineering proficiency using modern frontend frameworks (React 18, TypeScript, Tailwind CSS, Vite) paired with AI-assisted IDE workflows (Cursor Hobby Plan) and strict version control discipline (Conventional Commits 1.0.0).
2. **Build a Personal Brand:** Features a responsive, modular Bento Grid dashboard optimized for the "30-second recruiter scan." It organizes career history, degree coursework, grouped industry certifications, and shipped projects into interactive UI tiles.
3. **Ship a Personal Agent ("Mantšo"):** Embeds an autonomous, local-first browser AI assistant directly into the interface. Operating as a 24/7 digital advocate, "Mantšo" answers visitor inquiries in the third person, reframes behavioral interview prompts, and utilizes native browser voice-to-text APIs without external server costs.

---

## 🛠️ Zero-Cost Tech Stack & Architecture

Every technology, framework, hosting provider, and AI tool utilized in this repository operates strictly on an open-source or generous free tier ($0.00 infrastructure cost):

| Component | Technology | Architectural Purpose |
| :--- | :--- | :--- |
| **Runtime & Build** | Node.js (LTS) & Vite | Instantaneous Hot Module Replacement (HMR) and optimized production bundling. |
| **Frontend Framework** | React 18 + TypeScript | Strict type safety guaranteeing modularity and eliminating runtime type errors. |
| **Styling & UI** | Tailwind CSS | Utility-first styling enforcing a low-stimulation, minimalist "Zen-SaaS" aesthetic. |
| **Interactivity** | Framer Motion & Lucide | Smooth layout shifts, 3D card flips for badges, and crisp iconography. |
| **AI Toolchain** | Cursor IDE (Hobby Plan) | AI-assisted code refactoring and automated Conventional Commits generation. |
| **Data Persistence** | LocalStorage & IndexedDB | Client-side Context Memory Vault for zero-latency knowledge base queries. |
| **Voice Input** | Web Speech API | Native browser speech-to-text allowing verbal interaction with the AI agent. |
| **CI/CD & Hosting** | GitHub & Vercel / Netlify | Automated deployment pipelines linked to the `main` branch with free global CDN hosting. |

---

## ✨ Bento Grid Feature Specifications

* **⚡ Hero / Bio Tile (2×2):** Features a 3D physics mouse-tilt effect, a live status pill (`🟢 Currently building: Local-first browser agents`), and a quick-download CV action button.
* **🟢 "Mantšo" AI Agent Tile (1×1):** A 24/7 digital recruiter-advocate featuring clickable prompt chips and native microphone voice input. Programmed with the "Hype Engineer" persona to confidently highlight technical competencies.
* **🏆 Grouped Certifications Tile (2×1):** Brand-segmented navigation tabs filtering between **Google**, **Anthropic**, and All credentials. Badges feature a 180-degree 3D card flip animation to reveal completion dates, credential IDs, and verification links.
* **💼 Experience Timeline Tile (1×2):** Interactive vertical company tabs that smoothly slide in achievements and tech stack metrics without forcing page scrolling.
* **🎓 Education & Degrees Tile (1×1):** Expandable campus badge featuring a `"View Key Coursework & Capstones"` toggle that opens a clean syllabus modal.
* **🚀 Shipped Projects Tile (2×1):** Category filter pills (*AI Stack, Web Dev, Automation*) with dynamic 3-second looping video/GIF hover previews.

---

## 🚀 Getting Started

### Prerequisites
Ensure you have **Node.js (LTS)** and **Git** installed on your local machine.

### Installation & Local Development

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/mantso-tsiu-portfolio.git

# 2. Navigate into the workspace
cd mantso-tsiu-portfolio

# 3. Install project dependencies
npm install

# 4. Launch the local development server
npm run dev

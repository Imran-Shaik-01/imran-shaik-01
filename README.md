<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:06b6d4&height=190&section=header&text=Imran%20Shaik&fontColor=ffffff&fontSize=58&fontAlignY=38&desc=Backend-focused%20Software%20Engineer&descAlignY=60&descSize=20" alt="Imran Shaik banner" width="100%" />

<a href="https://github.com/Imran-Shaik-01"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=700&lines=Building+reliable%2C+fault-tolerant+backends;FastAPI+%C2%B7+React+%C2%B7+PostgreSQL+%C2%B7+LLM+Infrastructure;APIs+that+fail+over+gracefully+and+stay+observable;Open+to+Software+Engineer+roles+%C2%B7+India" alt="Typing animation" /></a>

<br/>

<a href="mailto:ski.imran89immu@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/imran-shaik-612609248"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/Imran_01"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
<a href="https://codeforces.com/profile/Imran_01"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=Imran-Shaik-01&label=Profile+views&color=1d4ed8&style=flat-square" alt="Profile views" />
<img src="https://img.shields.io/badge/Based%20in-Hyderabad%2C%20India-0f172a?style=flat-square&logo=googlemaps&logoColor=white" alt="Location" />
<img src="https://img.shields.io/badge/Status-Open%20to%20work-22c55e?style=flat-square" alt="Open to work" />

</div>

---

## 👋 About Me

I'm a **B.E. Computer Science graduate (CGPA 8.2/10)** who enjoys building backends that keep working when things go wrong: APIs that fail over gracefully, absorb rate limits and timeouts, and expose clear metrics so problems are caught early.

My experience spans **full-stack development, RESTful API design, debugging and testing across the SDLC**. I completed a software engineering internship building an insurance platform with JWT authentication and async workflows, and I build AI-integrated systems such as a multi-provider LLM gateway. I also use AI-assisted tools (**Cursor, GitHub Copilot, Antigravity**) to move faster while keeping code quality high.

|  |  |
| --- | --- |
| 🎯 **Looking for** | Entry-level Software Engineering roles |
| 🌱 **Focus areas** | System reliability, API design, observability, secure applications |
| 📍 **Location** | Hyderabad, Telangana, India |

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,java,fastapi,react,nextjs,tailwind,vite,postgres,mysql,mongodb,redis,aws,git,github,githubactions,prometheus,postman,vscode&perline=10" alt="Tech stack icons" />

</div>

<br/>

| Area | Technologies |
| :-- | :-- |
| **Languages** | Python · TypeScript · JavaScript · Java · SQL |
| **Databases** | PostgreSQL · MySQL · MongoDB · SQLite · Redis |
| **Backend and APIs** | FastAPI · RESTful APIs · Celery · Pydantic · HTTPX · Server-Sent Events (SSE) · JWT |
| **AI and LLM engineering** | LangChain · RAG · LLM API integration · Prompt engineering |
| **Frontend** | React.js · Next.js · Tailwind CSS · Vite · Zod |
| **Cloud, testing and DevTools** | AWS (S3) · Git · GitHub Actions (CI/CD) · pytest · Vitest · Prometheus · Cursor · GitHub Copilot · Antigravity · VS Code |

---

## 📌 Projects

### ⚡ [Axiom](https://github.com/Imran-Shaik-01/axiom) · Multi-Provider LLM Gateway

> A resilient AI inference proxy built for upstream fragility. It routes chat requests across **Groq, Google Gemini and OpenRouter** with cascading failover, circuit breakers and mid-stream recovery.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![HTTPX](https://img.shields.io/badge/HTTPX-Async-109988?style=flat-square)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

```mermaid
flowchart LR
    A[React chat workspace] -- SSE stream --> B{{FastAPI gateway}}
    B --> C[Groq]
    B --> D[Google Gemini]
    B --> E[OpenRouter]
    C -. 429 / timeout .-> F[Cooldown + key rotation]
    D -. 429 / timeout .-> F
    E -. 429 / timeout .-> F
    F -. resume on backup provider .-> B
    B --> G[(Prometheus metrics)]
```

**Highlights**

- **Cascading failover:** async gateway (FastAPI, HTTPX) with an 8s first-token timeout, round-robin API key rotation and automatic cooldowns on HTTP 429 and timeouts, removing single-provider outages as a bottleneck.
- **Mid-stream continuation:** if a stream breaks, the partial answer is passed to a backup provider so the response resumes over SSE without losing conversation context, with a seam fix for tokenizer boundary issues.
- **Circuit breakers and observability:** 3-state circuit health (Closed, Open, Half-Open), Prometheus metrics and structured logging for per-provider latency and failover rates.
- **Full workspace:** React chat UI with live token streaming, web search and multi-document uploads, an OpenAI-compatible `/v1/chat/completions` endpoint, and an admin cockpit with chaos-testing controls.
- **Quality gates:** pytest suite with mocked providers and GitHub Actions CI across backend and frontend.

<a href="https://github.com/Imran-Shaik-01/axiom"><img src="https://img.shields.io/badge/View%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Axiom repository" /></a>

<br/>

### 🕶️ [Whisper Pixels](https://github.com/Imran-Shaik-01/whisper_pixels) · Steganography and Encryption Studio

> A little secret, in plain sight. Encrypt a message or file, hide it inside an image or ordinary text, and keep the entire process on your device: **no server, no uploads, no tracking.**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Web Crypto](https://img.shields.io/badge/Web%20Crypto-AES--256--GCM-6366F1?style=flat-square)
![Web Workers](https://img.shields.io/badge/Web%20Workers-Parallel-0EA5E9?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Offline%20ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Dependencies](https://img.shields.io/badge/Runtime%20deps-none-22C55E?style=flat-square)

```text
 message / file ──► AES-256-GCM encrypt ──► embed in RGB pixel bits or zero-width text ──► verified PNG / stego text
                    (PBKDF2, 600k iter.)     (key-seeded LSB, Web Workers)                 (read back and authenticated)
```

**Highlights**

- **Strong encryption first:** AES-256-GCM via the Web Crypto API with PBKDF2-HMAC-SHA-256 (600,000 iterations), random salt and nonce, and an authenticated header.
- **Two carriers:** key-seeded LSB embedding across RGB channels in lossless PNGs, and zero-width Unicode text, with a read-back verification of every output.
- **Inspector Lab:** pixel-difference heatmaps, bit-plane inspection, RGB histograms and an "Explain what happened" walkthrough that visualizes the pipeline locally.
- **Private and offline-capable:** 100% client-side with an installable offline app shell and no runtime dependencies.
- **Tested:** dependency-free test suite (`node --test`) covering codec round-trips and edge cases.

<a href="https://github.com/Imran-Shaik-01/whisper_pixels"><img src="https://img.shields.io/badge/View%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Whisper Pixels repository" /></a>

<br/>

### 🧭 [Apply Pilot](https://github.com/Imran-Shaik-01/apply-pilot) · Job Application Tracker (Chrome Extension)

> A simpler way to keep your job search organized. Apply Pilot detects job details on supported listings, pre-fills them for review, and tracks every application in a local dashboard. **No account and no server required.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Chrome MV3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![Dexie](https://img.shields.io/badge/Dexie-IndexedDB-0EA5E9?style=flat-square)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)

```text
 job listing ──► detect details ──► review / edit prefilled form ──► save locally (IndexedDB) ──► track status in dashboard
```

**Highlights**

- **Smart capture:** detects the role, company, location, work mode, salary and employment type when they are available on the page, without guessing uncertain values.
- **Review before saving:** pre-fills the application form so every detail can be checked or edited before it is stored.
- **Progress dashboard:** all saved applications in one place with status updates and an at-a-glance count of applications saved today.
- **Local-first by design:** records and settings live in the browser (Dexie and IndexedDB) with Zod-validated data, and capture can be toggled on or off from the extension.

<a href="https://github.com/Imran-Shaik-01/apply-pilot"><img src="https://img.shields.io/badge/View%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Apply Pilot repository" /></a>

---

## 💼 Experience

### Software Engineering Intern · Infosys Springboard Internship
*November 2025 – February 2026* · [Project repository](https://github.com/springboardmentor4567a-glitch/ICRC/tree/Imran)

Built a **full-stack insurance comparison, recommendation and claims platform** using React.js, Tailwind CSS, FastAPI and PostgreSQL, secured with JWT access and refresh tokens.

- **Recommendation engine:** real-time premium calculator evaluating **410+ policies** (auto, health, life, home, travel) to generate scored, explained matches based on user preference and risk profile.
- **Claims workflow:** end-to-end claims with AWS S3 document storage, live status tracking, Celery async email notifications and a **rule-based fraud engine** that flags duplicate documents, unusual timing and unusually high amounts.
- **AI support chatbot:** context-aware assistant integrated with user profile and policy data to run calculations, show claim dates and eligibility windows, and offer tailored suggestions.

---

## 🎓 Education

**Bachelor of Engineering in Computer Science** · Saveetha Institute of Medical and Technical Sciences, Chennai
*2022 – 2026* · **CGPA 8.2 / 10**
Coursework: Cryptography and Network Security · Data Structures and Algorithms · Cloud Computing and Big Data Analytics

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Imran-Shaik-01&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Imran-Shaik-01&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages" />

</div>

---

## 🤝 Let's Connect

I'm looking for an entry-level Software Engineering role where I can build reliable, scalable and secure applications. If that sounds like a fit, I'd love to hear from you.

<div align="center">

<a href="mailto:ski.imran89immu@gmail.com"><img src="https://img.shields.io/badge/Say%20hello-ski.imran89immu%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:1d4ed8,100:0f172a&height=110&section=footer" alt="Footer" width="100%" />

</div>

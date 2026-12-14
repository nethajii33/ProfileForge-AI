<div align="center">

<img src="assets/banner.svg" alt="ProfileForge-AI banner" width="100%" />

# ProfileForge-AI

**An AI-powered GitHub Profile README builder that turns your real experience into a premium, recruiter-friendly profile.**

[![License: MIT](https://img.shields.io/badge/License-MIT-7c3aed?style=for-the-badge)](LICENSE)
[![Edition](https://img.shields.io/badge/Edition-ChatGPT-6366f1?style=for-the-badge)](chatgpt-edition/README.md)
[![Edition](https://img.shields.io/badge/Edition-Antigravity-a78bfa?style=for-the-badge)](antigravity-edition/README.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-4f46e5?style=for-the-badge)](CONTRIBUTING.md)

<br/>

*A premium dark purple / indigo / violet GitHub profile builder — built for authenticity, not fake hype.*

</div>

---

## What is ProfileForge-AI?

ProfileForge-AI helps you create a polished GitHub Profile README without inventing anything about you. It gives you **two independent, copy-paste-ready implementations** that collect your real information, identify what’s missing, ask smart follow-up questions, and then generate a professional README in a consistent premium style.

### Why this project exists

Most profile README generators produce generic templates or make up impressive-sounding content. ProfileForge-AI is different:

- **Authentic by design** — uses only information you provide.
- **Missing-info aware** — asks questions before generating when details are unclear.
- **Beginner-friendly** — step-by-step setup for both editions.
- **Premium aesthetic** — dark luxury purple/indigo/violet engineering-portfolio style.
- **Structured output** — follows a complete 16-section GitHub profile README layout.

---

## Two Editions

| Edition | Best for | What you do | Output |
|---|---|---|---|
| **[ChatGPT Edition](chatgpt-edition/)** | Anyone with ChatGPT | Copy-paste a master prompt into ChatGPT and answer the intake questions | A complete `README.md` generated in chat (you copy/save it) |
| **[Antigravity Edition](antigravity-edition/)** | Google Antigravity users | Paste agent instructions into Antigravity and provide your info | An actual `README.md` file created in your workspace |

Both editions are independent. Use either one — no API keys, no installs, no dependencies.

---

## Quick Start

### Option A — ChatGPT Edition (fastest)

1. Open **[chatgpt-edition/MASTER_PROMPT.md](chatgpt-edition/MASTER_PROMPT.md)**.
2. Copy the entire prompt and paste it into ChatGPT.
3. Answer the intake questions honestly (the prompt will ask for missing info).
4. Copy the generated README into your GitHub profile repo as `README.md`.

👉 Full guide: **[ChatGPT Edition Setup](chatgpt-edition/README.md)**

### Option B — Antigravity Edition (workspace file output)

1. Open **[antigravity-edition/AGENT_INSTRUCTIONS.md](antigravity-edition/AGENT_INSTRUCTIONS.md)**.
2. Paste the instructions into Google Antigravity.
3. Fill in **[PROFILE_INTAKE_TEMPLATE.md](antigravity-edition/PROFILE_INTAKE_TEMPLATE.md)** and share your details.
4. The agent confirms missing info, then generates `README.md` in your workspace.

👉 Full guide: **[Antigravity Edition Setup](antigravity-edition/README.md)**

---

## The 16-Section Profile README Structure

Both editions generate a GitHub profile README using this exact structure and order:

1. **Animated Header Section**
   - a. Capsule Render wave banner
   - b. Typing SVG animation
   - c. Academic badges
   - d. Location badge
   - e. Portfolio button
   - f. LinkedIn button
   - g. Email button
   - h. GitHub button
   - i. Profile views badge
   - j. Followers badge
   - k. Stars badge
2. **About Section**
   - a. Professional engineering-focused biography
   - b. Strong emphasis on software engineering
   - c. AI/ML expertise
   - d. Full stack development
   - e. Product engineering mindset
   - f. Open To section
3. **Tech Stack Section**
   - a. Languages
   - b. Frontend
   - c. Backend & Databases
   - d. Cloud, DevOps & Tooling
   - e. Use Skill Icons
4. **AI / ML Expertise Section**
   - a. Markdown table (Domain, Proficiency, Details)
5. **Featured Projects Section**
   - Collapsible markdown blocks per project with table: Stack, Scale, Performance, Security, Impact, Repository
6. **Experience Section**
   - Job title, company, date range, description, scope bullets, skill tags
7. **Achievements Section**
   - Centered markdown table (Recognition, Details)
8. **Certifications Section**
   - Grouped by provider (AWS, Oracle, NPTEL, Cisco) using badges
9. **Coding Profiles Section**
   - Large premium badges (LeetCode, GeeksforGeeks, HackerRank, CodeChef)
10. **GitHub Analytics Section**
    - github-readme-stats, streak-stats, top-languages
11. **GitHub Trophies Section**
12. **Contribution Activity Section**
    - github-readme-activity-graph
13. **Contribution Snake Section**
    - snake animation
14. **Current Focus Section**
    - YAML code block (Learning, Building, Exploring, Open To)
15. **Connect Section**
    - Gmail, LinkedIn, GitHub, Portfolio
16. **Footer Section**
    - One-line professional quote + Capsule Render footer banner

> See the format skeleton: **[examples/SAMPLE_OUTPUT_STRUCTURE.md](examples/SAMPLE_OUTPUT_STRUCTURE.md)** (placeholders only — no fake personal data).

---

## Design & Aesthetic Rules

The generated profile follows a consistent premium style:

- **Theme:** Dark luxury, purple / indigo / violet gradient
- **Tone:** Enterprise-grade engineering, premium FAANG-style portfolio, recruiter-friendly
- **Look:** Modern and minimal
- **Visuals:** SVG widgets, badges, GitHub stats, contribution graphs, and markdown layouts only
- **No:** personal photos, project screenshots, placeholder images, flashy colors
- **Accents:** purple, indigo, violet, and blue only
- **Badge styles:** `flat-square` and `for-the-badge` used appropriately

---

## Authenticity Rules (Non-Negotiable)

ProfileForge-AI is built to produce **real** profiles.

- Use only information the user explicitly provides.
- **Never invent** achievements, certifications, experience, metrics, awards, or links.
- **Never guess** missing details — ask the user.
- If a section has no real data, ask whether to omit it or mark it as not provided.
- Only include links/handles the user actually owns or confirms.
- Only include metrics (users, stars, latency, revenue, rankings, etc.) if the user provides them.

---

## Privacy & Security Warnings

> **Read before you use:** [SECURITY.md](SECURITY.md)

- **Never paste secrets.** Do not share API keys, tokens, passwords, private keys, or credentials with any AI tool.
- **Protect personal data.** Avoid sharing private addresses, phone numbers, government IDs, or confidential information.
- **Review before publishing.** Your GitHub profile README is public. Verify every claim, link, and number.
- **Use the right tool settings.** Be aware of the privacy policy of the AI tool you use (ChatGPT / Google Antigravity).

---

## Repository Setup (Beginner-Friendly)

### Create your GitHub profile README repo

1. Sign in to GitHub.
2. Create a **new public repository** named exactly the same as your GitHub username (example: `nethajii33/nethajii33`).
3. Add a `README.md` file — GitHub will show it on your profile.
4. Paste the README generated with ProfileForge-AI into that file.
5. Commit and preview your profile at `https://github.com/<your-username>`.

### Use this project locally

```bash
git clone https://github.com/nethajii33/ProfileForge-AI.git
cd ProfileForge-AI
```

Then open the edition you want:
- ChatGPT: `chatgpt-edition/MASTER_PROMPT.md`
- Antigravity: `antigravity-edition/AGENT_INSTRUCTIONS.md`

### Publish this project to GitHub (maintainer reference)

> Only run commit/push commands when you intentionally want to publish.

```bash
git init
git add .
git commit -m "Initial release of ProfileForge-AI"
git branch -M main
git remote add origin https://github.com/nethajii33/ProfileForge-AI.git
git push -u origin main
```

**Note:** The remote URL must use a single dot before `git` (`ProfileForge-AI.git`).

---

## Project Structure

```text
ProfileForge-AI/
├── README.md                         # Project documentation (this file)
├── LICENSE                           # MIT License
├── CONTRIBUTING.md                   # Contribution guidelines
├── SECURITY.md                       # Privacy & security warnings
├── .gitignore                        # Common ignores
├── assets/
│   └── banner.svg                    # Project banner
├── chatgpt-edition/
│   ├── README.md                     # ChatGPT setup & usage guide
│   └── MASTER_PROMPT.md              # Copy-paste-ready master prompt
├── antigravity-edition/
│   ├── README.md                     # Antigravity setup & usage guide
│   ├── AGENT_INSTRUCTIONS.md         # Paste-ready Antigravity agent instructions
│   └── PROFILE_INTAKE_TEMPLATE.md    # Intake checklist/template
└── examples/
    └── SAMPLE_OUTPUT_STRUCTURE.md    # 16-section structure skeleton (placeholders only)
```

---

## Contributing

Contributions are welcome. Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** before opening a pull request.

Good contributions include:
- improving prompt clarity and safety
- improving beginner instructions
- fixing documentation issues
- adding non-personal, non-fabricated structure examples

---

## Security

Please read **[SECURITY.md](SECURITY.md)** for privacy and safe-usage guidance.

---

## License

This project is licensed under the **MIT License**. See **[LICENSE](LICENSE)**.

Copyright (c) 2026 **R. Nethaji** and **ProfileForge-AI** Contributors.

---

<div align="center">

**Built with care for real developers, real stories, and real work.**

<br/>

[ChatGPT Edition](chatgpt-edition/README.md) • [Antigravity Edition](antigravity-edition/README.md) • [Contributing](CONTRIBUTING.md) • [Security](SECURITY.md)

</div>

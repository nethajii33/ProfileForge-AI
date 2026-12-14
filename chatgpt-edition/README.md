# ChatGPT Edition — ProfileForge-AI

Generate a premium GitHub Profile README by pasting one master prompt into ChatGPT and answering a few intake questions.

This edition is **copy-paste ready** and designed for beginners. The prompt will **ask you for missing information** before it generates anything, and it will **not invent** achievements, metrics, certifications, or links.

---

## What you need

- A ChatGPT account (free or paid)
- Your real profile details (GitHub username, skills, projects, links, etc.)
- 10–20 minutes to answer intake questions carefully

No API keys. No coding required.

---

## Step-by-step setup

### Step 1 — Open the master prompt

Open this file: **[MASTER_PROMPT.md](MASTER_PROMPT.md)**

### Step 2 — Copy the full prompt

Select the entire contents of `MASTER_PROMPT.md` and copy it.

Tip: make sure you copy the whole prompt, including the intake rules and the 16-section structure.

### Step 3 — Paste into ChatGPT

1. Go to [chat.openai.com](https://chat.openai.com) (or the ChatGPT app).
2. Start a new chat.
3. Paste the prompt.
4. Send it.

### Step 4 — Answer the intake questions

The prompt will ask for your real information. Be ready with:

- **Basics:** name, GitHub username, headline/role, location (optional), portfolio/LinkedIn/email (only what you want public)
- **About:** short professional summary facts (what you actually do)
- **Tech stack:** languages, frontend, backend/databases, cloud/devops/tools
- **AI/ML (if real):** domains, proficiency, real details
- **Projects:** real projects with real repos/links and real metrics only if you have them
- **Experience:** real roles, companies, dates, responsibilities
- **Achievements:** real awards/recognition (or none)
- **Certifications:** real certs (or none)
- **Coding profiles:** real handles (LeetCode, GFG, HackerRank, CodeChef)
- **Current focus:** what you’re learning/building/exploring and what roles you’re open to

If you don’t have something (e.g., no certifications, no awards), say so clearly. The prompt will ask whether to omit that section.

### Step 5 — Review the generated README

When ChatGPT generates the README:

- Check every link works and points to the right place.
- Check every claim is true.
- Confirm no fake metrics/certs/experience were added.
- Make sure no placeholder text like `<YOUR_NAME>` remains.
- Remove anything you don’t want public.

### Step 6 — Publish to your GitHub profile

1. Create a GitHub repository named exactly your username (example: `your-username/your-username`).
2. Create or edit `README.md` in that repo.
3. Paste the generated content.
4. Commit the file.
5. Visit `https://github.com/your-username` to see it on your profile.

---

## Tips for best results

- **Be specific but honest.** "Built a REST API used by 3 internal teams" is better than vague hype (only if true).
- **Provide real links.** If a project is private, say so and don’t include a fake repo link.
- **Don’t include secrets.** Never paste tokens, passwords, or private keys.
- **Iterate.** After the first draft, ask ChatGPT: "Update the Projects section with this corrected info..." (and only provide real info).

---

## Privacy reminder

Your profile README is public. Do not include sensitive personal information, secrets, or anything you cannot verify. See [../SECURITY.md](../SECURITY.md).

---

## Troubleshooting

| Problem | What to do |
|---|---|
| ChatGPT invented something | Reply: "Remove any invented information. Only use what I provided. Ask me if something is missing." |
| A section doesn't apply to me | Tell ChatGPT to omit it or mark it as not provided (no fake entries). |
| Widgets show wrong GitHub stats | Confirm your GitHub username is correct and public. |
| README looks broken | Make sure you copied the full markdown block and saved as `README.md`. |
| You want a different accent | Ask for purple/indigo/violet/blue-only adjustments while keeping the same structure. |

---

## Next step

Open **[MASTER_PROMPT.md](MASTER_PROMPT.md)** and copy it into ChatGPT.

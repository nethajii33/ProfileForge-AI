# Antigravity Edition — ProfileForge-AI

Use Google Antigravity to collect your real profile information and generate an actual `README.md` file in your workspace.

This edition is designed to be **beginner-friendly** and **safe**: the agent must ask for missing information before generating anything, and it must never invent achievements, metrics, certifications, or links.

---

## What you need

- Access to Google Antigravity
- A workspace/folder where you want the README generated
- Your real profile details (GitHub username, skills, projects, links, etc.)

No API keys. No coding required.

---

## Step-by-step setup

### Step 1 — Prepare your information

Open **[PROFILE_INTAKE_TEMPLATE.md](PROFILE_INTAKE_TEMPLATE.md)** and fill in what you can.

- Fill only real information.
- Leave unknown fields blank.
- Do **not** add secrets, tokens, or passwords.

### Step 2 — Open your workspace in Antigravity

Open the folder where you want the generated `README.md` to be saved (for example, your local clone of your GitHub profile repo).

### Step 3 — Paste the agent instructions

Open **[AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md)**, copy the full contents, and paste them into Antigravity.

### Step 4 — Provide your intake details

Paste your filled-in intake template (or answer the agent's questions). The agent will:

- confirm what information it received
- identify missing/unclear required details
- ask targeted follow-up questions
- wait for your answers before generating

### Step 5 — Confirm and generate

After you answer the follow-up questions, the agent will summarize the confirmed facts and generate `README.md` in your workspace.

### Step 6 — Review before publishing

Before you commit or push:

- Check every link and handle.
- Confirm all projects/experience/certifications are real.
- Confirm no numbers were invented.
- Remove anything you don't want public.
- Make sure there are no placeholders left.

---

## Where the file is created

The agent should create or overwrite:

```text
README.md
```

in your current workspace (unless you explicitly ask for a different path).

---

## Privacy reminder

Do not share secrets or sensitive personal data with AI tools. Review the generated README before publishing. See [../SECURITY.md](../SECURITY.md).

---

## Troubleshooting

| Problem | What to do |
|---|---|
| Agent guessed something | Tell it: "Remove invented info. Use only confirmed facts and ask me for missing details." |
| No projects/experience yet | Say so clearly. Ask the agent to omit those sections or mark them as not provided. |
| GitHub widgets/stats are wrong | Confirm your exact GitHub username and that the account is public. |
| You want the file somewhere else | Tell the agent the exact path to write. |
| The README includes private info | Remove it and regenerate; do not publish sensitive data. |

---

## Next step

Copy **[AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md)** into Google Antigravity, then share your filled **[PROFILE_INTAKE_TEMPLATE.md](PROFILE_INTAKE_TEMPLATE.md)**.

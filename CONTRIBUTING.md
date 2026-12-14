# Contributing to ProfileForge-AI

Thank you for your interest in improving ProfileForge-AI. This project helps people create honest, professional GitHub profile READMEs, so contributions should prioritize clarity, safety, and authenticity.

## Ways to contribute

- Improve the ChatGPT master prompt for clarity, completeness, or safety.
- Improve the Antigravity agent instructions and intake flow.
- Fix documentation issues, typos, or confusing steps.
- Improve accessibility, formatting, or beginner guidance.
- Add non-personal examples that demonstrate structure (no fake achievements or identities).

## Ground rules

- **No fabricated data.** Do not add examples that invent achievements, certifications, jobs, metrics, awards, or links.
- **No secrets.** Never commit API keys, tokens, passwords, private emails you don't own permission to share, or other credentials.
- **No personal data.** Do not add real personal profile information belonging to a maintainer or contributor unless they explicitly requested it and it is safe to publish.
- **Keep it beginner-friendly.** Prefer clear steps over jargon.
- **Keep changes focused.** Avoid unrelated refactors.

## How to contribute

1. **Fork** the repository and create a branch:
   ```bash
   git checkout -b docs/improve-intake-questions
   ```
2. **Make your changes** in the relevant folder:
   - `chatgpt-edition/` for the ChatGPT prompt and usage.
   - `antigravity-edition/` for agent instructions and intake template.
   - `README.md` / `docs-like files` for project documentation.
3. **Self-check** before opening a PR:
   - [ ] Markdown renders correctly (headings, tables, collapsibles, code fences).
   - [ ] The 16-section profile structure remains in the exact required order where referenced.
   - [ ] No secrets, tokens, or private credentials are included.
   - [ ] No fake achievements, certifications, experience, metrics, or links were added.
   - [ ] Instructions are copy-paste-ready and beginner-friendly.
   - [ ] Links and file paths are correct.
4. **Open a Pull Request** with:
   - A clear description of what changed and why.
   - Before/after notes for prompt or instruction changes.
   - Any screenshots only if they contain no personal/sensitive information.

## Reporting issues

When reporting a problem, please include:

- Which edition you used (ChatGPT or Antigravity).
- What you expected to happen.
- What actually happened.
- The exact step or prompt section involved.
- Any error messages (remove secrets/private data first).

## Style guidelines

- Use clear, direct language.
- Prefer Markdown that works on GitHub.
- Keep the premium dark purple/indigo/violet aesthetic guidance consistent.
- Use placeholders like `<YOUR_GITHUB_USERNAME>` in examples, not real personal data.

## Code of conduct

Be respectful, constructive, and welcoming. Assume good intent and help beginners learn.

## License

By contributing, you agree that your contributions will be licensed under the MIT License used by this repository.

# Contributing to Prompt Store

Thank you for considering a contribution. This repository collects complete, production-grade AI prompts for interactive web experiences, and its two highest values are **prompt preservation** and **honest documentation**. Please read this page and the [Master Guide](MASTER_GUIDE.md) (the permanent rulebook) before opening a pull request.

---

## Ways to Contribute

| Type | Where |
|---|---|
| Submit a new prompt | [prompt_request issue](.github/ISSUE_TEMPLATE/prompt_request.md) + PR |
| Fix a bug or broken link | [bug_report issue](.github/ISSUE_TEMPLATE/bug_report.md) + PR |
| Improve documentation | [documentation issue](.github/ISSUE_TEMPLATE/documentation.md) + PR |

---

## Submitting a New Prompt

1. **Open a `prompt_request` issue first** describing the project: what the prompt builds, its category, and (if available) a link to a demo video you own.
2. Wait for feedback — this avoids duplicated or off-topic submissions.
3. Create the project folder with exactly this structure:

   ```
   prompts/<your-slug>/
   ├── README.md        # the 14-section template (see below)
   └── assets/          # demo video and any genuine project media
   ```

   `<your-slug>` is lowercase and hyphenated (e.g. `aurora-lights`).
4. Add the project to the root `README.md` (Complete Project Directory table, header badge count) and to the relevant `categories/<category>.md` file. If no category fits, propose a new one in your issue — categories follow real content.
5. Open a pull request using the PR template checklist.

## Required Folder Structure

- One folder per project under `prompts/`, containing `README.md` and `assets/`.
- No application code, no package files, no build scripts — this repository is Markdown-only (see [Master Guide section 2](MASTER_GUIDE.md#2-github-only-markdown-repository-architecture)).
- Do not create empty directories.

## README Formatting Rules

Every project README must use the 14-section structure defined in [Master Guide section 4](MASTER_GUIDE.md#4-project-readme-template): Project Title, Short Description, Project Overview, Project Category, Preview / Demo, Screenshots Gallery, Key Features, Technology Stack, Original Project Information, Complete Original AI Prompt, How to Use This Prompt, Important Notes, Related Projects, Back to Prompt Store.

- Summaries, features and technology statements must be **derived from the prompt itself** — never guessed or invented.
- The Technology Stack lists only technologies the prompt explicitly names.
- The Preview / Demo section links genuine media only; if there is no demo, say *"Preview not available yet."* — never fabricate links, screenshots or video IDs.
- Use relative links (see [Master Guide section 10](MASTER_GUIDE.md#10-relative-link-conventions)).

## Prompt Preservation Requirements (non-negotiable)

- The prompt is published **complete and unaltered** inside a fenced code block (GitHub's Copy button must work on it).
- Never shorten, summarize, rewrite or "improve" the prompt text itself. If you believe a prompt has an error, keep the original and document the suggestion in the README's *Important Notes* or in an issue.
- The outer fence must be longer than any backtick run inside the prompt (see [Master Guide section 8](MASTER_GUIDE.md#8-copyable-prompt-formatting-rules)).
- You must own or have permission to publish every prompt you submit.

## Screenshot and Media Requirements

- Store project media in the project's own `assets/` folder and reference it with relative paths.
- Demo videos: MP4 recommended, kept at a reasonable size; GitHub streams them from the file view.
- Do not use unrelated stock images as project screenshots, and do not invent image URLs.
- If your media lives externally, link it — but prefer committing genuine files so the repository is self-contained.

## Pull Request Process

1. Fork, create a feature branch, make focused changes.
2. Run the repository's own checks locally:

   ```sh
   python3 .github/workflows/markdown-validation.yml   # see the workflow file for the embedded checker
   ```

   (The workflow file contains a stdlib-only Python validator; the CI runs the same checks on every push.)
3. Confirm the [validation checklist](MASTER_GUIDE.md#13-validation-checklist) passes.
4. Fill in the PR template checklist completely.
5. One logical change per PR keeps reviews fast.

## Content Quality Expectations

- Accurate over impressive: descriptions must match what the prompt actually specifies.
- Complete over clever: every required section, every listed project, every working link.
- Honest over optimistic: report limitations in notes rather than hiding them.
- Consistent formatting with the existing project READMEs.

## Questions

Open a [documentation issue](.github/ISSUE_TEMPLATE/documentation.md) or start a discussion. Thank you for helping keep the Prompt Store clean, complete and trustworthy.

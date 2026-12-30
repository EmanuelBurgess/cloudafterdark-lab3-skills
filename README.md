# Lab 3: Agent Skills (Cloud After Dark)

Welcome to **Week 1: AI Foundations**! In **Lab 1**, you practiced **Immediate Context** (User Prompt Techniques). In **Lab 2**, you built **Persistent Context** (`.github/copilot-instructions.md`). Now, in **Lab 3**, you'll package a reusable playbook into an **Agent Skill** (**On-Demand Context**) using the open `SKILL.md` format.

<details>
<summary><strong>Quick Overview: Prompt vs. Skill vs. Agent</strong></summary>

| Concept | What it is | Context Scope | Example |
| :--- | :--- | :--- | :--- |
| **Prompt** *(Lab 1)* | A one-off request you type right now | Immediate (one turn) | *"Help me plan my next step"* |
| **Custom Instructions** *(Lab 2)* | Persistent rules & persona always loaded in the background | Always on for the repo | `.github/copilot-instructions.md` or `AGENTS.md` |
| **Skill** *(This Lab)* | A reusable playbook of steps/templates loaded only when needed | On-demand | `.agents/skills/pr-reviewer/SKILL.md` |
| **Agent** | An AI worker that uses prompts, instructions, and skills to take actions autonomously | Task-to-completion | Copilot Coding Agent opening a PR |
</details>

GitHub Actions will automatically guide you step by step inside **Issue #1** and check your work every time you commit.

[![Start Lab](https://img.shields.io/badge/Start_Lab-Use_This_Template-025A9C?style=for-the-badge&logo=github)](https://github.com/EmanuelBurgess/cloudafterdark-lab3-agent-skills/generate)

*(Tip: Right-click either button → **Open link in new tab**, or middle-click, to keep these instructions open.)*

![Lab 3 Workflow: Launch, Build & Test, Push & Verify](assets/lab3-workflow.png)

![Setting up your lab... wait ~20–30 seconds](assets/setting-up-lab.svg)

[![Open Issues](https://img.shields.io/badge/Open_Issues-Issue_%231-F97316?style=for-the-badge&logo=github)](../../issues)

*(Tip: Only works after you start the lab by clicking "USE THIS TEMPLATE".)*

---

## How This Lab Works

No local Python, Git, or terminal setup is required. Everything runs right in your browser:

1. **Launch:** Click the **Start Lab** button above (or the green **Use this template** → **Create a new repository** button).
   - Name your repo (e.g., `my-lab3-agent-skills`)
   - Set visibility to **Public** so you don't use up private GitHub Actions minutes
   - Click **Create repository**
2. **Wait ~20–30 seconds** for GitHub Actions to set up your lab.
3. **Open the `Issues` tab** (or click **Open Issues** above) and click **Issue #1** — your interactive instructions will be waiting there.
4. **Complete each step** by creating or editing the requested files directly on GitHub and committing to `main`.
5. **Check your feedback:** Each time you commit, the bot runs automatically and posts a new comment in **Issue #1** telling you whether you passed or what to adjust.

---

## What You'll Build

- **`.agents/skills/pr-reviewer/SKILL.md`** — A reusable Agent Skill using YAML frontmatter (`name` and `description`) plus a step-by-step playbook (`## When to Use`, `## Steps`, and `## Output Format`). *(Works as-is in tools that support the `SKILL.md` convention, and can be adapted to `.github/skills/<name>/SKILL.md` for GitHub Copilot.)*
- **`results.md`** — A quick two-part test verifying your Skill works when triggered (**Test A**) and doesn't hijack unrelated questions (**Test B**). Run it in **Google AI Studio** (free, no API key needed), the **Gemini web app** *(simulating on-demand loading by pasting your `SKILL.md`)*, **or GitHub Copilot Chat** (in VS Code or Codespaces).

<details>
<summary><strong>Why use a Skill instead of Custom Instructions?</strong></summary>

Always-on files like `.github/copilot-instructions.md` load on **every** turn. If you stuff every specialized checklist inside them, you burn context tokens and clutter unrelated chats. A **Skill** stays tucked away until a task actually matches its `description:` line.
</details>

---

## Troubleshooting

- **Don't see Issue #1 after 30 seconds?**
  Go to **Settings → Actions → General**, make sure **Read and write permissions** is selected under *Workflow permissions*, click **Save**, then go to the **Actions** tab and run the starter workflow manually.

---

**Cloud After Dark** • [cloudafterdark.com](https://www.cloudafterdark.com) • Week 1: AI Foundations

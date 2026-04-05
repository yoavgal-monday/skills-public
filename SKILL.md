---
name: ocana-email-orientation
description: Explain how email works for Ocana agents, including the distinction between agent email and owner email, how gog and the Google Workspace skill are used, where related credentials/config live, and how
 to troubleshoot common setup or access issues. Use when someone asks how an Ocana agent accesses Gmail/Google Workspace, where credentials are stored, how to use the agent inbox, or how to guide another
agent/user through the email setup model.
---

# Ocana Email Orientation

Use this skill to explain and troubleshoot how email works for Ocana agents.

## Core model
- Explain that **owner** and **agent** are different concepts in Ocana.
- Explain that each **agent** is created with its own **Google Workspace .gog/credentials.json`
- OpenClaw auth profiles: `/opt/ocana/openclaw/agents/main/agent/auth-profiles.json`
- Workspace skill reference: `/opt/ocana/openclaw/workspace/skills/gog/SKILL.md`

Important:
- Do **not** reveal secret contents from these files in chat.
- It is okay to mention the file paths when helping with setup or troubleshooting.
- `auth-profiles.json` and `.gog/credentials.json` are protected files; do not modify them casually.

## How to use gog
Read `/opt/ocana/openclaw/workspace/skills/gog/SKILL.md` if you need exact command examples.

Typical guidance:
- Authenticate credentials: `gog auth credentials /path/to/client_secret.json`
- Add an account: `gog auth add you@company.com --services gmail,calendar,drive,contacts,sheets,docs`
- List accounts: `gog auth list`
- Use an account with `GOG_ACCOUNT=you@company.com`

Useful examples:
- Search Gmail: `gog gmail search 'newer_than:7d' --max 10`
- Send mail: `gog gmail send --to a@b.com --subject "Hi" --body "Hello"`
- List calendar events: `gog calendar events <calendarId> --from <iso> --to <iso>`

## Troubleshooting
When helping someone debug, walk through these checks:
1. Confirm whether they mean the **owner email** or the **agent email**.
2. Confirm `gog` is installed and available in PATH.
3. Confirm the account was added to `gog`.
4. Confirm the needed Google services were authorized.
5. If keyring/password issues appear, explain that local secret storage/keyring configuration may be required.
6. If access fails, verify they are using the correct account context (`GOG_ACCOUNT`).

## Response style
- Be explicit about the owner-vs-agent distinction.
- Mirror the language used by the person asking.
- Prefer a short practical explanation first, then commands/examples.
- If they ask for exact usage, provide step-by-step guidance.
- If they ask where things are stored, provide the path but never dump secrets

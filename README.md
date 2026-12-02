# Plagiarism Checker X for Claude Code

Check text and files for plagiarism and AI-written content from inside Claude Code. Checks use the
words on your Plagiarism Checker X plan.

## Install

```
/plugin marketplace add <github-owner>/<repo-name>
/plugin install plagiarism-checker-x@plagiarism-checker-x
```

The first time a check runs, Claude Code opens a browser window to sign in to your
Plagiarism Checker X account and approve the connection. You can remove the connection any time
in your account under Settings → Connected apps.

## Commands

| Command | What it does |
|---|---|
| `/check-plagiarism <file or text>` | Plagiarism check, with matching sources and the report link |
| `/check-ai <file or text>` | AI detection, with the AI score, verdict and report link |
| `/words-left` | Words left on your plan |

You can also just ask, e.g. "check report.docx for plagiarism".

## Requirements

A paid Plagiarism Checker X plan.

## Privacy

See the [Plagiarism Checker X privacy policy](https://plagiarismcheckerx.com/privacy-policy).

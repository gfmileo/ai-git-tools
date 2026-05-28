# 🔀 AI Git Tools

> CLI tools powered by Gemini AI for automated commit messages, PR descriptions, code review summaries, and changelog generation.

## Tools

| Script | What it does |
|--------|-------------|
| `git-commit-ai` | Generate a conventional commit message from your staged diff |
| `git-pr-ai` | Write a complete PR description from branch diff |
| `git-review-ai` | Summarize a PR or diff for quick code review |
| `git-changelog-ai` | Generate a formatted CHANGELOG from git log |
| `git-standup-ai` | Generate a standup update from yesterday's commits |

## Install

```bash
git clone https://github.com/gfmileo/ai-git-tools
cd ai-git-tools

# Make scripts executable
chmod +x scripts/*.sh

# Add to PATH
echo 'export PATH="$HOME/ai-git-tools/scripts:$PATH"' >> ~/.zshrc
source ~/.zshrc

# Set your Gemini API key
export GOOGLE_API_KEY=your_key_here
```

## Usage

```bash
# Stage your changes first
git add .

# Generate a commit message
git-commit-ai
# Output: feat(auth): add OAuth2 refresh token rotation with 7-day expiry

# Commit with the generated message (interactive confirm)
git-commit-ai --commit

# Generate a PR description
git-pr-ai --base main
# Writes a full PR description to stdout

# Code review summary
git-review-ai --pr 142
# Summarizes PR #142 changes and flags potential issues

# Standup update from yesterday's commits
git-standup-ai
# "Yesterday: Implemented OAuth2 refresh token rotation, fixed session timeout bug. Today: Writing tests."
```

## Requirements

- `bash` 4+
- `curl`
- `git`
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

---

Built by [Gianfranco Mileo](https://gianfranco-mileo.com) · TPM @ Google  
⭐ Star if useful · PRs welcome

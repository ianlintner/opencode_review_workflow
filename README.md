# OpenCode Review Workflow

A GitHub Actions workflow that uses **[opencode](https://opencode.ai)** — the open-source AI coding agent — to perform automated, AI-powered code reviews on pull requests.

## Features

- 🤖 **AI-powered reviews** using the latest version of opencode
- 🔀 **Automatic trigger** on every PR open, push, or reopen
- 🖱️ **Manual trigger** via `workflow_dispatch` with configurable options
- 🧩 **Multi-provider support** — Anthropic (Claude), OpenAI (GPT), Google (Gemini), OpenRouter, and GitHub Copilot
- 🔑 **Secret-based configuration** — API keys stored securely as repository secrets
- 🎯 **Configurable review focus** — general, security, performance, or style
- 💬 **PR comment output** — review results posted directly as a PR comment

---

## Quick Start

1. **Copy the workflow file** to your repository:

   ```bash
   mkdir -p .github/workflows
   cp opencode-review.yml .github/workflows/
   ```

2. **Add at least one AI provider secret** (see [Provider Setup](#provider-setup) below).

3. Open a pull request — the review runs automatically.

---

## Provider Setup

Set secrets at **Repository → Settings → Secrets and variables → Actions**.

### Anthropic (Claude) — Recommended

| Secret | Value |
|--------|-------|
| `ANTHROPIC_API_KEY` | Your Anthropic API key from [console.anthropic.com](https://console.anthropic.com) |

Default model: `anthropic/claude-sonnet-4-5`

---

### OpenAI (GPT)

| Secret | Value |
|--------|-------|
| `OPENAI_API_KEY` | Your OpenAI API key from [platform.openai.com](https://platform.openai.com) |

Default model: `openai/gpt-4o`

---

### Google (Gemini)

| Secret | Value |
|--------|-------|
| `GOOGLE_API_KEY` | Your Google AI Studio key from [aistudio.google.com](https://aistudio.google.com) |

Default model: `google/gemini-2.0-flash`

---

### OpenRouter (Multi-model gateway)

| Secret | Value |
|--------|-------|
| `OPENROUTER_API_KEY` | Your OpenRouter key from [openrouter.ai](https://openrouter.ai) |

Default model: `openrouter/anthropic/claude-sonnet-4-5`

OpenRouter gives access to dozens of models from a single key — useful if you want to switch models without managing multiple secrets.

---

### GitHub Copilot (Built-in `GITHUB_TOKEN`)

> **Note:** GitHub Copilot integration uses the `github-copilot` provider in opencode. This requires:
> - An active GitHub Copilot subscription (Individual, Business, or Enterprise)
> - The workflow `permissions.models: read` (already set in the workflow file)
>
> The built-in `GITHUB_TOKEN` is automatically available in every Actions run — no extra secret is needed.
>
> If you experience authentication issues, GitHub Copilot provider OAuth authentication may be required. Consider using a PAT with Copilot access instead of the default `GITHUB_TOKEN`.

Default model: `github-copilot/gpt-4.1`

---

## Model Selection Priority

The workflow selects the AI model using this priority order:

1. **Manual `model` input** (workflow_dispatch only)
2. **`OPENCODE_MODEL` repository variable** (Settings → Variables)
3. **First detected API key secret** (Anthropic → OpenAI → Google → OpenRouter)
4. **GitHub Copilot fallback** using the built-in `GITHUB_TOKEN`

To override the default model for your repository, set the `OPENCODE_MODEL` repository variable:

```
Settings → Secrets and variables → Actions → Variables → New repository variable
Name: OPENCODE_MODEL
Value: anthropic/claude-opus-4-5
```

### Available Model Examples

| Provider | Model ID |
|----------|----------|
| Anthropic | `anthropic/claude-opus-4-5` |
| Anthropic | `anthropic/claude-sonnet-4-5` |
| Anthropic | `anthropic/claude-haiku-4-5` |
| OpenAI | `openai/gpt-4o` |
| OpenAI | `openai/gpt-4o-mini` |
| Google | `google/gemini-2.0-flash` |
| Google | `google/gemini-2.5-pro` |
| OpenRouter | `openrouter/anthropic/claude-sonnet-4-5` |
| OpenRouter | `openrouter/openai/gpt-4o` |
| GitHub Copilot | `github-copilot/gpt-4.1` |
| GitHub Copilot | `github-copilot/claude-sonnet-4-5` |

---

## Manual Trigger

Navigate to **Actions → OpenCode AI Code Review → Run workflow** and fill in:

| Input | Description | Default |
|-------|-------------|---------|
| `pr_number` | PR number to review | _(required)_ |
| `model` | Model override (e.g. `anthropic/claude-opus-4-5`) | _(auto-detect)_ |
| `review_focus` | Focus area | `general` |

### Review Focus Options

| Focus | Description |
|-------|-------------|
| `general` | Comprehensive review — quality, bugs, security, performance |
| `security` | Injection, authentication, secrets exposure, insecure patterns |
| `performance` | Bottlenecks, algorithms, memory, optimization |
| `style` | Readability, naming, documentation, conventions |

---

## Repository Variables (optional)

Set variables at **Settings → Secrets and variables → Actions → Variables**:

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENCODE_MODEL` | Default model for all reviews | `anthropic/claude-sonnet-4-5` |

---

## Example Review Output

```markdown
## 🤖 OpenCode AI Code Review

> **Model:** `anthropic/claude-sonnet-4-5` | **Focus:** `general` | **Powered by:** opencode

## Summary
This PR adds user authentication using JWT tokens with refresh token support.

## Issues Found
🔴 **Critical** — `src/auth/jwt.ts:42`: The JWT secret is hardcoded as a fallback value.
   Use `process.env.JWT_SECRET` and throw if it is undefined.

🟡 **Minor** — `src/middleware/auth.ts:18`: Missing rate limiting on the `/refresh` endpoint.

## Security Considerations
- The JWT secret fallback `"dev-secret"` will be used in production if the env var is missing.
- Tokens are not invalidated on logout; consider a token denylist.

## Suggestions
- Extract token validation into a shared utility to avoid duplication across controllers.
- Add integration tests for the token refresh flow.

## Positive Aspects
- Clean separation of concerns between auth middleware and route handlers.
- Good use of TypeScript generics for the token payload type.

## Verdict
⚠️ Request Changes
```

---

## How It Works

1. The workflow checks out the repository and installs `opencode-ai` from npm.
2. The PR diff is fetched via the GitHub CLI and capped at 80 KB.
3. The AI model is selected based on the priority rules above.
4. A minimal `opencode.json` config is written to disable auto-update and sharing.
5. opencode runs in **headless mode** (`plan` agent) with the diff piped via stdin.
6. The AI-generated review is posted as a PR comment.

---

## opencode.json (Project-level Config)

The included `opencode.json` in this repository provides an example project-level configuration:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "autoshare": false,
  "autoupdate": false,
  "instructions": "You are a code review assistant...",
  "model": "anthropic/claude-sonnet-4-5"
}
```

Copy and modify this file to your own project to set a project-specific model or custom instructions. The `model` field here is only a fallback — the workflow's model selection logic takes precedence.

---

## Troubleshooting

**No review comment posted:**
- Check the Actions run log for errors.
- Ensure at least one API key secret or the Copilot fallback is configured.
- Verify `pull-requests: write` permission is not overridden at the org level.

**Authentication error from provider:**
- Double-check the secret name matches exactly (case-sensitive).
- For GitHub Copilot: ensure your account/org has an active Copilot subscription.

**Review is empty or cut off:**
- The diff may have been truncated at 80 KB. Very large PRs may produce partial reviews.
- Consider splitting large PRs or using the `security`/`style` focus for targeted reviews.

**opencode not found:**
- The `npm install -g opencode-ai@latest` step may have failed. Check the Actions log for npm errors.

---

## License

MIT — see [LICENSE](LICENSE).

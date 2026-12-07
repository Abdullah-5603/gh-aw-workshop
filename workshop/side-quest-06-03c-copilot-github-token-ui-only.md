<!-- page-journey: ui -->
<!-- page-adventure: side-quest -->
# Side Quest: Method 2 (UI-only) — COPILOT_GITHUB_TOKEN Secret

> _Optional: this is the GitHub UI-friendly variant of Method 2. Use it when you prefer or need to complete personal-[billing](https://github.github.com/gh-aw/reference/billing/) setup without terminal commands._

This method stores a [fine-grained Personal Access Token](https://github.github.com/gh-aw/reference/auth/#copilot-default) (PAT) as a repository secret named `COPILOT_GITHUB_TOKEN`. The [agentic workflow](https://github.github.com/gh-aw/introduction/overview/) [engine](https://github.github.com/gh-aw/reference/engines/) picks it up automatically.

## :pencil2: Sub-exercise A: Generate the token

Complete **Sub-exercise A: Generate the token manually** in [Method 2](side-quest-06-03b-copilot-github-token.md), including its **Before You Start** prerequisites, then return here to store the secret.

Before you continue:

- [ ] I can see a newly created PAT in my token list
- [ ] I copied the token value before leaving the page
- [ ] I noted the token expiry date

## :pencil2: Sub-exercise B: Store the secret

Open your repository in a new tab so you keep the token page open until the secret is saved.

1. In your repository, open **Settings** → **Secrets and variables** → **Actions**.
2. Click **New repository secret**.
3. Enter the name `COPILOT_GITHUB_TOKEN` (uppercase with underscores).
4. Paste the token value and verify no extra spaces were added before or after the token string.
5. Click **Add secret**.
6. Confirm the secret appears in the list as `COPILOT_GITHUB_TOKEN`.

**Verify:** `COPILOT_GITHUB_TOKEN` appears in the Secrets list — then you can safely close the token tab.

Quick check:

- [ ] The secret name is exactly `COPILOT_GITHUB_TOKEN`
- [ ] The secret now appears in the repository Actions secrets list
- [ ] I closed the token tab only after confirming the secret was saved

## Select the token in your workflow

1. Edit the source workflow and remove `copilot-requests: write`.
2. Commit the source change.
3. Ask the **Agentic Workflows** agent to run `gh aw compile` and commit the updated [lock file](https://github.github.com/gh-aw/reference/glossary/#workflow-lock-file-lockyml).

When `copilot-requests: write` is present, the workflow ignores `COPILOT_GITHUB_TOKEN` for inference.

## :white_check_mark: Checkpoint

- [ ] You generated a new fine-grained PAT and copied it before leaving the token page
- [ ] The token has **Copilot requests: Read-only** under **Account permissions**
- [ ] `COPILOT_GITHUB_TOKEN` exists in **Settings** → **Secrets and variables** → **Actions**
- [ ] `copilot-requests: write` is not present in the source workflow
- [ ] The agent recompiled and committed the updated [lock file](https://github.github.com/gh-aw/reference/glossary/#workflow-lock-file-lockyml)
- [ ] You set a reminder to rotate the PAT before the expiry date
- [ ] You understand when to use Method 1 vs Method 2 (use the [auth overview](side-quest-06-03-copilot-token.md) if needed)

<!-- journey: ui -->
Need a refresher on when to choose Method 2 or how this fits your auth setup? Go back to [Side Quest: Configure GitHub Copilot Authentication](side-quest-06-03-copilot-token.md).
<!-- /journey -->

<!-- journey: ui -->
**Return to:** [Install the gh-aw CLI Extension](06-install-gh-aw.md) | [Write Your First Agentic Workflow](07-your-first-workflow.md)
<!-- /journey -->

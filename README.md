# Sensra AI fix workflow

Sensra lets a team mark what should change on their website. With **Fix with AI on GitHub**, Sensra sends those requests to Claude Code in the team's own
GitHub repository, with their own Claude plan or Anthropic key. Claude Code edits the files, and the change arrives as a pull request that a person reviews and merges.

This repository holds the workflow that does the work: `.github/workflows/fix.yml`. It is a reusable workflow. You don't copy it into your repository.

## How your repository uses it

Sensra gives you a short file to commit as `.github/workflows/sensra-fix.yml`. It looks like this:

```yaml
jobs:
  sensra:
    permissions:
      contents: write
      pull-requests: write
      deployments: read
      statuses: read
    uses: sensra-io/fix-workflow/.github/workflows/fix.yml@<full commit SHA>
    with:
      SENSRA_LINK: "<your website's link id>"
      origin: "https://sensra.io"
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

It calls this workflow at one fixed commit, so the code that runs in your repository changes only when you commit a new SHA. You can read that exact
commit before you do. Sensra starts the file with a `repository_dispatch` event when your team presses Fix with AI, and every job here runs only when the
event carries your file's `SENSRA_LINK`. The file passes two secrets by name, never all of them.
Save one of the two: a token of your Claude plan (from `claude setup-token`) or an API key. If both are saved, the API key is used.

Only use a SHA that Sensra gives you in its setup page. Sensra refuses to start a file pinned to any other commit, so don't let Dependabot or
Renovate bump this line. If your organization allows only selected actions and reusable workflows, add this repository to that list.

## What each job may do

- **test** runs no AI, reads no code and has no permissions. It tells Sensra which of the two secrets is set, never the secret.
- **fix** can only read the repository (`contents: read`) and keeps no git credentials. Claude Code runs with no shell and no web access. It may read and edit
  files inside the checkout only, never `.git`, `.github`, hooks, credential files or build and dependency files, and it can call two Sensra tools: read the
  requests and report on each one. It refuses to start if a symbolic link points outside the repository. A plain step then writes the change as a patch and
  checks it. A change that would be refused is never uploaded.
- **publish** runs no AI. It checks the patch again and refuses one that touches git, CI, hook or credential files or files that build the site or list its
  dependencies (such as `package.json`, a framework's config file or `vercel.json`), adds a symbolic link, a secret, code that reads private settings
  (environment variables), an address on a new host or a long encoded string. Then it pushes the change to a new `sensra/fix-<number>` branch, opens a pull request,
  waits for your preview and tells Sensra.

## Previews run before anyone has read the change

Your host builds the new branch as soon as it is pushed, so the changed code runs before a person has looked at it. The checks above narrow what it can be, but
they can't prove it is safe. Give preview builds no settings or access you would not want new code to have.

Nothing is merged for you. Every change arrives as a pull request a person merges.

The Sensra run token is read from the event file and masked before use. It is never put in `env` or an expression, and it opens only one batch of requests
for at most two hours. Every action this workflow uses is pinned to a full commit SHA.

## Security

Security: see https://sensra.io/security

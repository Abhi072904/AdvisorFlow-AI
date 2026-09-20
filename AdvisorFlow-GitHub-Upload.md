# Publish AdvisorFlow to GitHub

This package is prepared for publication. Downloading or opening it does not push anything or deploy a website.

## Already working in VS Code?

Keep your existing project as your working copy. This archive contains the latest fixed source supplied in the conversation, **not any newer changes made only on your computer**. Do not overwrite your working app, `.env.local`, `.data`, `.git`, or `package-lock.json` just to update the README.

For repository presentation only, copy/merge `README.md`, `GITHUB-UPLOAD.md`, `SECURITY.md`, `CONTRIBUTING.md`, `.github/`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.nvmrc`, `tools/check-staged.mjs`, `tests/repository.test.mjs`, `push-to-github.sh`, and `docs/` as appropriate. Preserve additional existing ignore rules and your own workflows. No application dependency changes are required. The new package description/keywords are optional metadata.

## A new repository from this extracted project

Requires Git, Node.js, and the GitHub CLI (`gh`). On a Mac, Git's command-line tools can be installed with `xcode-select --install`. With Homebrew already installed, install GitHub CLI using `brew install gh`; other installation methods are listed at https://cli.github.com/.

From the folder containing `package.json`:

```bash
bash push-to-github.sh
```

The helper uses your authenticated GitHub account, or starts browser login when needed. It shows the account and destination, then asks for confirmation. It creates a **private** `advisorflow-ai` repository, never an automatic public upload. To use another new name:

```bash
bash push-to-github.sh advisorflow-ai-demo
```

The helper refuses an existing local Git checkout, a nested folder inside another repository, or an existing remote name. It sets the commit identity locally and configures Git to authenticate with GitHub CLI. A staged-file check runs before committing. You are asked to review the filenames before publication. After upload it compares local/remote commit IDs and verifies private visibility.

The helper is not a deployer and does not upload environment files, automatically configure API keys, or guarantee that dependencies are vulnerability-free. Its check does not scan old Git history or inspect screenshot text.

### If GitHub rejects the Actions workflow

For an existing GitHub CLI OAuth login missing the workflow scope:

```bash
gh auth refresh --hostname github.com --scopes workflow
```

Then inspect the remote and retry the appropriate normal push. Do not delete your checkout or force-push. A fine-grained token may need corresponding repository/workflow permissions instead; use credentials approved for the intended repository.

## An existing repository

Use your original checkout, not a newly initialized copy. Review the current branch and remote before staging:

```bash
git status
git remote -v
git branch --show-current
```

After copying only the intended changes into that checkout:

```bash
git add --all
node tools/check-staged.mjs
git diff --cached --stat
```

Read the diff privately as well; do not share it when it includes secrets. Once reviewed:

```bash
git commit -m "Prepare AdvisorFlow documentation and GitHub checks"
git push
```

These instructions assume the branch already has its intended upstream. If it does not, follow Git's message to set the intended upstream after verifying the remote; do not force-push or assume `main` is the correct branch.

If the staged-file check flags `.env.local` or `.data`, remove the flagged paths from the index without deleting your local copies, for example:

```bash
git rm --cached --ignore-unmatch -- .env.local
git rm -r --cached --ignore-unmatch -- .data
```

Review the results before committing. **A `.gitignore` rule does not remove an already-tracked file or erase it from old commits.** Rotate any credential that was exposed; assess historical cleanup separately. The script does not rewrite history.

## Repository About panel

Suggested name: `advisorflow-ai`.

Description:

```text
Academic advising with student and advisor portals, real-time voice assistance powered by OpenAI and LiveKit, graduation pathway planning, and advisor-reviewed outreach.
```

Topics are in [docs/GITHUB-ABOUT.md](docs/GITHUB-ABOUT.md). Leave the website field blank until you have a real deployment URL. Uploading the ZIP file itself is not the same as committing the extracted project files.

No new project license was chosen for you. Review the existing third-party notices and choose the project's licensing terms before promoting it as open source.

## Official references

- [GitHub CLI authentication](https://cli.github.com/manual/gh_auth_login)
- [Create a repository from a local source](https://cli.github.com/manual/gh_repo_create)
- [GitHub CLI Git authentication](https://cli.github.com/manual/gh_auth_setup-git)
- [Ignoring files and untracking existing files](https://docs.github.com/en/get-started/git-basics/ignoring-files)
- [Node.js continuous integration](https://docs.github.com/en/actions/tutorials/build-and-test-code/nodejs)

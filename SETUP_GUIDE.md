# Setup Guide — Shayan's GitHub Profile

This workspace is designed for the special GitHub profile repository:

- **GitHub username:** `shane19shayan17`
- **Repository name:** `shane19shayan17`
- **Profile URL:** https://github.com/shane19shayan17

## 1. Create the special profile repository

1. Sign in to GitHub.
2. Open https://github.com/new.
3. Set the repository name to exactly `shane19shayan17`.
4. Make it **Public**.
5. You can initialize it with a README, or leave initialization unchecked.
6. Click **Create repository**.

GitHub displays a notice that this is a special profile repository. The repository name must match your username exactly.

## 2. Upload this workspace

### Option A — GitHub website (simplest)

1. Open your new `shane19shayan17` repository.
2. Choose **Add file → Upload files**.
3. Upload `README.md`, the `assets` folder, and the `.github/workflows` folder.
4. GitHub's web uploader supports folder drag-and-drop in most desktop browsers. If nested folders are awkward, use Option B.
5. Commit the files to the `main` branch.

Make sure the final repository structure looks like this:

```text
shane19shayan17/
├── README.md
├── assets/
│   └── hero.svg
└── .github/
    └── workflows/
        └── snake.yml
```

### Option B — Git from a terminal

Extract the ZIP, open a terminal in the extracted `shane-github-profile` folder, then run:

```bash
git init
git branch -M main
git add .
git commit -m "Create my GitHub profile"
git remote add origin https://github.com/shane19shayan17/shane19shayan17.git
git push -u origin main
```

If Git asks you to authenticate, complete the GitHub sign-in flow. GitHub does not accept your account password for HTTPS Git operations; use the browser sign-in flow or a Personal Access Token when prompted.

If the repository already contains a README commit, first connect the remote and pull its history:

```bash
git remote add origin https://github.com/shane19shayan17/shane19shayan17.git
git pull origin main --allow-unrelated-histories
```

Resolve any README conflict, then commit and push.

## 3. Enable the contribution-snake workflow

The workflow is already included at `.github/workflows/snake.yml`.

1. Open your repository on GitHub.
2. Go to **Settings → Actions → General**.
3. Under **Workflow permissions**, select **Read and write permissions**.
4. Save the setting.
5. Open the **Actions** tab.
6. Select **Generate contribution snake**.
7. Click **Run workflow** and confirm.
8. Wait for the workflow to finish successfully.

The workflow publishes the generated SVGs to a separate branch named `output`. The README reads the SVGs from that branch.

If the workflow fails:
- Open the failed run and inspect the first red step.
- Confirm the repository is public and the workflow file is on `main`.
- Confirm the workflow has `contents: write` and repository Actions permissions allow write access.
- Re-run it from the Actions tab.

## 4. Check the profile

Open https://github.com/shane19shayan17 and refresh the page.

Some external statistic cards may take a little time to respond. They are hosted by independent services, not by GitHub itself, so occasional rate limits or outages are possible.

## 5. Personalize the featured projects

In `README.md`, find the section named `featured --projects`.

Replace the TODO items with:
- The real public repository URL.
- A concise explanation of what the project does.
- Your role or the engineering problem it demonstrates.

Do not publish private repository details, credentials, API keys, or sensitive competition information.

## 6. Important notes

- The animated hero is the custom SVG at `assets/hero.svg`.
- The typing effect, statistics, streak, activity graph, trophies, badges, and visitor counter are external embeds.
- GitHub README files do not run arbitrary JavaScript. These effects work because they are animated SVGs or externally generated images.
- The snake animation appears only after the workflow completes successfully.
- GitHub statistics are based on the public data available to their respective services; language percentages are repository-size estimates, not a measure of skill.

## Useful official documentation

- Profile README: https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/managing-your-profile-readme
- GitHub Actions permissions: https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication
- GitHub Actions workflow syntax: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions

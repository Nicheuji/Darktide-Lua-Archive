# Publish this local repository to GitHub

The ZIP bundle supplied with this project contains the complete working tree **and its local `.git` history**. No remote repository is configured, and no upload has been performed.

## 1. Create an empty GitHub repository

Create a new repository named `Darktide-Lua-Archive` under your GitHub account. Do not initialize it with a README, license or `.gitignore`, because those files are already present here.

**Visibility:** Keep the GitHub repository private unless and until you have confirmed that making the extracted game files public is permitted by the applicable terms and law or you have permission from the relevant rights holder. The fact that you independently extracted the files does not by itself grant redistribution rights.

## 2. Add the remote and push

Open a terminal in the extracted `Darktide-Lua-Archive` folder and run:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/Darktide-Lua-Archive.git
git push -u origin main
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username. GitHub may ask you to authenticate in your browser.

## 3. Verify the upload

After the push, check that the repository contains `README.md`, `content/`, `core/`, `dialogues/`, `scripts/` and `docs/manifest.csv`. The manifest records the size and SHA-256 digest of every extracted Lua file.

## GitHub Desktop

Alternatively, extract the bundle, open GitHub Desktop, choose **File → Add Local Repository**, select the extracted folder, then use **Publish repository**. Review the visibility setting carefully before publishing.

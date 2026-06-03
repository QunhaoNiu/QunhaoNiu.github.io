# Deploy to GitHub Pages

The public website will not open until the GitHub repository exists and the files are uploaded or pushed.

## Correct GitHub Account

The connected GitHub account detected in Codex is:

```text
QunhaoNiu
```

For a personal GitHub Pages site, create this exact repository:

```text
QunhaoNiu.github.io
```

After deployment, the website URL will be:

```text
https://qunhaoniu.github.io/
```

## Recommended Web Upload Method

1. Open GitHub and sign in.
2. Create a new public repository named `QunhaoNiu.github.io`.
3. Open the repository.
4. Click `Add file` -> `Upload files`.
5. Upload the contents of `github-pages-upload.zip`, or upload these files and folders directly:
   - `.nojekyll`
   - `README.md`
   - `DEPLOY.md`
   - `index.html`
   - `styles.css`
   - `script.js`
   - `robots.txt`
   - `sitemap.xml`
   - `assets/`
6. Commit the upload.
7. Open `Settings` -> `Pages`.
8. Select `Deploy from a branch`.
9. Choose branch `main` and folder `/root`.
10. Wait 1-5 minutes, then open `https://qunhaoniu.github.io/`.

## Command Line Method

GitHub no longer accepts account passwords for `git push`. Use a Personal Access Token when Git asks for a password.

```bash
cd /Users/niuqunhao/Documents/Codex/2026-06-02/new-chat
git push -u origin main
```

When prompted:

- Username: your GitHub login, likely `QunhaoNiu`
- Password: paste a GitHub Personal Access Token, not your account password

## Search Engine Indexing

After the site is online:

1. Add the homepage link to ORCID, Google Scholar, PubMed profiles if available, and UMD profile pages.
2. Submit `https://qunhaoniu.github.io/sitemap.xml` to Google Search Console.
3. Search indexing usually takes several days to several weeks.

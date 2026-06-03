# Qunhao Niu Academic Homepage

Static academic homepage for Qunhao Niu, Postdoctoral Associate in the Department of Animal & Avian Sciences at the University of Maryland.

## Deploy With GitHub Pages

1. Create a GitHub repository named `QunhaoNiu.github.io`.
2. Upload all files in this folder to the repository root.
3. In GitHub, open `Settings` -> `Pages`.
4. Set the source to `Deploy from a branch`, branch `main`, folder `/root`.
5. Wait for GitHub Pages to publish the site.

The default URL will be:

```text
https://qunhaoniu.github.io/
```

If the GitHub username changes, update the URLs in `index.html`, `robots.txt`, and `sitemap.xml`.

## Local Preview

```bash
python3 -m http.server 4173
```

Then open:

```text
http://localhost:4173/
```

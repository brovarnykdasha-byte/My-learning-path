# My Learning Quest

A pixel-art learning path with levels for electronics, making money online and school. One file, no build step.

## Put it online with GitHub Pages
1. Create a new **public** repository on github.com (for example `learning-quest`).
2. Upload everything in this folder, including the hidden `.github` folder, to the `main` branch.
3. Open **Settings → Pages**. Under **Source** choose **GitHub Actions**.
4. Open the **Actions** tab and wait for "Deploy to GitHub Pages" to turn green (about a minute).
5. Your site is at `https://YOUR-USERNAME.github.io/learning-quest/`.

Without the Actions workflow you can instead choose **Source: Deploy from a branch → main → / (root)**.

## Edit the levels
Open `index.html` and change the `WORLDS` list in the script. Each level is `[id, title, "Boss"|"Main"|"Side", description, link, time]`. Keep every `id` unique.

# Bracken Doxies

This repository contains the Bracken Doxies website showcasing available dachshund puppies.

Files of interest:
- `index.html` — Home page
- `puppies.html` — Puppies listing and profiles
- `style.css` — Site styles
- `images/` — Puppy photos

Deployment
----------
This repository is configured to deploy to GitHub Pages via GitHub Actions. A workflow is included at `.github/workflows/deploy.yml` that uploads the site and deploys it when the `main` branch is pushed.

Live site
---------
After a successful push to `main`, the Pages deployment should publish at:

`https://brackendoxies-byte.github.io/brackendoxies/`

If the site does not appear within a few minutes, check the repository's **Actions** tab for the `Deploy to GitHub Pages` workflow run and inspect logs for errors.

Notes
-----
- If the first push requires authentication, run the push commands locally and complete any GitHub login prompts.
- To manually enable Pages (if needed): go to the repository → Settings → Pages and set Source to `main` and folder `/ (root)`.

Contact
-------
If you want me to verify the Actions run or adjust the Pages settings, paste any workflow error logs here and I will help fix them.

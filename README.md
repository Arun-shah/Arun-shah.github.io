# Arun Sah — Personal Portfolio

A responsive, static personal portfolio built with HTML, CSS and vanilla JavaScript for **https://arun-sah.com.np/**.

## Features
- Mobile-first responsive layout
- Real portrait photo stored locally in `assets/`
- Dark/light theme toggle (saved in local storage)
- Project case studies with tech tags and repository links
- Honest skill groupings without arbitrary percentage bars
- Live public repository/profile data from the GitHub REST API
- Interactive terminal with `help`, `about`, `skills`, `projects`, `contact`, `github`, `time`, and `clear`
- Live Nepal time (Asia/Kathmandu)
- Print / Save as PDF resume action
- Contact links using `mailto:` and GitHub
- No build tools or package installation required

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a browser, or use the VS Code Live Server extension.

## Deploy to GitHub Pages
1. Copy the contents of this folder into the root of `Arun-shah/Arun-shah.github.io`.
2. Keep the existing `CNAME` file containing `arun-sah.com.np` if it is already configured.
3. Commit and push to the branch configured for GitHub Pages.
4. In GitHub → Settings → Pages, confirm the deployment source and custom domain.

## Customize
- Replace `assets/arun-sah.webp` with an updated portrait (keep the same filename or update the image path in `index.html`).
- Update project descriptions and repository links in `index.html` as projects evolve.
- Add a LinkedIn link when you have the exact public profile URL.
- A working serverless contact form requires a Formspree / Web3Forms endpoint; this version uses a direct email link so no nonfunctional form is shown.

## Notes
- GitHub data requires an internet connection and may be rate-limited by GitHub's public API. All other sections remain available if the API is unavailable.
- The Resume button opens the browser print dialog; choose **Save as PDF** to create a PDF copy.

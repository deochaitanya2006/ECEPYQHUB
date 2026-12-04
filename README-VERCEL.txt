ECE PYQ HUB — VERCEL DEPLOYMENT
================================
This is a static HTML + CSS + JavaScript website. It does not need React,
Vite, a backend server, environment variables, or a database to deploy.

PROJECT ROOT
------------
The project root is the folder containing all of these:
  index.html
  vercel.json
  css/
  js/
  papers/
  documents/

IMPORTANT: Deploy this project root, not a folder above it.

OPTION A — DEPLOY WITH VERCEL CLI (DIRECT FROM THIS FOLDER)
----------------------------------------------------------
1. Extract the ZIP.
2. Open the extracted project folder in VS Code.
3. Open Terminal > New Terminal. Make sure the terminal is in the folder
   containing index.html and vercel.json.
4. Install the Vercel CLI if it is not installed:
      npm install --global vercel
5. Sign in:
      vercel login
6. Create a preview deployment:
      vercel
7. Deploy to production:
      vercel --prod

OPTION B — DEPLOY THROUGH GITHUB
--------------------------------
1. Extract the ZIP.
2. Create a GitHub repository.
3. Upload/commit the CONTENTS of this project folder to the repository root:
   index.html, vercel.json, css/, js/, papers/, and documents/.
   Do not place the project inside an extra nested folder in the repository.
4. In Vercel, choose Add New > Project and import that GitHub repository.
5. In Build and Output Settings choose:
      Framework Preset: Other
      Build Command: leave blank / override with no command
      Output Directory: .
      Install Command: leave blank
6. Click Deploy.

WHY THESE SETTINGS?
-------------------
The website is already plain HTML, CSS and browser-side JavaScript. There is
no compilation/build step. Vercel should serve index.html and the css/, js/,
papers/ and documents/ files directly from the project root.
The vercel.json file pins the output directory to the project root and adds
basic response-security headers.

AFTER DEPLOYMENT — CHECK THESE URLS
-----------------------------------
- Open the homepage: https://YOUR-DOMAIN.vercel.app/
- Check the stylesheet: https://YOUR-DOMAIN.vercel.app/css/style.css
- Check the JavaScript: https://YOUR-DOMAIN.vercel.app/js/script.js
- Check a Semester III PDF from the PYQ interface.
- Open the syllabus PDF from the Resources section.

COMMON FIXES
------------
- If the homepage is 404: make sure index.html is at the deployed project root.
- If CSS is missing: check that css/style.css exists and the deployed root is
  the folder containing index.html. Keep the link in index.html as
  href="css/style.css".
- If JavaScript is missing: check js/script.js and the deployed root.
- If a PDF is 404: check the exact lower/uppercase spelling of its path. Vercel
  paths are case-sensitive. Keep the papers/ and documents/ folders in the
  deployed project root.
- Do not set the Output Directory to public or dist; this project has neither.

The project includes the 37 Semester III PYQs organised by year and
Summer/Winter session, plus the official RBU ECE 2025–26 syllabus PDF.

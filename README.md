# Aayush Kaushik — Portfolio

A minimal, Apple-inspired personal portfolio website built with plain HTML, CSS, and JavaScript
(no frameworks, no build step — just static files).

## File structure

```
portfolio/
├── index.html              → all page content and sections
├── css/
│   └── style.css           → all styling
├── js/
│   └── main.js              → navbar, scroll animations, form handling
├── assets/
│   ├── images/              → portrait + project placeholder images (SVG)
│   ├── resume/               → put your resume PDF here
│   └── certificates/         → put certificate images/PDFs here
└── README.md
```

## Editing content

Everything is in `index.html` — each section is clearly commented
(`<!-- ================= HERO ================= -->` etc.). To update content:

- **Text**: edit directly inside the relevant section in `index.html`.
- **Portrait photo**: replace `assets/images/portrait-placeholder.svg` with your photo.
  Keep the filename the same, or update the `src` in the Hero section of `index.html`.
- **Project images**: replace the files in `assets/images/` (`project-placeholder-1.svg`, etc.)
  with real screenshots, and update the `href` links on the GitHub/Live Demo buttons.
- **Resume**: add your resume PDF to `assets/resume/` and name it exactly
  `Aayush_Kaushik_Resume.pdf` (see the note file in that folder). The Download Resume buttons
  already point to this filename.
- **Certificates**: add certificate images/PDFs to `assets/certificates/` and link them from
  the Certifications section as you receive them.
- **Contact form**: the form currently only shows a thank-you message (no email is actually sent).
  To make it functional, connect it to a service like [Formspree](https://formspree.io) or
  [EmailJS](https://www.emailjs.com) — both work with static sites and need only a few lines
  of change in `js/main.js` and the `<form>` tag in `index.html`.

## Uploading to GitHub

1. **Create a repository**
   - Go to [github.com/new](https://github.com/new)
   - Name it whatever you like. For the free `username.github.io` hosting shortcut, name it
     exactly `your-username.github.io` (replace with your actual GitHub username).
   - Leave it public, and don't initialize with a README (you already have one).

2. **Upload the files**

   **Option A — using Git (recommended)**
   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/your-username/your-repo-name.git
   git push -u origin main
   ```

   **Option B — using the GitHub website (no command line)**
   - Open your new repository on GitHub
   - Click "Add file" → "Upload files"
   - Drag the entire contents of the `portfolio` folder (index.html, css/, js/, assets/, README.md)
   - Commit the changes

## Hosting it for free with GitHub Pages

1. In your repository, go to **Settings** → **Pages** (left sidebar).
2. Under "Build and deployment" → "Source", choose **Deploy from a branch**.
3. Under "Branch", select **main** and folder **/ (root)**, then click **Save**.
4. Wait 1–2 minutes. GitHub will show a link like:
   - `https://your-username.github.io/your-repo-name/` (regular repo), or
   - `https://your-username.github.io/` (if you named the repo `username.github.io`)
5. Visit that link — your site is live.

Any time you push new changes to the `main` branch, GitHub Pages redeploys automatically
within a minute or two.

## Local preview before uploading

Just double-click `index.html` to open it in your browser, or for a closer-to-production
preview, run a tiny local server from inside the `portfolio` folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

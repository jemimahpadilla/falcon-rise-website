# Falcon Rise Website: Deployment Handoff

Brief for finishing the GitHub upload and putting the site live on Render.

## Project

- **Site:** Falcon Rise Construction, a static website (HTML, CSS, JS, images). There's no build step.
- **Pages:** `index.html`, `about.html`, `services.html`, `projects.html`, `faq.html`, `contact.html`, `privacy.html`, `terms.html`
- **Folders:** `css/style.css`, `js/main.js`, `img/` (images and `building-timelapse.mp4`)
- **Full file list:** see `INDEX.md`
- **Latest complete version:** `falcon-rise-website.zip`

## GitHub

- **Repository:** https://github.com/jemimahpadilla/falcon-rise-website (public, branch `main`)
- **Already uploaded** (older versions): the 6 pages, `INDEX.md`, `css/style.css`, `js/main.js`, and part of `img/` (icons, logos, client photos, certification badges)
- **Not uploaded yet:** the rest of `img/`, including the video, backgrounds, project photos, team photos, the FAQ cutout and the Get Quote cutout
- **Changed since that upload:** all 6 pages, `css/style.css`, and `img/client-5.jpg` to `img/client-8.jpg`
- **New pages:** `privacy.html` and `terms.html`

### Steps
1. Unzip `falcon-rise-website.zip`.
2. Upload all 8 HTML files, `INDEX.md` and `DEPLOY-HANDOFF.md` to the main folder:
   https://github.com/jemimahpadilla/falcon-rise-website/upload/main
3. Upload `style.css` into the css folder:
   https://github.com/jemimahpadilla/falcon-rise-website/upload/main/css
4. Upload `main.js` into the js folder:
   https://github.com/jemimahpadilla/falcon-rise-website/upload/main/js
5. Upload everything in `img/` into the img folder:
   https://github.com/jemimahpadilla/falcon-rise-website/upload/main/img
   - Upload in batches of about 3 MB, and click **Commit changes** after each batch.
   - Files with the same name replace the old ones.
6. Check that the repository has the folders `css/`, `js/` and `img/`, with the 8 pages at the top level.

## Render

1. Go to https://render.com and sign in with GitHub (account `jemimahpadilla`).
2. Click **New → Static Site**.
3. Connect the repository `jemimahpadilla/falcon-rise-website`.
4. Use these settings:
   - **Name:** `falcon-rise-website`
   - **Branch:** `main`
   - **Root Directory:** leave empty
   - **Build Command:** leave empty
   - **Publish Directory:** `.`
5. Click **Create Static Site**.
6. When the deploy finishes, the site is live at `https://falcon-rise-website.onrender.com`. The exact address is shown at the top of the Render page.
7. Every new commit to `main` redeploys the site automatically.

## Checks after it's live

- [ ] All 6 menu pages open, and the Privacy Policy and Terms links in the footer work
- [ ] Images and the hero background load, with no broken image icons
- [ ] The What We're Building video plays, and the button turns into a pause icon
- [ ] The FAQ questions open and close smoothly
- [ ] The Services and testimonial sliders move with the arrows and dots
- [ ] The layout works on a phone, with no sideways scrolling

## Known limits

- **Forms:** the quote and newsletter forms only show a thank-you message and don't send data yet. Render has no built-in form handling, so they need a form service such as Formspree or Web3Forms.
- **Placeholder links:** the footer social links point to `#`.
- **Legal pages:** the Privacy Policy and Terms and Conditions are sample text and should be reviewed by a lawyer before launch.
- **Sample content:** team names, project names, extra FAQ answers, opening hours and some testimonials are placeholder text.

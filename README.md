# Matt's personal website

A plain HTML, CSS, and JavaScript website. It works offline by opening `index.html` directly. There is no install, build step, or server.

## 1. Open it on your computer

1. Open this project folder in Finder (or your file manager).
2. Double-click `index.html`. It should open in your default browser.
3. If you edit a file, save it and refresh the browser page to see the change.

## 2. Personalize the site

Open `index.html` in a text editor. Search for `EDIT ME` to find the bio, skills, projects, experience, and contact details. Replace the sample text with your own. Replace `hello@example.com` and the generic LinkedIn and GitHub links before sharing the site. For each project, replace its `href="#contact"` with your real project URL; update the link's `aria-label` too.

To add your portrait, put an image in `images/` (for example, `portrait.jpg`). In `index.html`, find `images/portrait-placeholder.svg` in the hero section and change it to `images/portrait.jpg`. Update the adjacent `alt` text to describe your photo. You can delete the placeholder SVG once nothing uses it. The project cards currently use CSS color blocks; to use images, add an `<img src="images/your-project.jpg" alt="Describe the project image">` inside each `.project-image` element and adjust its styling in `styles.css`.

Change colors, spacing, and typography in `styles.css`. The color variables are at the top, with dark-mode colors near the end. All fonts are system fonts, so there is nothing to download. `script.js` only updates the copyright year.

The social-sharing image currently points to the placeholder SVG. Before publishing, replace the `og:image` value in `index.html` with a real image. Many social platforms require a full public HTTPS URL for this tag to show a preview; after deployment, use your Netlify site's URL followed by `/images/your-image.jpg`.

## 3. Push to a new GitHub repository

1. Sign in to [GitHub](https://github.com) and choose **New repository**.
2. Name it (for example, `personal-website`). Choose public or private, then create it. Leave GitHub's **Add a README file** option unchecked because this folder already contains one.
3. Open Terminal in this project folder. If needed, run `cd /path/to/this/project-folder` first.
4. Run these commands, replacing `YOUR-USERNAME` and `personal-website` with your choices:

   ```sh
   git add .
   git commit -m "Create personal website"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/personal-website.git
   git push -u origin main
   ```

   This project already has a local Git repository. If `git commit` asks you to set a name or email, follow its instructions, then run the commit and remaining commands again. If `origin` already exists, use `git remote set-url origin https://github.com/YOUR-USERNAME/personal-website.git` instead of `git remote add origin ...`.

For later updates, run `git add .`, `git commit -m "Update website"`, and `git push`.

## 4. Deploy on Netlify

1. Sign in to [Netlify](https://www.netlify.com/) with your GitHub account.
2. Select **Add new project** > **Import an existing project**.
3. Choose **GitHub**, authorize access if asked, and select your new repository.
4. Leave the **Build command** empty. Set the **Publish directory** to the project root (`.`), or leave the field empty if Netlify uses the root by default.
5. Select **Deploy**. Netlify will give you a public site URL.

Every future push to the connected GitHub branch automatically triggers a new Netlify deployment. No `netlify.toml`, package file, or build command is required.

# Rahul Kardile — React Portfolio

A responsive dark-theme React + Vite portfolio based on the supplied resume.

## Run locally
Install a current Node.js LTS release, then open this folder in VS Code and run:
```bash
npm install
npm run dev
```
Open the localhost URL shown by Vite.

## Production build
```bash
npm run build
```
The production output is in `dist/`.

## Deploy to Vercel
1. Create a GitHub repository named `rahul-kardile-portfolio`.
2. In this folder, run:
```bash
git init
git add .
git commit -m "Add Rahul Kardile portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rahul-kardile-portfolio.git
git push -u origin main
```
3. Sign in to Vercel with GitHub and import the repository.
4. Select Vite; build command `npm run build`; output directory `dist`.
5. Deploy and share the generated `.vercel.app` URL.

Review the content and contact links before publishing. The supplied resume PDF and profile photo are included in `public/`. The Download Resume button uses the PDF, and the profile photo appears in the hero section.

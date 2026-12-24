# Hesed Counselling

A website for a counselling practice, with its services, answers to common questions and ways to get in touch.

**Live site:** [thedirtyastro.github.io/hesed-counselling](https://thedirtyastro.github.io/hesed-counselling/)

## Sections

Hero, about, services, why choose us, FAQs, contact form and footer, plus a separate about page.

## Tech stack

Next.js 14, React 18, TypeScript, Tailwind CSS and Formspree for the contact form.

## Run it

```bash
git clone https://github.com/thedirtyastro/hesed-counselling.git
cd hesed-counselling
npm install
npm run dev        # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm start` | Serves the production build |

The build needs internet access, because it downloads fonts from Google.

## Contact form

Messages go through Formspree. To receive them in your own account, replace the form ID in `src/components/contact.tsx`.

## Deploy

A GitHub Actions workflow publishes the site to GitHub Pages when you push to `master`.

## Project structure

```
src/app/           Home page, about page and global styles
src/sections/      Page sections
src/components/    Cards, inputs and the contact form
public/images/     Images and icons
```

# Jagadesh — Portfolio

A responsive developer portfolio built with **React 18**, **Vite**, **Framer Motion**, **Lucide React**, and custom CSS.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages
The Vite base path is configured for `/Portfolio_New/`. Enable GitHub Actions as the Pages build source in **Settings → Pages**. The workflow in `.github/workflows/deploy.yml` builds the app and deploys the `dist` directory whenever changes are pushed to `main`.

## Personalize before publishing
- The hero currently uses a designed initials graphic rather than a portrait. Add your preferred image to `public/profile.jpg` and update the hero in `src/App.jsx` if you want a photo.
- Add a current PDF resume to `public/resume.pdf` and link it from the hero if desired.
- Review project descriptions and status labels so they accurately reflect the latest implementation.
- Verify your LinkedIn URL before sharing the site publicly.

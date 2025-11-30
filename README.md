# LoveBook Hosted — muskuu i'm sorry (Next.js + Firebase)

This project is a complete web app that implements your requested system:
- Editor mode to edit an 8-page flipbook (text, images, videos)
- Save a version → generates a unique view link and a downloadable QR code
- Viewer mode shows a locked view-only flipbook with opening heart animation

## What I built for you (included)
- Next.js frontend (React)
- Firebase (Firestore + Storage) integration (requires your Firebase project)
- QR code generation using `qrcode` npm library
- Flipbook UI using `react-pageflip`

---

## Important: Hosting & Live Site
I cannot deploy to your hosting account automatically. To make a live, hosted website (no-setup from your side), follow these steps or use the **One-click Vercel deploy** instructions below.

### Quick steps to run locally
1. Install dependencies:
```bash
npm install
```
2. Create a Firebase project and enable Firestore and Storage.
3. Copy `env.template` to `.env.local` and fill your Firebase config.
4. Run locally:
```bash
npm run dev
```
Open http://localhost:3000/editor to use the editor, and http://localhost:3000/view/<id> to view saved versions.

### Deploy to Vercel (recommended)
1. Create a Vercel account at https://vercel.com
2. Import this repository (upload the project or push to GitHub)
3. Add environment variables in Vercel (see `.env.local` keys)
4. Deploy — Vercel will provide a live URL.

---

## Files & Notes
- `pages/editor.js` — Editor UI (edit 8 pages, upload images/videos, save)
- `pages/view/[id].js` — Viewer UI (loads saved doc and shows flipbook)
- `lib/firebase.js` — Firebase init (replace config)
- `.env.template` — environment variable template

---

If you want, I can now:
- (A) Provide a hosted demo by deploying to a hosting account if you provide deployment access (not recommended for security)
- (B) Walk you step-by-step to deploy to Vercel and set your Firebase project (I can paste exact env values to fill)
- (C) Customize visuals, animations, or the heart style before you deploy

Choose what you want next.


# Site Name
This project has been personalized for: **muskuu i'm sorry**

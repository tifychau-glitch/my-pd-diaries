# My PD Diaries — Landing Page

The one-page landing site at `mypddiaries.com`. Email capture for the free PD Travel Playbook.

## Files

- `index.html` — the page itself
- `styles.css` — all styling
- `assets/` — for your photo and any other media (currently empty)

## Preview locally

Open the file in your browser:

```bash
open /Users/tiffanychau/Downloads/my-pd-diaries/index.html
```

Or run a local dev server (better for testing):

```bash
cd /Users/tiffanychau/Downloads/my-pd-diaries
python3 -m http.server 8000
```

Then go to http://localhost:8000

## Before going live, do these 3 things

### 1. Add your photo
Drop your portrait into `assets/placeholder-photo.jpg`. Recommended size: 800x1000px (4:5 aspect ratio). If you don't add one, the frame still shows up but empty.

### 2. Hook up the email form
The form action is currently `REPLACE_WITH_BEEHIIV_URL`. Once you set up Beehiiv or ConvertKit:

- **Beehiiv:** Settings → Subscribe Forms → create a form → copy the embed action URL → paste over `REPLACE_WITH_BEEHIIV_URL` in `index.html`.
- **ConvertKit:** Create a form → Embed → copy the HTML form's action URL → same swap.

### 3. Confirm social handles
The footer + YouTube button currently point to:
- youtube.com/@mypddiaries
- instagram.com/mypddiaries
- tiktok.com/@mypddiaries

If any of those handles changed from what we planned, update them in `index.html`.

## Deploy free (pick one)

**Cloudflare Pages** (recommended — free, fast, has analytics)
1. Push the folder to a GitHub repo
2. cloudflare.com → Pages → connect to repo
3. Add custom domain mypddiaries.com → follow the DNS instructions
4. Done

**Netlify** (drag-and-drop, simplest)
1. netlify.com → drag this folder onto the dashboard
2. Add custom domain → follow DNS instructions

**Vercel** (also good)
1. vercel.com → import folder or repo
2. Add custom domain

All three are free for a one-page static site.

## Aesthetic notes

This page matches the locked workwithtiff.com aesthetic: sage/cream editorial, Newsreader serif + Inter sans + Playfair Display italic accent, magazine-style numbered sections, asymmetric hero. So both sites visually read as "by Tiff" without being identical.

Colors:
- `#F1F4F1` background
- `#1F2D26` ink
- `#3E6B4E` accent (buttons, italic accent words)
- `#9FB5A5` muted (section markers, captions)
- `#C7D0C8` borders

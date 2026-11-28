# MOTION setup guide

## Requirements

- Git
- A modern browser
- VS Code (recommended)
- Optional: VS Code Live Server extension or Python 3

No Node.js installation or package manager is required for the current static implementation.

## Run locally

### VS Code Live Server

Open the repository folder, install Live Server, then right-click `index.html` and choose **Open with Live Server**.

### Python local server

```bash
python -m http.server 5500
```

Visit `http://localhost:5500`.

Stop the server with `Ctrl+C`.

## Configure WhatsApp

Open `index.html` and find:

```js
const WHATSAPP_NUMBER='';
```

Enter the business WhatsApp number in international format using digits only. Nigerian example format: `2348012345678`.

Do not include a leading plus sign, spaces, or hyphens. Test the booking flow on a mobile device after setting the number.

## Add vehicle images

Replace the current illustrative image URLs in the vehicle cards with the owner's approved fleet photos. Use compressed WebP or AVIF images where possible. Keep useful alternative text for each image.

See `media/README.md` for asset guidance.

## Deploy

Import the GitHub repository into Vercel with:
- Framework preset: Other
- Build command: empty
- Install command: empty
- Output directory: `.`

The site is static, so there is no build process.

## Pre-launch checklist

- [ ] Confirm the final business name and logo.
- [ ] Add the owner's WhatsApp number.
- [ ] Replace all sample vehicle images.
- [ ] Verify all contact and service information with the owner.
- [ ] Test navigation and layout at phone, tablet and desktop widths.
- [ ] Test the booking form and WhatsApp handoff on a real phone.
- [ ] Confirm Vercel deployment and custom domain settings.
- [ ] Add a privacy notice if the business later collects or stores customer data.

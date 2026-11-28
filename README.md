# MOTION — Asaba Car Rentals

A lightweight, responsive one-page car-rental website for MOTION in Asaba, Delta State, Nigeria.

## Run locally
Open `index.html` in a browser or use VS Code Live Server. This is a static site; no build command is required.

## Before publishing
1. Add the owner's WhatsApp number to `WHATSAPP_NUMBER` in `index.html` (international format, digits only, e.g. `2348012345678`).
2. Replace the sample fleet photos with the owner's actual vehicle photographs.
3. Add a properly licensed hero video at `media/motion-hero-4k.mp4`. The page has a photographic poster fallback if the video is absent.
4. Replace the temporary MOTION identity if the owner chooses another name.

## Admin demo
The footer's ADMIN link opens a demo fleet editor. Demo PIN: `2468`. It only changes images in the current browser and is not secure authentication or shared publishing. A production editor needs authenticated storage and server-side authorization.

## Deploy to Vercel
Import this GitHub repository in Vercel. Framework preset: Other. Build command: leave blank. Output directory: `.`.

## Outstanding business details
WhatsApp number, final brand identity, real vehicle photos, and licensed hero footage are still needed.
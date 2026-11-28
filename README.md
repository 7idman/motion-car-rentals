# MOTION Car Rentals

A responsive one-page car-rental website for a business based in Asaba, Delta State, Nigeria.

The current project is a static website. It requires no framework, package installation, build command, database, or environment variables.

## Quick start

### VS Code

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Install the **Live Server** extension if needed.
4. Right-click `index.html` and select **Open with Live Server**.

### Python

Run this from the project root:

```bash
python -m http.server 5500
```

Open `http://localhost:5500` in your browser. Stop the server with `Ctrl+C`.

## Project structure

```text
motion-car-rentals/
├── index.html
├── README.md
├── SETUP.md
├── .editorconfig
├── .gitignore
├── vercel.json
└── media/
    └── README.md
```

## Before launch

- Replace illustrative vehicle photos with owner-approved fleet photographs.
- Add the owner's WhatsApp number to `WHATSAPP_NUMBER` in the script near the bottom of `index.html`. Use international digits only, for example `2348012345678`, without a plus sign or spaces.
- Confirm the final business name, logo, address, phone number and service details with the owner.
- Confirm that all images and future video assets are licensed for commercial use.
- Test the booking flow on a real phone after adding the WhatsApp number.

The booking form prepares a WhatsApp message. It does not check live vehicle availability, accept payment, or create a confirmed reservation.

## Deploy to Vercel

1. Sign in to Vercel and select **Add New → Project**.
2. Import `7idman/motion-car-rentals` from GitHub.
3. Choose **Other** as the framework preset.
4. Leave the build and install commands empty.
5. Set the output directory to `.` (repository root).
6. Deploy.

The included `vercel.json` provides static-site settings. Pushes to the connected production branch can trigger deployments when automatic deployments are enabled in Vercel.

## Editing

- Markup, styles and client-side behaviour are currently in `index.html`.
- Responsive breakpoints are grouped near the end of its style block.
- Vehicle cards use `data-category` values: `sedan`, `suv` and `utility`.
- Keep private credentials and API keys out of this public repository.

## Current scope and limitations

This is a marketing and enquiry website, not a rental-management platform. It does not currently include a production admin dashboard, shared fleet CMS, customer database, analytics backend, payment processing, or live inventory integration. Those features require a secure backend and owner-approved service accounts.

For detailed local setup and launch checks, see [SETUP.md](SETUP.md).

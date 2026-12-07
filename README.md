∆RY∆N X Session Generator

A Node.js web app for the ARYAN X WhatsApp bot fleet. Supports WhatsApp device pairing through Pairing Code or QR Code and generates short session IDs using the "ARYAN-X~" prefix.

Requirements

- Node.js 20 or newer
- An active WhatsApp account
- MongoDB or PostgreSQL database

Deploy

""Deploy to Heroku" (https://www.herokucdn.com/deploy/button.svg)" (https://www.heroku.com/deploy?template=https://github.com/YOUR_USERNAME/YOUR_REPOSITORY)

""Deploy to Render" (https://render.com/images/deploy-to-render-button.svg)" (https://render.com/deploy?repo=https://github.com/YOUR_USERNAME/YOUR_REPOSITORY)

Run locally

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
npm install
npm start

Open your deployed application to access the pairing and QR login pages.

Available Pages

- "/" — Home page
- "/pair" — Pairing code page
- "/qr" — QR code page
- "/health" — Server health check
- "/session/:id" — Retrieve stored session

Session ID System

Generated sessions use the following format:

ARYAN-X~xxxxxx

Configuration:

SESSION_PREFIX=ARYAN-X~
SESSION_ID_LENGTH=6

Database Support

- MongoDB Atlas
- PostgreSQL
- Neon
- Supabase

Set "DATABASE_URL" in your deployment environment variables before using the pairing service.

Keep Your Session Private

Your WhatsApp session ID and session credentials are private. Never share them publicly. Anyone who obtains valid session credentials may gain access to your linked account.

This project uses Baileys, an unofficial WhatsApp Web library. It is not affiliated with or endorsed by WhatsApp. Use responsibly and follow WhatsApp's terms.

Developer

∆RY∆N X

© 2026 ARYAN X. All Rights Reserved.

# ARYAN Session Generator

A small Node.js web app that pairs a WhatsApp linked device by pairing code or QR code and sends the generated session string to that WhatsApp account.

## Requirements

- Node.js 20 or newer
- An active WhatsApp account

## Deploy

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://www.heroku.com/deploy?template=https://github.com/adev58285-star/Ultra-pair-x/tree/main)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/adev58285-star/Ultra-pair-x/tree/main)

## Run locally

```bash
git clone https://github.com/adev58285-star/Ultra-pair-x/tree/main.git
cd pair-x
npm ci
npm start
```

Open `http://localhost:8000`. The home page supports pairing-code and QR flows. The `/pair` page is also available as a separate pairing-code page.

## WhatsApp Web version

The app uses Baileys 7.0.0. On the first pairing request after startup, it looks up the latest WhatsApp Web version once and reuses that result for the life of the process. If the lookup fails, Baileys' bundled default version is used. The latest upstream version can be incompatible with the installed Baileys protocol definitions; if pairing fails, remove the dynamic override and use the bundled default.

## Keep your session private

The session string is a credential for a linked WhatsApp account. Do not post or share it. Anyone who obtains it may be able to access the linked session.

Baileys is an unofficial library and is not affiliated with or endorsed by WhatsApp. Use it responsibly and follow WhatsApp's terms.

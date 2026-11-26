# TrulyAnon

Anonymous text Q&A and short pitch-shifted voice notes. Built from the MVP spec for Nigerian Gen Z / millennial youth, with 9:16 story export for WhatsApp Status and Instagram Stories.

## Run locally

```bash
cp .env.example .env
npx prisma migrate dev --name init
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), claim a handle, then share `http://localhost:3000/{handle}`.

## MVP surface

- Unique handle + custom prompt + link on/off
- Anonymous text (280 chars) and 15s voice notes
- Client-side filters: Pidgin Robot, Party Pitch, Cyber-Bros, Low-Pass Trap, Ghost, Deep Baritone, High Pitch, Telephone/Lo-Fi
- Inbox, reply, report, archive
- 1080×1920 PNG + short story clip export
- English + Pidgin toxicity screen
- Optional hints (OS, broad region, network class, time window)

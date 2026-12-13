# Xgo Medication Reminder — API

API-ready — works offline as a demo now, connect your own API key to go live. No keys are included. Never put a real key in code or in chat.

## Correct APIs

### Google Calendar API (optional, reminders only)
- **Base URL:** `https://www.googleapis.com/calendar/v3`
- **Auth:** OAuth 2.0 — your own Google account
- **Key / token:** `GOOGLE_CALENDAR_OAUTH_TOKEN (empty — your own token, never in code)`

### Twilio SMS API (optional, carer check-in only)
- **Base URL:** `https://api.twilio.com/2010-04-01`
- **Auth:** Account SID + Auth Token (Twilio account)
- **Key / token:** `TWILIO_ACCOUNT_SID="", TWILIO_AUTH_TOKEN="", TWILIO_FROM_NUMBER=""`

## What you need to supply to go live

- Your own account for that service, your own API key / OAuth token, entered only in your own terminal or config (never in chat, never in code).
- Follow that service's rules and rate limits.

## Honest limits

There is no official public medication / pharmacy API for this app. It does NOT send medical data anywhere, does NOT give medical advice, and does NOT call anyone. A live version would only use your own calendar and your own Twilio account, with the person's consent.

## Google Gemini API (optional)

This product is **Gemini-ready**: it works offline as a demo with no key at all.
Gemini is optional — add the buyer's own key only if they want live AI answers.

- **Base URL:** `https://generativelanguage.googleapis.com/v1beta`
- **Default model:** `gemini-3.8-flash` — 1,048,576 token context, 64,000 token output, multimodal text/image/audio/video in, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Pro option:** `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers.
- **Preview option:** `gemini-3-flash-preview` — $0.50/$3.00 per 1M tokens, 1M context.
- **Endpoint:** `POST /v1beta/models/gemini-3.8-flash:generateContent`
- **Auth:** API key from the buyer's own Google AI Studio account
  (https://aistudio.google.com) — the buyer creates it, the buyer owns it.
- **Env var / config:** `GEMINI_API_KEY` (empty by default) and the `gemini`
  block in `config.example.json`:
  `{"api_key": "", "model": "gemini-3.8-flash", "pro_model": "gemini-3-pro", "endpoint": "https://generativelanguage.googleapis.com/v1beta"}`
- **No key is included.** Never put a real key in code, in config, or in chat.
  The placeholder above is empty on purpose — never invent a key.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

### What Gemini can do

Gemini 3.8 Flash is a multimodal model: text, image, audio and video in, 1,048,576 token context, 64,000 token output, and fast answers. With the buyer's own key in place, it can give
plain-language answers, rephrase things simply, and help draft text.

### Honest limits

Xgo does **not** beat Gemini on raw capability, model size, or scale —
Gemini is built by Google, with far bigger models and infrastructure.
What Xgo offers instead, honestly: a simple offline demo that works with
no key, a one-off price with no subscription, and an app made to help people.
Gemini is a separate Google service with its own terms, pricing, rate limits
and availability; the buyer is responsible for their own key and use.

### What this product does with Gemini

With a key, Gemini can rephrase a reminder in plain, friendly words and help a carer draft a check-in note. It gives no medical advice and no dosage advice.

### Care / safety note

Gemini is optional and the app works offline as a demo without it. No medical
advice is given. No personal data is sent to any API by default — nothing
leaves the device unless the buyer deliberately configures their own key and
chooses to send something, with the person's consent.


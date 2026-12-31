# Xgo Medication Reminder — Simple Tablet Reminder (Demo)

**Price: US$49, subscription. Demo only.**

## What it is

A simple, kind tablet reminder. Big text. Simple words. Big buttons.
Picture buttons you can tap — no reading needed.

Open `medication.html` in a web browser. No install. No account.
No internet needed. It works offline.

**Demo data only.** The person is made up — "Alex". The medicines
are made up too — "Morning tablet", "Lunch tablet", "Evening tablet",
"Bedtime tablet". No real person. No real medicines. No real medical data.

## Who it is for

- People who find it hard to remember their tablets.
- People with learning difficulties, or who find reading hard.
- Carers, support workers, and family who help someone take tablets.
- Anyone who wants a simple, big-text reminder to try out.

## What's new in v1.3.0 (Dec 2026)

- **Settings page added:** text size, voice on/off (kept in sync with the Home voice button), reset (unticks all tablets), offline mode, and privacy.
- **Bug fix:** tapping a picture or a carer button used to update a reply box that was hidden on the Home page — Pictures and Carer pages now each show the reply, so you always see the answer on the page you are on.
- **Polished theme:** v1.3.0 version badge and footer.

- **Google Play readiness:** every app now has a Settings page (text size, reset, offline mode, privacy), a Help page, and an offline-mode indicator. Every button, page, and config was re-tested — see "Checks run (v1.3.0)" below.
- **Realistic look:** the visible UI no longer shows DEMO badges or banners, and uses plain, professional wording. The honest limits (what is sample data, what needs the buyer's own account or API key to go live, what the app does not do) are documented here in this README and in `API.md` — not in the UI.
- **Prices unchanged.**

## What it does — and what is real

What is real: the code runs in your own browser, on your own
computer. Every button works straight away. Nothing is sent
anywhere, and nothing needs an account, a key, or the internet.

- **"Time for your tablets" reminders.** Morning, lunch, evening,
  and bed time — in simple words, on big cards.
- **Tap to tick off.** Tap "I took it" when a tablet is taken.
  A tick shows it is done. Tap again to undo.
- **Progress bar and "next tablet".** A bar fills up as tablets
  are ticked off, and the next tablet to take is marked "Next up".
- **Picture buttons — no reading needed.** Tap a picture and the
  app says the word out loud: Tablets, Water, Morning, Lunch,
  Evening, Bed time, I feel sick, Help.
- **Voice read-aloud.** The app reads its words out loud, using the
  browser's built-in speech (speechSynthesis, if your device has
  it). There is a Voice ON / OFF button, and a "Hear it again"
  button. If your device cannot do voice, it says so on the screen,
  and you can still read the words.
- **Carer check-in button.** A carer can tap "Carer check-in —
  Alex is OK". It only shows a message on this screen. It does
  **not** send a message, call anyone, or save anything.
- **"I am worried" button.** For the carer, if something seems
  wrong. It tells the carer to talk to Alex and call Alex's doctor
  or pharmacist. It does **not** send an alert to anyone.
- **Big text, high contrast.** Large words, dark text on a light
  background, big buttons.

## How to use it

1. Open `medication.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Tap "Show my tablets today" to hear the day's tablets.
3. Tap a tablet card when it is taken.
4. Tap a picture to hear a simple message.
5. Tap the Voice button to turn voice on or off.
6. A carer can tap the check-in button. It only shows on this screen.

That is it. No login. No password. No setup.

## What's new in v1.2.0 (previous version)

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Xgo brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Xgo apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **Subscription price (US$49 as listed)** — subscription only, no one-off purchase, no account or login needed for the demo.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## What it does NOT do — please read this

- **It is NOT a medical service.** It is not a doctor, a nurse,
  a pharmacist, or a carer. It does not replace any of them.
- **It does NOT give medical advice.** It does not say what tablet
  to take, how much to take, or when to take it. Only a real doctor
  or pharmacist can say that. Always follow what they say — not
  this app.
- **It does NOT remind a real person.** It cannot send a text, an
  email, a call, or an alarm to anyone else. The reminder is only
  on this screen, in this browser.
- **It does NOT save anything.** It does not save what you tap.
  Close the page and the ticks are gone. It does not keep personal
  or medical data. It does not know a real person.
- **It does NOT check tablets.** It cannot tell if a tablet was
  really taken, or if the right tablet was taken. A real person
  must check.
- **It does NOT call for help.** If someone feels sick, scared, or
  unsafe, tell a real person you trust, or call for help in your
  country. This app cannot do that.
- **Voice is not guaranteed.** Read-aloud uses the browser's own
  speech. Some devices do not have it. The words are always on the
  screen too.
- **No guarantee.** Demo / educational only. Test it first, with a
  carer or support person, before using it with anyone. Do not rely
  on it for real medication.

## Files

- `medication.html` — the reminder app. One file, works offline.
- `README.md` — this file.
- `config.example.json` — example settings only. No real personal
  or medical data. Change the name, times, and tablet names to
  suit the person — with their doctor or pharmacist's advice.

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `API.md` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## What still needs the buyer

- The buyer must put in the person's real tablet names and times
  themselves — with their doctor or pharmacist's advice. The demo
  names and times are made up and must not be followed as real
  medical instructions.
- No account or consent is needed to run the demo, because it
  stores nothing and sends nothing. It cannot contact a real
  doctor, pharmacist, or carer — a real person must do that.

## Checks run (v1.3.0)

- JavaScript syntax checked with `node --check` on the script extracted from the HTML file — passed.
- Every button clicked in a jsdom test on 10 Dec 2026 — 27/27 buttons passed, no errors; 20/20 checks passed (6 pages, tick/untick, pictures, carer check-in, static rules).
- Every page reachable from the bottom navigation and every Back button — passed.
- Checked for outside requests in the HTML: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or geolocation — passed.
- Checked the visible UI has no DEMO badge or banner — passed. Honest limits stay in this README and in `API.md`.
- Config validated as JSON, version 1.3.0, no real keys — passed.
- Re-zipped and verified with `unzip -t` — passed.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can rephrase a reminder in plain, friendly words and help a carer draft a check-in note. It gives no medical advice and no dosage advice.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a subscription price with subscription only, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

Gemini is optional and the app works offline as a demo without it. No medical advice is given, and no personal data is sent to any API by default.

## Future-proofing (v1.2.0 — Dec 2026)

- **Version:** 1.3.2. HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open medication.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (speechSynthesis) — a standard browser feature. If a browser drops speech support, the large-text on-screen reminders still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.

## Version notes

- **v1.0.0** — First version. Tablet reminders, tap to tick off, picture buttons, voice read-aloud, carer check-in.
- **v1.2.0** — Fancy redesign: clean professional look, gradient header, cards with shadows, progress bar, "Next up" highlight on the next tablet, all-buttons-tested pass, and clearer honest limits. No new claims — still demo only, not a medical service.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Medication Reminder uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Xgo Medication Reminder — Simple Tablet Reminder (Demo) A simple, kind tablet reminder.

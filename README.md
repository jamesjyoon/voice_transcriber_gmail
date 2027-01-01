# Speak & Send — speech to text in 40+ languages

An iPhone-friendly web app that turns speech into text and sends it by Gmail, text message or the share sheet.

**Open it:** https://jamesjyoon.github.io/voice_transcriber_gmail/

## Languages
41 languages and regional variants, including English (US/UK/AU/IN), Spanish (Spain/Mexico/US), Chinese (Simplified/Traditional), Cantonese, French (France/Canada), Korean, Japanese, German, Italian, Portuguese (Brazil/Portugal), Russian, Ukrainian, Arabic, Hebrew, Hindi, Vietnamese, Thai, Indonesian, Malay, Turkish, Dutch, Polish, Swedish, Danish, Norwegian, Finnish, Greek, Czech, Slovak, Hungarian, Romanian, Croatian and Catalan.

Tap a tab to switch, or **All** to search the full list — languages you pick are added to the tab row. Each language must be supported by your iPhone's dictation (Settings → General → Keyboard → Dictation Languages).

## Install on iPhone
1. Open the link in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Tap the red button and allow the microphone.

## Features
- Live speech-to-text (uses the browser's built-in speech recognition)
- **Gmail** — opens the Gmail app (or Gmail on the web) with the transcript filled in; never uses the default Mail/Outlook app
- **Text** — opens Messages with the transcript filled in
- **Translate** — shows a live translation into 33 languages under the transcript (updates as you speak); listen to it, copy it, or open it in Google Translate. "Include when sending" adds the translation to Gmail, Text and Share. Translations come from the free MyMemory service (about 5,000 characters a day per device); the text is sent to MyMemory to translate it.
- **✨ AI tools** — *Polish* (fix grammar, punctuation and filler words), *Summarize* (gist, key points, action items), *Turn into an email*, and *Translate with AI* (also the ✨ button in the translation panel), with a tone choice. Replace the transcript, add the result below it, or copy it. AI tools are for **Pro** subscribers: they unlock them with a Pro code.
- **↩ Reply to an email** (Pro) — paste an email you received; *Explain* tells you what it says in your language; say your answer and *✨ Reply* writes a finished reply in the email's language, then opens Gmail with the address and "Re: subject" filled in. Pasted emails open as a new Gmail message; with Gmail connected (below), you pick the email from your inbox and the reply is sent in the same conversation.
- **💬 Translated chat** (Pro to start, free to join) — ✨ › *Start a translated chat*, then text someone the link. They open it in any browser, pick a name and language, and each person speaks or types in their own language. Messages are deleted when the chat ends or 24 hours after the last one. While the app is open but the chat isn't, a bar shows unread messages; there are no notifications when the app is closed. Limits are `CHAT_DAILY_CHARS` and `CHAT_ROOMS_PER_DAY` in the server's `wrangler.toml`.
- **Share** — share sheet (KakaoTalk, WhatsApp, Notes…)
- Editable transcript, saved on the device
- Korean romanization toggle (letter-by-letter Revised Romanization)

If the mic button is greyed out in the Home Screen app, open the link in Safari, or use the keyboard's 🎤 dictation key.

## Pro waitlist & tip jar (setup)
The ★ **Pro** button opens a waitlist sign-up (email + which features + what price feels fair) and a "Buy me a coffee" tip button. It stays hidden until you add your links.

1. **Waitlist:** create a free form at [formspree.io](https://formspree.io) and copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`). Sign-ups arrive in your Formspree dashboard and by email.
2. **Tip jar:** create a page at [buymeacoffee.com](https://buymeacoffee.com) or [ko-fi.com](https://ko-fi.com) and copy its link.
3. In `index.html`, paste them into the settings block near the top of the script:
   ```js
   const CONFIG = {
     WAITLIST_URL: 'https://formspree.io/f/abcdwxyz',
     TIP_URL: 'https://buymeacoffee.com/yourname'
   };
   ```
You can preview the Pro screen before setup by opening the app link with `#pro` at the end.

After someone sends 5 transcripts, a small dismissible "Enjoying Speak & Send?" bar appears once. When the free daily translation limit runs out, the message also points to Pro.

## AI tools (setup)
The ✨ AI features run on the same Cloudflare Worker as the iPhone app (`server/` in [voice_transcriber_ios](https://github.com/jamesjyoon/voice_transcriber_ios)), so your Claude API key never appears in this page. Until it's connected, the AI menu says the tools are "coming to Speak & Send Pro" and points to the waitlist.

1. Deploy the Worker (steps in the voice_transcriber_ios README, section 3). `WEB_ORIGINS` in its `wrangler.toml` must include `https://jamesjyoon.github.io`.
2. Paste the Worker address into `CONFIG.AI_URL` in `index.html`, e.g. `AI_URL: 'https://transcribe-api.yourname.workers.dev'`, and push.

**Pro only.** The AI tools work only with a valid Pro code; everyone else sees them locked (🔒 Pro), and tapping one opens the Pro screen. If you later want visitors to get a taste, set `WEB_FREE_PER_DAY` in `wrangler.toml` to e.g. `"3"` free tries a day (capped overall by `WEB_FREE_DAILY_CHARS`).

**Connect Gmail (optional):** lets Pro users pick an email from their inbox and send the reply in the same conversation. The page talks to Google directly; no server changes are needed.

1. In [Google Cloud Console](https://console.cloud.google.com), create a project, then enable the **Gmail API** under *APIs & Services › Library*.
2. Under *Google Auth Platform*, choose **External**, fill in the app name and your email, and keep the publishing status on **Testing**. Under *Audience › Test users*, add each Gmail address that may use it (up to 100).
3. Under *Data Access*, add the scopes `gmail.readonly` and `gmail.send`.
4. Under *Clients*, create an OAuth client of type **Web application**. Authorized redirect URI, exactly: `https://jamesjyoon.github.io/voice_transcriber_gmail/`
5. Copy the client ID (ends in `.apps.googleusercontent.com`; it isn't secret) into `CONFIG.GOOGLE_CLIENT_ID` in `index.html` and push.
6. Open the app once with `#gmail` at the end of the address on each device that should have it. Other visitors keep the paste box. In Testing, Google shows an "unverified app" warning: tap *Continue*.

To open it to everyone, submit the app for Google's verification. Reading mail is a "restricted" permission, so Google also requires a yearly third-party security assessment, usually paid. Once approved, set `GMAIL_PUBLIC: true`.

**Selling Pro (automatic Stripe checkout):** the Pro screen shows "★ $29.99 / year" and "$4.99 / month" buttons (prices in `CONFIG.PRICES`). They open Stripe's secure checkout. After paying, the visitor comes straight back with Pro turned on, and is shown their Pro code to use on other devices. "Manage subscription" opens Stripe's page to cancel or change card. When a subscription ends, Pro switches off within about 6 hours. Setup is in the voice_transcriber_ios README ("Sell Pro on the website with Stripe").

**Hand-made codes** (for friends and testers): save them on the server as one comma-separated secret, then give them out; they're entered under ★ Pro › "Have a Pro code?".
```bash
npx wrangler secret put WEB_PRO_CODES
```

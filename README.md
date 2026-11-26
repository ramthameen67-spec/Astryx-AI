# Astryx

A single-file AI chat app powered by Google Gemini. Open `Astryx.html` in a browser and start chatting. There is no server, no build step and nothing to install.

## Getting started

1. Open `Astryx.html` in your browser (or host it anywhere that serves static files).
2. Sign in and pick a nickname.
3. Tap the **key** in the top right and add your own Gemini API key.
4. When the key shows **Connected To API** in green, you're ready to chat.

Astryx has no built-in key, so you need to add your own before it can reply.

## API keys

Get a free Gemini API key at <https://aistudio.google.com/apikey>.

- Add up to **3 keys**. If one is rejected or hits its rate limit, Astryx automatically switches to the next.
- Each key is checked with Google when you save it.
- The top-right status shows **Not Connected** (red) or **Connected To API** (green).
- Keys are stored only in your browser's local storage on this device, per signed-in account. Logging in with a different account means adding keys again.
- Manage keys any time from the key button or from **Settings > API keys**.

## Features

- **Multiple models:** Astryx 4 Carbon, 4 Antigravity, 3.8 Flash, 3.5 Flash Lite and 3.1 Flash-Lite. Pick one from the chip in the composer, or set a default in Settings.
- **Automatic fallback:** if a model fails, Astryx retries and then tries the next model in line.
- **Faster version offer:** if a reply takes more than 3 minutes, you can switch to the quickest model.
- **Web search:** answers can use Google Search and show their sources.
- **Attachments:** images, PDFs and text or code files (up to 18 MB each), plus camera capture.
- **Voice to text:** dictate a message; it is cleaned up and spoken lists become bullet points.
- **Code cards:** code in replies appears as a card you can download, and HTML or JavaScript can be run in a sandboxed preview.
- **Projects:** group related chats and give Astryx standing instructions for them.
- **Chat history:** saved on your device, with a side menu for switching and deleting chats.

## Privacy

- Chats, projects, settings and API keys are saved in your browser's local storage. Nothing is stored on a server by Astryx.
- Messages and attachments are sent directly from your browser to Google's Gemini API using your key.
- **Settings > Delete all chats** clears your chat history. **Remove** on a key slot deletes that key.

## Optional configuration

At the top of the script in `Astryx.html`:

```js
const CONFIG = {
  discordClientId: ''   // optional: enables real Discord sign-in
};
```

Google sign-in needs a free Google OAuth client ID, which the app prompts you for. Add your site's URL under Authorized JavaScript origins in Google Cloud Console.

## Troubleshooting

- **Not Connected:** add a key from the key button.
- **"Google rejected your API key":** the key may be expired, restricted or out of quota. Replace it or add a second one.
- **"Could not reach Google":** check your network, or whether an ad blocker is blocking requests to `generativelanguage.googleapis.com`.
- **Quota or rate limit reached:** wait a minute or add another key.
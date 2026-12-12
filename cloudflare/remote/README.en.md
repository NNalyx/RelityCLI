# RelityCLI phone access

[Русский](README.md)

Deploy the Worker in your own Cloudflare account. Your phone opens it in Safari or Chrome and RelityCLI connects from your Mac. Keep RelityCLI and the model running on the Mac to receive replies and view live activity.

## First-time setup

1. On the Mac, open **RelityCLI → Settings → Integrations → Phone access**. Expand **Set up Cloudflare Worker** and generate the Worker key. RelityCLI fills in the key and copies it to the clipboard. Keep the settings open until you save.
2. Open the Cloudflare deploy link from the settings. Sign in or create a Cloudflare account. If Cloudflare asks for a Git account, choose **New GitHub connection** and authorize it.
3. Cloudflare may return you to the repository picker after you sign in or connect GitHub. If it asks you to repeat the step, choose **Clone a public repository via Git URL**, paste `https://github.com/NNalyx/RelityCLI/tree/main/cloudflare/remote`, and select **Continue**.
4. Choose a Worker name. You can choose **Create private Git repository** for your copy. Paste the key from RelityCLI into **JARVIS_HOST_KEY**, leave **Build command** blank, set **Deploy command** to `npx wrangler deploy`, and select **Deploy**.
5. Copy the deployed HTTPS URL on `workers.dev`. If Cloudflare skipped the key field, add **JARVIS_HOST_KEY** as a **Secret** under the Worker's **Settings → Variables and Secrets**.
6. On the Mac, paste the URL into **Worker address**, enable automatic connection when RelityCLI starts, and save. The key on the Mac must match the Cloudflare secret.
7. Wait until the Worker is connected. Show the QR code, scan it with your phone, and open the result in a regular browser tab. Bookmark the URL. The code is valid for three minutes and can be used once. The browser saves a phone key that can renew its session cookie. If browser site data is cleared or access is revoked, pair again on the Mac.

For a local clone, run `npx wrangler deploy` in this folder, then `npx wrangler secret put JARVIS_HOST_KEY`.

## Chats from your Mac

Enable chat sync in RelityCLI on the Mac to open the adaptive desktop interface on your phone. Use the top-left button to open the chat drawer. You can see which chat is active, the context meter, the plan, the activity line, and file changes. Tap the activity line for details. A counter marked **≈** is an estimate. Reading a chat on the phone leaves the selected chat on the Mac as it was. With sync disabled, the phone provides a separate text chat.

To submit tasks from the synced chat, enable agent execution from the phone. RelityCLI uses the model and tools selected on the Mac. Voice features and Mac settings are available in the desktop app.

## Updating an existing Worker

From the full project clone, run `python3 cloudflare/remote/build-phone-ui.py`. Copy the updated `worker.mjs` and `public/` into your Worker repository and wait for its deployment. Keep the same Worker, address, and secret. Update and restart RelityCLI on the Mac and reload the bookmarked address on the phone. Pair again if the old pairing was already lost or you changed the Worker address.

## Data access

RelityCLI sends saved chat history, attachments, and displayed activity to the phone when sync is enabled. The Worker relays messages over HTTPS and stores hashes of the invitation and session, plus the phone's public key. The private key stays in the phone's browser. Cloudflare terminates HTTPS, so synced chats pass through the Worker as readable content. The Mac and phone do not have end-to-end encryption. Keep the Worker key out of screenshots and links. Revoke access from the Mac if you lose your phone.

The relay accepts chat actions. If agent execution is enabled, a chat instruction can invoke the same file and system tools available to the agent on the Mac. Enable it only for your own phone.

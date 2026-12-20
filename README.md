# MK AI Studio — Web/PWA v1

A responsive, dark Liquid Glass-style creator workspace with Myanmar, English and Thai UI.

## Included
- AI Recap prompt workflow (Gemini text generation from pasted plot/transcript)
- Script generation
- Transcript translation / subtitle text generation
- Audio file preview and dubbing-script workspace (not AI voice generation)
- Local project history
- Free plan and Premium placeholder
- Gemini API key setting (stored in current browser localStorage)
- PWA manifest and service worker

## Deploy free
### GitHub Pages
1. Create a GitHub repository and upload the contents of this folder to the repository root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose `main` and `/ (root)`, then Save.
5. Wait for the published URL shown in Pages settings.

Alternative: import the repository into Cloudflare Pages and select no build command with output directory `/` (repository root).

## Use
Open the HTTPS site, go to Settings, add your Gemini API key from https://aistudio.google.com/apikey, then use AI Recap, Script Studio or Subtitle Studio.

## Important limitations
- This is a static frontend/PWA prototype. It does not process uploaded movie video into a recap. Recap currently uses text supplied by the user (plot, notes or transcript).
- Audio upload is for local preview only. Speech-to-text and AI voice dubbing need a speech/voice provider and backend.
- Premium is a UI placeholder. No payment collection or account entitlement is implemented.
- Gemini API key is saved in browser localStorage. This is acceptable only for personal testing on a trusted device; it is not secure for a public multi-user service. For production, route requests through a backend and protect keys with server-side secrets, authentication, quotas and abuse controls.
- Gemini free-tier availability, model access, rate limits and pricing are controlled by Google and may change. Check Google AI Studio / Gemini API terms.
- Google Fonts are loaded from the internet; the rest of the app can be cached by the service worker after first visit.

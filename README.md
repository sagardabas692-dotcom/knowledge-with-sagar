# Knowledge with Sagar — UPSI Preparation PWA

A secure, installable Progressive Web App (PWA) for UPSI exam preparation featuring:
- Bilingual support (**Hindi / English / Both**) & **Dark/Light** mode
- **4 Subjects × 120 Questions** practice sets with explanations
- **10 Full Mock Tests** (120 Qs, 2-hour countdown timer, instant result analytics)
- **50 Curated Practice Videos** with search & subject filter
- **40 Printable PDF Sets** (10 per subject × 120 Qs with answer key)
- **Sagar AI Assistant** (Backend Proxy `/api/chat` or Session-Only Gemini API Key)
- Security hardened (CSP, XSS escaping, safe YouTube URL validation, rate limiting)

## GitHub Pages pe Upload kaise karein
1. GitHub par ek naya public repository banayein (e.g. `knowledge-with-sagar`).
2. **Add file → Upload files** par click karke is ZIP ke andar ki saari files (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) upload karein.
3. **Commit changes** dabayein.
4. **Settings → Pages** mein jaakar Branch `main` aur folder `/ (root)` select karke **Save** karein.
5. 1–2 minute mein aapka live link ready ho jayega: `https://<username>.github.io/knowledge-with-sagar/`

## Android APK kaise banayein
1. Live GitHub Pages link copy karein.
2. [PWABuilder](https://www.pwabuilder.com/) par link paste karein.
3. **Package for Stores → Android** se apna `.apk` download karein.

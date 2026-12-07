# Project memory

## Product intent & audience

- Primary purpose: download-link redirector for the "BGS app" (Banca Generali application). Visitors hitting `/mac`, `/windows`, `/android` are 302-redirected to GitHub Releases downloads.
- Main page remains intentionally blank/white; OG image is white so social previews render blank.
- Audience: app users downloading desktop/mobile builds (macOS .dmg, Windows x64 .exe, Android .apk).
- Deployment: custom domain `bgsapplication.com` (user-owned; connected via Bolt project settings / DNS config outside code).

## Brand personality & voice

- Minimalist utility: no visible copy or branding; the blank page is deliberate, not a placeholder.

## Visual design & UX direction

- Page stays fully blank/white — do not re-add template content.
- Fallback redirect pages (HTML meta/JS redirect) exist in `public/` for hosts without `_redirects` support; they redirect immediately, no UI needed.
- Stack (per `.bolt/prompt`): Vite + React (JSX), Tailwind CSS, lucide-react, `@/` alias.

## Decisions, constraints & rationale

- Redirects implemented two ways: `_redirects` file (302, works on Netlify-like hosts) + HTML fallback pages in `public/` for compatibility.
- 302 (temporary) chosen explicitly by user, not 301.
- Download URLs are hardcoded GitHub Releases links with version numbers baked in (BGS 0.2.13 mac/win, Banca-Generali 0.2.15 android) — must be updated manually on each release.
- Live URLs become `bgsapplication.com/mac|/windows|/android`; domain setup done via Bolt hosting settings (CNAME/ALIAS to `site-dns.bolt.host`), not in code.

## Open questions & assumptions

- Version bump workflow: manual edit or centralized/config-driven release links?
- Should the blank main page eventually offer platform-detection links or stay blank?
- OG title/description metadata: keep default, blank, or brand as "bgsapplication.com"?
- DNS setup confirmed by user? Propagation/verification status of `bgsapplication.com` not yet confirmed.
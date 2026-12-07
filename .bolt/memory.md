# Project memory

## Product intent & audience

- Download-link redirector for the "BGS app" (Banca Generali application). Main page intentionally blank/white; OG image is plain white.
- Redirect routes (302) now live under `/download/...`: `/download/mac` (.dmg), `/download/windows` (x64 .exe), `/download/android` (.apk). Old `/mac`, `/windows`, `/android` routes were removed.
- Audience: users downloading desktop/mobile builds (macOS .dmg, Windows x64 .exe, Android .apk).
- Deployment: custom domain `bgsapplication.com` (connected via Bolt hosting settings / DNS, outside code).

## Brand personality & voice

- Minimalist utility: no visible copy or branding; blank page is deliberate.

## Visual design & UX direction

- Main page stays fully blank/white — do not re-add template content.
- Fallback redirect pages (HTML meta/JS) exist in `public/` for hosts without `_redirects` support; immediate redirect, no UI.
- Stack (per `.bolt/prompt`): Vite + React (JSX), Tailwind, lucide-react, `@/` alias.

## Decisions, constraints & rationale

- Redirects implemented two ways: `_redirects` file (302, Netlify-like hosts) + HTML fallback pages in `public/`.
- 302 (temporary) chosen explicitly by user, not 301.
- Download URLs hardcoded with version numbers baked in (BGS 0.2.13 mac/win, Banca-Generali 0.2.15 android) — manual updates per release.
- Route migration to `/download/...` was a user-requested change; old routes intentionally not kept as aliases — shared links to old paths will break.

## Open questions & assumptions

- Version bump workflow: manual edit or config-driven release links?
- Should the blank main page eventually offer platform-detection links or stay blank?
- OG title/description metadata: keep default, blank, or brand as "bgsapplication.com"?
- DNS setup/propagation status of `bgsapplication.com` not yet confirmed by user.
- Whether old `/mac` etc. routes should be restored as permanent redirects to the new `/download/...` paths.
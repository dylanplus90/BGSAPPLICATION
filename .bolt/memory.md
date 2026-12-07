# Project memory

## Product intent & audience

- Blank white page (no text/elements) with a white OG image for social sharing; purpose/audience not yet stated.

## Brand personality & voice

- Minimalist to the extreme: pure blankness, no copy or visual identity yet.

## Visual design & UX direction

- Page is intentionally fully blank/white — no content, no components.
- `og:image` meta points to a white image so link previews render blank/white on social platforms.
- Stack (from `.bolt/prompt` constraints): Vite + React (JSX), Tailwind CSS, lucide-react, `@/` alias to `src/`.

## Decisions, constraints & rationale

- User explicitly requested a blank page and white OG image; all default template content was removed.
- Keep the minimal setup until user adds direction; avoid re-adding template content.

## Open questions & assumptions

- Is the blank page a temporary starting point before real content/design is requested?
- Should OG title/description metadata stay default, or also be blanked later?
- Any desired page background/brand color once content arrives (currently white)?
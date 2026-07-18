# Workflow

Notes on how `mantso-tsiu-portfolio.html` was built and checked.

## Correctness

This sandbox has no network access, so there was no `npm install`, no bundler,
and no live browser to actually load the page in. Verification had to be
static instead of visual:

- Extracted the inline `<script>` block and ran `node --check` on it to
  confirm valid JS syntax.
- Parsed the embedded `RESUME` object with `JSON.parse` to confirm it's
  well-formed and re-counted derived totals (43 certifications, 5 projects,
  2 experience entries) against the source document.
- Cross-referenced every `getElementById`/`querySelector` call in the script
  against the actual `id`/`class` attributes in the markup, and balanced
  CSS `{}` and HTML tag counts by hand.
- All content renders from one `RESUME` object rather than being hand-typed
  into HTML repeatedly — one source of truth per fact, so a title or code
  can't drift between where it's defined and where it's displayed. This
  approach also caught a real bug during an earlier revision: the Google and
  Cybersecurity certification titles didn't match the source document. Once
  found, both groups (titles and credential codes) were corrected directly
  against the original doc.

## Accessibility

Every interactive element is a real `<button>`, or a `div` with
`role="button"`, `tabindex`, and a `keydown` handler for Enter/Space — not a
bare `onclick` div. `prefers-reduced-motion` is checked once at load and
respected throughout: it disables the hero pointer-tilt listener, the card
entrance animation, and the status-dot pulse. Focus-visible outlines are
defined globally, and flip cards carry an `aria-label` describing both the
title and (if present) the credential code, so screen-reader users get the
back-of-card content without needing to trigger the flip.

**Known gap:** the contact modal closes on backdrop click but not on Escape —
worth adding.

## Edge Cases

Certification items with no credential code fall back to "Verified
credential" instead of rendering blank. Long codes (40+ characters) use
`break-all` and small mono type so they wrap inside a ~72px card rather than
overflowing it. The bento grid defines explicit `grid-template-areas` per
breakpoint (3/2/1 columns) instead of relying on auto-placement, so nothing
reflows unpredictably at odd widths. The agent ignores empty/whitespace-only
submissions and returns a scoped fallback for unmatched questions rather than
going silent.

## Review Effort

Everything above is static analysis, not a rendered check. Before treating
this as final, it's worth an actual browser pass — particularly the
certification grid at the 480px/800px breakpoints, and the hero tilt on a
real touchscreen (it's pointer-event based, which should degrade gracefully
but hasn't been physically tested).

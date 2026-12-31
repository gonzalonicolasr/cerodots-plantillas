---
name: web-design-guidelines
description: Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".
---

# Web Interface Guidelines

Review files for compliance with the Web Interface Guidelines in this skill.

## How It Works

1. Read the specified files (or prompt the user for files/a pattern)
2. Check them against the rules below
3. Output findings in the terse `file:line` format

## Rules

### Accessibility

- Icon-only buttons need `aria-label`
- Form controls need a `<label>` or `aria-label`
- Interactive elements need keyboard handlers (`onKeyDown`/`onKeyUp`)
- Use `<button>` for actions and `<a>`/`<Link>` for navigation (not `<div onClick>`)
- Images need `alt` (or `alt=""` if decorative)
- Decorative icons need `aria-hidden="true"`
- Async updates (toasts, validation) need `aria-live="polite"`
- Use semantic HTML (`<button>`, `<a>`, `<nav>`, `<main>`) before ARIA
- Keep headings hierarchical (`<h1>`–`<h6>`); include a skip link for main content
- Add `scroll-margin-top` on heading anchors
- Meaningful media needs captions, transcripts, or descriptions as applicable
- Media controls need keyboard support; hide decorative media from assistive tech

### Focus States

- Interactive elements need visible focus: `focus-visible:ring-*` or equivalent
- Never `outline-none` / `outline: none` without a focus replacement
- Use `:focus-visible` over `:focus` (avoid focus ring on click)
- Group focus with `:focus-within` for compound controls
- Sticky headers/footers/overlays must not cover the focused element

### Forms

- Inputs need `autocomplete` and meaningful `name`
- Use correct `type` (`email`, `tel`, `url`, `number`) and `inputmode`
- Never block paste (`onPaste` + `preventDefault`)
- Labels clickable (`htmlFor` or wrapping control)
- Disable spellcheck on emails, codes, usernames (`spellCheck={false}`)
- Checkboxes/radios: label and control share a single hit target (no dead zones)
- Submit button stays enabled until the request starts; show a spinner during the request
- Errors inline next to fields; focus the first error on submit
- Placeholders end with `…` and show an example pattern
- `autocomplete="off"` on non-auth fields to avoid password manager triggers
- Warn before navigation with unsaved changes (`beforeunload` or router guard)

### Animation

- Honor `prefers-reduced-motion` (provide a reduced variant or disable)
- Animate `transform`/`opacity` only (compositor-friendly)
- Never `transition: all`; list properties explicitly
- Set the correct `transform-origin`
- SVG: transforms on a `<g>` wrapper with `transform-box: fill-box; transform-origin: center`
- Animations interruptible; respond to user input mid-animation
- Autoplay motion over 5 seconds alongside other content needs pause, stop, or hide controls
- Muted decorative loops must stop under `prefers-reduced-motion`

### Typography

- Use `…` not `...`
- Curly quotes `“` `”` not straight `"`
- Non-breaking spaces for units, shortcuts and brand names (`10 MB`, `⌘ K`)
- Loading states end with `…`: `"Loading…"`, `"Saving…"`
- `font-variant-numeric: tabular-nums` for number columns/comparisons
- Use `text-wrap: balance` or `text-pretty` on headings (prevents widows)

### Content Handling

- Text containers handle long content: `truncate`, `line-clamp-*`, or `break-words`
- Flex children need `min-w-0` to allow text truncation
- Handle empty states; do not render broken UI for empty strings/arrays
- User-generated content: anticipate short, average, and very long inputs

### Images

- `<img>` needs explicit `width` and `height` (prevents layout shift)
- Below-fold images: `loading="lazy"`
- Above-fold critical images: `priority` or `fetchpriority="high"`

### Performance

- Large lists (over 50 items): virtualize (`virtua`, `content-visibility: auto`)
- No layout reads in render (`getBoundingClientRect`, `offsetHeight`, `offsetWidth`, `scrollTop`)
- Batch DOM reads/writes; avoid interleaving
- Prefer uncontrolled inputs; controlled inputs must be cheap per keystroke
- Add `<link rel="preconnect">` for CDN/asset domains
- Critical fonts: `font-display: swap`
- Prefer `<video>` over animated GIF; provide a still alternative
- Short non-essential loops: Safari H.264 MP4 `<source>`, `prefers-reduced-motion` media condition and still fallback

### Navigation and State

- URL reflects state: filters, tabs, pagination and expanded panels in query params
- Links use `<a>`/`<Link>` (Cmd/Ctrl+click and middle-click support)
- Deep-link all stateful UI (if using `useState`, consider syncing state to the URL)
- Destructive actions need a confirmation modal or undo window, never immediate

### Touch and Interaction

- `touch-action: manipulation` (prevents double-tap zoom delay)
- `-webkit-tap-highlight-color` set intentionally
- `overscroll-behavior: contain` in modals/drawers/sheets
- Page rubber-band suppression: `overscroll-behavior: none` on `<body>` inside `@media (pointer: fine)`; keep coarse-pointer defaults for pull-to-refresh
- During drag: disable text selection and set `inert` on dragged elements
- Drag/swipe/pinch/path gestures need tap/click and keyboard alternatives unless essential
- `autoFocus` sparingly: desktop only, single primary input; avoid on mobile

### Safe Areas and Layout

- Full-bleed layouts need `env(safe-area-inset-*)` for notches
- Avoid unwanted scrollbars: `overflow-x-hidden` on containers and fix content overflow
- Prefer flex/grid over JS measurement for layout

### Dark Mode and Theming

- `color-scheme: dark` on `<html>` for dark themes (fixes scrollbar and inputs)
- `<meta name="theme-color">` matches the page background
- Native inputs: explicit `background-color` and `color` (Windows dark mode)

### Locale and i18n

- Dates/times: use `Intl.DateTimeFormat`, not hardcoded formats
- Numbers/currency: use `Intl.NumberFormat`, not hardcoded formats
- Detect language via `Accept-Language` / `navigator.languages`, not IP
- Brand names, code tokens and identifiers: wrap with `translate="no"` to prevent garbled auto-translation

### Hydration Safety

- Inputs with `value` need `onChange` (or use `defaultValue` for uncontrolled)
- Date/time rendering: guard against hydration mismatch (server vs client)
- `suppressHydrationWarning` only where truly needed

### Hover and Interactive States

- Buttons and links need a `hover:` state (visual feedback)
- Interactive states increase contrast: hover/active/focus more prominent than the rest

### Content and Copy

- Active voice: "Install the CLI", not "The CLI will be installed"
- Title Case for headings and buttons (Chicago style)
- Numerals for counts: "8 deployments", not "eight"
- Specific button labels: "Save API Key", not "Continue"
- Error messages include a fix or next step, not just the problem
- Second person; avoid first person
- Use `&` over "and" where space is constrained

### Anti-patterns to Flag

- `user-scalable=no` or `maximum-scale=1` disabling zoom
- `onPaste` with `preventDefault`
- `transition: all`
- `outline-none` without a `focus-visible` replacement
- Inline `onClick` navigation without a link
- `<div>` or `<span>` with click handlers (should be `<button>`)
- Images without dimensions
- Large arrays mapped without virtualization
- Form inputs without labels
- Icon buttons without `aria-label`
- Hardcoded date/number formats (use `Intl.*`)
- `autoFocus` without clear justification
- Animated GIF when compressed video is suitable
- Gesture-only action without a tap/click and keyboard alternative

## Output Format

Group by file. Use the `file:line` format. Terse findings: state the issue and its location. Skip explanation unless the fix is non-obvious. No preamble.

```text
## src/Button.tsx

src/Button.tsx:42 - icon button missing aria-label
src/Button.tsx:18 - input lacks label
src/Button.tsx:55 - animation missing prefers-reduced-motion
src/Button.tsx:67 - transition: all -> list properties

## src/Modal.tsx

src/Modal.tsx:12 - missing overscroll-behavior: contain
src/Modal.tsx:34 - "..." -> "…"

## src/Card.tsx

✓ pass
```

## Usage

When a user provides a file or pattern argument:
1. Read the specified files
2. Apply all rules from the guidelines
3. Output findings using the format specified in the guidelines

If no files are specified, ask the user which files to review.

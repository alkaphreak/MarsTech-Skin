# Design System: MarsTech-Skin (Glacier néon)

> Category: Themed & Unique
> Retro-futurist neon noir for the MarsTech projects: ice blue and silver on blue-black, a touch of neon pink,
> clipped corners, no glow. Chosen in MARSTECH-851 (proposal H5) on 2026-11-03.

Applies to sol4.space (marstech-link-spray, MLS), MarsTech-CV-Website and the Taskwarrior-Connector
Firefox popup. `tokens.css` is the source of truth for values; this file states the rules. Brand
extensions outside the Open Design schema are in `marstech.css`.

## 1. Visual Theme & Atmosphere

- Neon noir and HUD interfaces: Ghost in the Shell, Blade Runner, the wireframe screens of the
  Alien films. The aesthetic, not the Cyberpunk 2077 video game.
- Sober layout in the zed.dev spirit (MLS-248): lots of black, thin lines, one accent.
- Dark only. No light theme.

## 2. Color

| Role          | Token            | Value     | Use                                         |
|---------------|------------------|-----------|---------------------------------------------|
| Background    | `--bg`           | `#05070a` | page                                        |
| Surface       | `--surface`      | `#0a0e13` | cards, panels, popup body                   |
| Surface 2     | `--surface-warm` | `#0f141b` | code blocks, input wells                    |
| Text          | `--fg`           | `#c9d1d9` | body text (13.1:1 on bg)                    |
| Text 2        | `--fg-2`         | `#a9b4c0` | secondary text                              |
| Muted         | `--muted`        | `#8692a0` | captions, labels (6.1:1 on surface)         |
| Meta          | `--meta`         | `#76828f` | timestamps, ids (4.7:1 minimum)             |
| Border        | `--border`       | `#233140` | hairlines, card edges                       |
| Accent        | `--accent`       | `#7cc7ff` | primary button, active nav item, brand dot  |
| On accent     | `--accent-on`    | `#021220` | text on accent (10.3:1)                     |
| Link          | `--mt-link`      | `#ff6aa8` | links only (7.6:1 on bg)                    |
| Success       | `--success`      | `#5fd4a0` | status only                                 |
| Warning       | `--warn`         | `#ffcf4a` | due dates, alerts                           |
| Danger        | `--danger`       | `#ff6b6b` | errors, destructive actions                 |

- At most two visible uses of `--accent` per screen.
- Pink is for links and nothing else, so a pink word always means "clickable".
- Status colors never decorate: they carry a state.
- Banned: amber and green phosphor as brand colors, light backgrounds, purple-to-blue gradients.

## 3. Typography

- Display: **Oxanium** (headings, brand name, nav), letter-spacing `--tracking-display`, often uppercase.
- Body: **IBM Plex Sans**.
- Mono: **JetBrains Mono** (code, ids, URLs, labels).
- Fonts are served locally (woff2) in every project: no Google Fonts call at runtime.
- Scale: `--text-xs` 12 to `--text-4xl` 52. Body at `--text-base` 15, line-height 1.55.
- Banned: glitch text on content, VT323 or other pixel fonts for running text, Rajdhani (too close to 2077).

## 4. Spacing & Grid

- 4px base (`--space-1` to `--space-12`).
- Container `--container-max` 1120px, gutter 16px on phone.
- Touch targets at least 44px high.

## 5. Layout & Composition

- One column on phone (390px wide must work), up to two on desktop.
- Header: brand at left (`sol4.space` with the dot in `--accent`), mono nav at right. A site with many
  sections adds a second row, the tools menu (`.mt-menu`): one row from 992px, a burger
  (`.mt-menu-toggle`) opening a vertical list below, never a horizontal scroll bar.
- A mono uppercase label (`.mt-label`) either names a block that has no heading (use a real heading element:
  `<h2 class="mt-label">`), or adds a fact the heading does not give (place, dates, count). Never one that
  repeats the heading, and at most one above a heading per section (ADR 0001). The caption of a single value
  ("Generated URL") or a notice on a result ("Sample response") stays a `<span>`.

## 6. Components

Classes live in `marstech.css`; `prototypes/` shows them on the three products (validated 2026-11-03).
Clipped corners (`.mt-clip`) cut the top-left and bottom-right corners. On `:focus-visible` the clip is
dropped so the outer `--focus-ring` stays visible: square corners while focused are deliberate, not a bug.

- **Header**: `.mt-header`, `.mt-brand` (dot in `--accent`), `.mt-nav` (current item in `--accent`).
- **Tools menu**: `.mt-menu` (mono uppercase links, 44px rows, current item `aria-current="page"` in
  `--accent` with an underline), `.mt-menu-toggle` burger below 992px; with `data-collapsible`, the
  page toggles `.is-open` and `aria-expanded`.
- **Buttons**: `.btn` + `.btn-primary` (`--accent` fill, `.mt-clip`), `.btn-secondary`, `.btn-danger`,
  `.btn-ghost`; mono uppercase 12px, 44px high.
  Secondary: transparent, 1px `--border`, `--fg` text.
  Action buttons carry a leading icon (Bootstrap Icons on sol4.space: `bi-dice-5` generate,
  `bi-link-45deg` link, `bi-scissors` shorten, `bi-clipboard` copy); one icon per meaning across a site.
- **Leaving Bootstrap**: no product loads Bootstrap any more (sol4.space dropped it in MLS-271). Its
  `static/assets/css/sol4.css` re-implements, on the tokens, only the Bootstrap class names its markup
  still uses (a test fails on an uncovered one); outline buttons take the secondary look so `--accent`
  keeps to two uses per screen. New markup uses the Skin classes above.
- **Inputs**: `.field-label`, `.input` (`--bg` fill, 1px `--border`, mono text, `--focus-ring` on focus,
  `--danger` border when `aria-invalid`), `.field-help`, `.field-error`.
- **Cards / panels**: `--surface`, 1px `--border`, `.mt-clip` corners, padding `--space-3` to `--space-4`.
- **Badges / tags**: mono 11px, 1px border, square corners; due date in `--warn`.
- **Code / terminal**: `--surface-warm`, mono 12.5px, prompt in `--accent`, comments in `--muted`.
- **Lists** (popup tasks): rows separated by 1px `--border`, square status dot in `--accent`.

## 7. Motion & Interaction

- Fast and quiet: `--motion-fast` 120ms for hover, `--motion-base` 200ms for state changes.
- No glow, no scanlines, no flicker. Honour `prefers-reduced-motion`.

### Server updates (htmx)

What the user sees when part of a page changes without a reload. Version, fragments and controller rules are
in Marstech-Configs `llm/shared/development-preferences.md`.

- **Target**: one region with an `id`, named in `hx-target` by the element that sends the request. `hx-swap="outerHTML"`
  when the fragment contains the region itself.
- **Focus**: every focusable element inside a swapped region has an `id`, htmx uses it to restore the focus.
  A button disabled during the request loses the focus and htmx does not restore it: the fragment puts
  `autofocus` on the element to continue from.
- **In progress**: the sending button is disabled (`hx-disable`). When the wait is noticeable, a short text says
  what is happening ("Reading the image..."), in the button or next to it. The Skin ships no indicator class:
  the rules live in the project's CSS, with `includeIndicatorCSS` off so that htmx does not add its own.
- **Announcements**: the region has `aria-live="polite"`, an error message `role="alert"`. No `aria-live` on a
  region that polls: it would be read out at each refresh.
- **Errors**: never silent, and the user's input stays. By default the error is a fragment in the same target,
  sent with its real status. A polled region that must survive an error carries `hx-status:4xx="swap:none"` and
  `hx-status:5xx="swap:none"`. The `noSwap` setting does the same for the whole page: every form then needs its
  expected failures sent with 200, and its own message for the others.
- **Polling**: only while work is pending. The region polls itself with `hx-swap="outerHTML"`, and the last
  fragment replaces it without `hx-trigger`. With the default swap the trigger stays and polling never stops.
- **Destructive actions**: `hx-confirm` on a `.btn-danger`.

## 8. Voice & Brand

- Short, technical, factual labels ("Raccourcir un lien", "Lien créé").
- French UI text on French-facing pages; code and ids stay as they are.

## 9. Anti-patterns

- Neon on every element: the accent loses meaning past two uses per screen.
- Glow or blur shadows on text.
- Rounded corners mixed with clipped corners.
- Low-contrast grey on grey: every text pair must stay at 4.5:1 or more.
- Invented figures, testimonials or client logos: a mockup stays honest about what is real.
- A fake "thank you" on a form that sends nothing yet: it says so instead.
- Context leakage: ticket ids, API routes, ports, stack or prompt text shown to someone who does not need
  them. API documentation is the exception.
- Status without a state: a badge or status shows something that just happened or can change, never a
  permanent condition, and never pulses for decoration.
- Grid tracks in plain `1fr` (consuming sites): long content widens the column, use `minmax(0, 1fr)`.

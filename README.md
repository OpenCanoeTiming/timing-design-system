# Timing Design System

The shared look of the OpenCanoeTiming operator tools: a CSS design system with thin React wrappers, used by the C123 Server admin page, the penalty-check app and the XML tools. It is built for people who work at a finish line or in a timing booth for a whole race day: quiet, dense and legible, in a dark and a light theme.

**[Components](https://opencanoetiming.github.io/timing-design-system/playbooks/)** · [Admin specimen](https://opencanoetiming.github.io/timing-design-system/playbooks/specimen-admin.html) · [User-tool specimen](https://opencanoetiming.github.io/timing-design-system/playbooks/specimen-user.html)

> **Status: released (1.x).** Unlike the applications, this package is released from `main`: version 1.x is what the rebuilt tools use. The previous line keeps 0.9 (tag [`legacy-2026`](https://github.com/OpenCanoeTiming/timing-design-system/tree/legacy-2026), branch `legacy/2026`, served at `/v0.9/`). The applications' rebuild: [c123-server milestones](https://github.com/OpenCanoeTiming/c123-server/milestones), design and contract in [c123-server `docs/arch`](https://github.com/OpenCanoeTiming/c123-server/tree/main/docs/arch).

## How it fits with the other projects

[OpenCanoeTiming](https://github.com/OpenCanoeTiming) is a set of open-source tools that work alongside Canoe123, the timing software used at canoe slalom races in Czechia.

```text
Canoe123 (timing software on the timing PC)
   │  live TCP feed + XML results file
   ▼
c123-server              venue laptop: the single source of truth for the clients
   ├──► c123-scoreboard      big screens and LED walls at the venue
   ├──► c123-penalty-check   tablets for checking and correcting gate penalties
   └──► c123-live-mini       public live results on the internet

timing-design-system     shared styles for the server's admin page, penalty-check and the XML tools
c123-xml-tools           standalone browser tools for Canoe123 XML files
```

## What 1.0 is

- **Quiet operator UI.** Cool-tinted neutrals, off-white text on dark, one accent, hairline borders, no decoration. Built for long sessions at a finish line.
- **Two themes, one token surface.** `.theme-light` (user tools) and `.theme-dark` (admin), or `prefers-color-scheme` when no class is set. Every color is a CSS custom property; WCAG AA checked for both themes.
- **Three status primitives.** `status-dot`, `badge`, `alert` share one modifier set: `success | warning | error | info | neutral` and the result marks `provisional | review | stale | pending | live`.
- **Dense, legible tables.** Fixed row height, sticky header, tabular figures everywhere, `col-time` / `col-bib` / `col-num` helpers.
- **Scope from usage.** 1.0 ships what the three consumers actually use; everything else was removed (see Migration).

## Install

The package is on GitHub Packages, which needs a token even for public packages.

```
# ~/.npmrc or ./.npmrc
@opencanoetiming:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

```bash
npm install @opencanoetiming/timing-design-system
```

```js
import '@opencanoetiming/timing-design-system/css';        // dist/timing.css
// or the sources, if your bundler resolves CSS imports:
import '@opencanoetiming/timing-design-system/src/tokens/index.css';
import '@opencanoetiming/timing-design-system/src/css/index.css';
```

Static pages can link the built file from GitHub Pages. Pin the major:

```html
<link rel="stylesheet" href="https://opencanoetiming.github.io/timing-design-system/v1/timing.min.css">
```

`v0.9/timing.min.css` keeps serving the legacy line. Note that `/v1/` tracks `main` on every push (not only releases), and `/v0.9/` is rebuilt from `legacy/2026` only when `main` deploys — after a `fix:` on the legacy branch, run the Pages workflow manually.

## Quick start

```html
<html class="theme-dark">            <!-- or theme-light, or nothing for auto -->
<link rel="stylesheet" href="timing.css">

<header class="app-header">
  <div class="header-brand"><span class="header-title">C123-SERVER</span></div>
  <div class="header-status">
    <span class="header-status-item"><span class="status-dot status-dot-success"></span>TCP</span>
    <span class="badge badge-live"><span class="status-dot status-dot-live"></span>LIVE</span>
  </div>
</header>

<table class="table table-hover">
  <tr><td class="col-bib">24</td><td>Petr Svoboda</td>
      <td class="col-time mark mark-provisional">1:38.52</td>
      <td><span class="badge badge-provisional">Provisional</span></td></tr>
</table>
```

## Components

| Component | Classes | React |
|---|---|---|
| Buttons | `btn`, `btn-primary` / `-secondary` / `-ghost` / `-danger` / `-danger-solid`, `btn-sm`, `btn-icon`, `is-loading` | `Button` |
| Forms | `form-group`, `form-row` (+ `-1-2`, `-2-1`), `fieldset`, `fieldset-legend`, `fieldset-plain`, `form-label`, `form-hint`, `form-error`, `input`, `textarea`, `select`, `checkbox`, `radio` (+ `choice-label`, `choice-hint`), `switch`, `input-group`, `input-addon` | `FormField`, `Fieldset`, `Input`, `Textarea`, `Select`, `Checkbox`/`Radio` (`description`), `Switch` |
| Status | `status-dot-*`, `status-item`, `badge-*`, `badge-sm`, `badge-mono`, `alert-*`, `alert-tinted`, `mark-*` | `StatusDot`, `StatusItem`, `Badge`, `Alert`, `MarkedValue` |
| Cards | `card`, `card-header`, `card-title`, `card-body`, `card-body-flush`, `card-footer`, `card-compact`, `card-interactive`, `card-selected`, `card-grid` | `Card`, `CardHeader`, `CardBody`, `CardFooter` |
| Tables | `table`, `table-striped`, `table-hover`, `table-compact`, `table-responsive`, `col-*`, `is-selected`, `is-dimmed`, `table-empty` | `Table`, `TableRow`, `TableCell`, `TableHeaderCell`, `TableEmpty` |
| Tabs | `tabs`, `tab-list`, `tab`, `tab-badge`, `tab-panels`, `tab-panel` | `Tabs` |
| Header | `app-header`, `header-brand`, `header-title`, `header-context`, `header-status`, `header-status-item`, `header-port`, `header-actions`, `page-banner-*`, `page-banner-icon` | `AppHeader`, `PageBanner` |
| Modal | `modal`, `modal-content`, `modal-header`, `modal-title`, `modal-close`, `modal-body`, `modal-message`, `modal-footer`, `modal-lg`, `modal-fullscreen` | `Modal` (`title`, `message`, `footer` slots) |
| Toast | `toast-container`, `toast-*`, `toast-title`, `toast-message`, `toast-close` | `Toast`, `ToastContainer` |
| Menu | `menu`, `menu-content-*`, `menu-item`, `menu-item-danger`, `menu-separator`, `menu-label` | `Menu` |
| Empty state | `empty-state`, `empty-state-{success,warning,error,info}`, `empty-state-busy`, `empty-state-card`, `empty-state-fill`, `empty-state-icon`, `empty-state-title`, `empty-state-text`, `empty-state-actions` | `EmptyState` |
| Log | `log-container`, `log-header`, `log-filter`, `log-entries`, `log-entry`, `log-time`, `log-level-*`, `log-component`, `log-message` | `LogViewer`, `LogFilter` |
| Dropzone | `dropzone`, `dropzone-compact`, `drag-over`, `has-file`, `has-error`, `dropzone-title`, `dropzone-hint`, `dropzone-files` | `DropZone` |
| Progress | `progress`, `progress-bar`, `progress-*`, `progress-row`, `progress-indeterminate`, `spinner`, `loading-overlay` | `ProgressBar`, `Spinner` |
| Layout | `container`, `page-main`, `section-head`, `stat-row`, `kv`, `kv-stacked`, `flex`, `grid`, `grid-cols-*`, `gap-*`, `hidden`, `truncate` | — |

The playbook shows every class in both themes.

A `choice-hint` inside the `<label>` would become part of the option's accessible name. In plain HTML give the input `aria-labelledby` (the `choice-label`) and `aria-describedby` (the `choice-hint`); the React `Checkbox`/`Radio` do this when `description` is set.

## Tokens

```
--color-bg-body | -surface | -elevated | -input | -overlay
--color-border | -border-strong | -border-focus
--color-text-primary | -secondary | -muted | -on-accent
--color-accent | -accent-hover | -accent-active | -accent-subtle | -accent-text
--color-{success|warning|error|info|neutral} | -subtle | -text
--color-mark-{provisional|review|stale|pending|live} | -subtle
--space-1…12  --radius-sm…xl  --shadow-sm…lg  --focus-ring
--control-h-sm | --control-h | --control-h-lg   --row-h | --row-h-compact   (grow under pointer: coarse)
--font-sans | --font-mono   --text-xs…3xl   --font-normal…bold
```

Put the theme class on `<html>`, not on `<body>`: derived custom properties resolve where they are declared, so a theme class deeper in the tree mixes themes.

## Migration from 0.9

Breaking. The OpenCanoeTiming tools have moved to 1.x; the tables below are for anyone still on 0.9.

**Removed, no replacement:**

- tokens: `canoe.css` (`--pattern-wave*`, `--glow-*`, `--color-gate-*`, `--header-bar-*`)
- identity: `gate-pole-*`, `line-wave`, `card-canoe`, glow cards, `status-dot-glow`
- status: `card-status-*`, `connection-status`, `status-indicator*`, `connected` / `connecting` / `disconnected` / `open` / `disabled` state classes, `cell-status`
- components: `kbd*`, `dots-*`, `spinner-{md,accent,success,warning,error,white}`, `loading-overlay-blur`, `toast-container-*` positions, `toast-progress*`, `toast-exiting`, `tabs-{pills,bordered,full,sm,lg}`, `tab-icon`, `modal-{sm,xl}`, `modal-backdrop`, `modal-confirm`, `modal-icon-*`, `modal-footer-{left,center}`, `menu-trigger`, `btn-lg`, `card-spacious`, `table-bordered`, `cell-numeric` (→ `col-num`), `header-title-lg`, `header-{compact,elevated,plain}` (→ `app-header-compact`), `log-{sm,md,lg,compact}`, `log-entry-{error,warn}` (→ `data-level`), `log-filter-{level}`, `log-live-indicator` (→ `log-live`), `log-empty-{icon,text}`, `progress-{striped,animated,lg,accent}`, `dropzone-{sm,lg,text,file-icon,file-info}`
- layout/utilities: `container-{sm,md,lg,xl}`, `grid-cols-{1,4}`, `m-*`, `p-*`, `mt-*`, `mb-*`, `gap-{6,8}`, `text-{base,lg,xl,2xl,left,primary,accent}`, `font-{normal,bold,mono}`, `inline*`, `h-full`, `min-h-screen`, `flex-{row,auto,none}`, `items-end`, `justify-{start,center}`

**Renamed / reshaped:**

| 0.9 | 1.0 |
|---|---|
| `.header` with 4px bar + glow | `.app-header` (`.header` still matches, bar is gone) |
| `.badge-live` with slalom stripes | `.badge-live` = green badge; add `<span class="status-dot status-dot-live">` for the heartbeat |
| `.status-dot-pulse` | still works; prefer `status-dot-live` |
| `.modal-backdrop > .modal` | `.modal > .modal-content` (matches c123-server markup) |
| `.log-container > .log-entry` | `.log-container > .log-entries > .log-entry`; `.log-timestamp` → `.log-time` |
| `.progress-label` inside bar | `.progress-row` above the track |
| `.table th` always sticky | `.table-sticky` opt-in; needs a scroll container with a max-height |
| `.select-lg`, `.input` 16px | one control height; `-sm` variant only |
| `--font-weight-*` (never existed) | `--font-*` — 0.9 declarations using the former silently fell back to normal weight |
| `--shadow-*` only under `.theme-dark` | also under `prefers-color-scheme: dark` |

**React:** the wrapper set is smaller and flatter.

| 0.9 | 1.0 |
|---|---|
| `Badge variant=` / `StatusDot variant=` | `tone=` (semantic or mark) |
| `ModalHeader`, `ModalTitle`, `ModalClose`, `ModalBody`, `ModalFooter` | `<Modal title footer>` slots; `ref` now points at `.modal-content`; `size="sm"` dropped; focus trap and restore built in |
| `CardTitle`, `CardSubtitle`, `CardStatus` | `<CardHeader title subtitle actions>` |
| `Header`, `HeaderBrand`, `HeaderTitle`, `HeaderStatus`, `LiveBadge` | `<AppHeader title context status actions>`; LIVE = `<Badge tone="live" dot>` |
| `Tabs activeTab variant` + `Tab`, `TabList`, `TabPanel`, `TabPanels` | `<Tabs value onChange tabs>` with the active panel as children |
| `Table*` sub-components (`TableHead`, `TableBody`, `TableFoot`) | plain `<thead>/<tbody>`; `Table responsive` now defaults to `false` |
| `ContextMenu`, `MenuTrigger`, `MenuItem`… | `<Menu trigger items>` |
| `Log`, `LogEntry`, `LogFilters`… | `<LogViewer entries header>` + `LogFilter` |
| `Dots`, `Kbd` | removed |
| `FormField` | new; pairs with `describedBy(id)` for `aria-describedby` |

## Development

```bash
npm run dev        # serve playbooks on :3000
npm run build      # dist/timing.css + timing.min.css + fonts
npm run typecheck  # React wrappers
```

Conventional commits; Release Please owns versions and CHANGELOG. `legacy/2026` takes `fix:` only.

## Where this is going

The system grows only with what the tools actually use: a component is added when a consumer needs it, and removed when none does. Releases follow semantic versioning, so `/v1/` keeps working for static pages.

## License

[MIT](LICENSE)

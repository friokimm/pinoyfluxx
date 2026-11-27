# Pinoyflux Design System

> **Version**: 2.0 (Liquid Glass + Linear + Grafana + IBM Carbon + Untitled UI)  
> **Cost**: $0 (100% free, open-source, self-hosted offline assets)  
> **Scope**: Independent Pinoyflux Environmental Monitoring & Control Console (zero academic branding in user-facing surfaces)

---

## 1. Design Philosophy & Selective Material Policy

Pinoyflux combines five complementary engineering & product design disciplines into one original system:

1. **Apple Liquid Glass (Selective Navigation & Overlay Surfaces)**:
   - Applied _only_ to persistent navigation chrome (`.sidebar`, `.topbar`), segmented controls (`.metric-switcher`), frosted modal dialogs (`dialog.confirm-dialog`), and the elevated `/login` authentication card.
   - Uses restrained translucency (`rgba(15, 20, 29, 0.74)` to `0.84`), `backdrop-filter: blur(22px–28px) saturate(145%–155%)`, `1px` hairline glass borders (`rgba(255, 255, 255, 0.09–0.16)`), and subtle top-edge specular highlights (`inset 0 1px 0 rgba(255, 255, 255, 0.085)`).
2. **IBM Carbon Industrial Readability (Core Telemetry First)**:
   - Live sensor measurements (`PM2.5`, `TVOC`, `Temperature`, `Humidity`), KPI strips, threshold inputs, warning banners, command queues, and hardware controls remain on **solid, high-contrast neutral obsidian surfaces** (`#11161f` / `#0d1118`) so critical values are never obscured by background blur.
3. **Linear Typography & Visual Restraint**:
   - Crisp geometric hierarchy using self-hosted `Inter` and `IBM Plex Mono`, tight negative display tracking (`-0.02em`), strict `font-variant-numeric: tabular-nums` on every number/timestamp/axis, and zero decorative neon or visual noise.
4. **Grafana Technical Data Visualization**:
   - Interactive **Apache ECharts 6.1.0** line/area charts on `#overview` and `#analytics` featuring vertical gradient fills, dashed Amber Warning and Red Critical `markLine` thresholds, responsive `ResizeObserver` resizing, dark Liquid Glass axis tooltips, honest empty states, and per-sensor threshold zone micro-meters.
5. **Untitled UI Forms & Controls**:
   - Generous 44px auth inputs with leading iconography, crisp focus halos (`:focus-visible` 2px `--accent` outline + soft ring), clear inline validation (`aria-invalid="true"` + `role="alert"`), and unambiguous action buttons.

---

## 2. Color Tokens (WCAG 2.1 AA Verified — 0 `axe-core` Violations)

| Token               | Hex / Value                  | Role                                                                 |
| ------------------- | ---------------------------- | -------------------------------------------------------------------- |
| `--bg`              | `#090c11`                    | Base neutral obsidian canvas                                         |
| `--surface`         | `#11161f`                    | Solid primary telemetry panel & card surface                         |
| `--surface-alt`     | `#0d1118`                    | Recessed inputs, chart frames, KPI tiles, tables                     |
| `--glass-bg`        | `rgba(15, 20, 29, 0.74)`     | Translucent Liquid Glass sidebar & sticky topbar                     |
| `--glass-bg-strong` | `rgba(17, 23, 33, 0.84)`     | Elevated Liquid Glass login card, modal dialog, mobile drawer        |
| `--border`          | `rgba(255, 255, 255, 0.085)` | Primary hairline divider                                             |
| `--border-strong`   | `rgba(255, 255, 255, 0.17)`  | Interactive hover & glass rim accent                                 |
| `--accent`          | `#38bdf8`                    | Primary precision sky-cyan accent (`>9:1` on obsidian)               |
| `--accent-strong`   | `#7dd3fc`                    | High-contrast active label / chart readout                           |
| `--text`            | `#f1f5f9`                    | Primary typography (`>15:1` contrast)                                |
| `--text-secondary`  | `#a1b0c4`                    | Secondary labels & metadata (`>6.5:1` contrast)                      |
| `--text-muted`      | `#8b9bb0`                    | Micro-labels, axis ticks, footers (`>5.3:1` contrast — WCAG AA safe) |
| `--success`         | `#34d399`                    | Nominal sensor state, online status, calibrated badge                |
| `--warning`         | `#fbbf24`                    | Warning threshold, simulated/test source badge, provisional tag      |
| `--danger`          | `#f87171`                    | Critical threshold, error alert, destructive confirmation            |

---

## 3. Offline Self-Hosted Free Tool Stack

All visual assets are bundled locally inside `public/` so the console runs **100% offline** under strict `Content-Security-Policy` (`script-src 'self'`, `font-src 'self'`) with zero external CDN requests:

| Tool                                            | License / Cost              | Local Bundle Path                                             | Purpose                                                                  |
| ----------------------------------------------- | --------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Inter** (`@fontsource/inter`)                 | OFL-1.1 / Free              | `public/fonts/inter-latin-{400,500,600,700}-normal.woff2`     | Primary UI sans-serif                                                    |
| **IBM Plex Mono** (`@fontsource/ibm-plex-mono`) | OFL-1.1 / Free              | `public/fonts/ibm-plex-mono-latin-{400,500,600}-normal.woff2` | Tabular telemetry values, timestamps, logs, badges                       |
| **Lucide Icons** (`lucide`)                     | ISC / Free                  | `public/vendor/lucide.min.js`                                 | Consistent 16px `1.75px`-stroke vector iconography                       |
| **Motion Free** (`motion`)                      | MIT / Free                  | `public/vendor/motion.js` + `public/motion-ui.js`             | Spring-physics nav pill, login transitions, page entrance, tactile press |
| **Apache ECharts 6.1.0** (`echarts`)            | Apache-2.0 / Free           | `public/vendor/echarts.common.min.js` + `public/charts.js`    | Interactive environmental trend & analytics visualizations               |
| **Playwright Core + axe-core**                  | Apache-2.0 & MPL-2.0 / Free | `devDependencies` (QA scripts)                                | Real Chrome visual regression, responsive checks & WCAG 2.1 AA audits    |

_(Intentionally omitted overlapping CSS frameworks such as Tabler to preserve our bespoke lightweight Vanilla CSS architecture; Figma Free, Untitled UI Free, and Penpot remain optional external design-file references.)_

---

## 4. Motion & Animation Specification

Implemented cleanly via native CSS + **Motion Free** (`public/motion-ui.js`):

- **Compositor-Only Rule**: All animations operate strictly on `transform` and `opacity` (never `transition: all`, never layout-thrashing `top`/`left`/`width` animations).
- **Sliding Sidebar Active Pill**: `#nav-active-pill` animates between active navigation links via Motion Free spring physics (`stiffness: 460, damping: 36, mass: 0.75`), with forced-colors high-contrast fallback (`border-inline-start`).
- **Seamless Page Transitions**: Progressive `document.startViewTransition` (`view-transition-name: workspace-view`, `180ms`) paired with mandatory post-transition focus routing (`#page-title` `tabindex="-1"`).
- **Liquid Glass Modal Dialogs**: Native `<dialog>` top-layer entry/exit using `@starting-style`, `transition-property: opacity, transform, display, overlay`, separate `transition-behavior: allow-discrete`, frosted `::backdrop`, and cross-browser JS `data-closing` exit fallback (`PinoyMotion.closeTopLayerDialog`).
- **Login Entrance & Auth Success**: Spring card entrance, brief horizontal error shake on invalid credentials, and smooth success exit transition prior to redirecting to `/`.
- **Event-Driven Telemetry Pulse**: Single `420ms` pulse on `#status-dot` only when a genuinely new sensor reading arrives (never loops continuously > 5s, satisfying WCAG 2.2.2).
- **Reduced Motion Compliance**: Every spatial/spring motion checks `prefers-reduced-motion: reduce`; reduced-motion users receive crisp static states or subtle `100ms` opacity fades with final states guaranteed visible (`opacity: 1`).

---

## 5. Accessibility & Responsive Standards

- **WCAG 2.1 AA Verified**: `0` violations across all 8 audited views (`login-initial-setup`, `login-standard`, `overview`, `maintenance`, `sleep`, `analytics`, `incidents`, `settings`) via `@axe-core/playwright`.
- **Keyboard & Focus**: Skip-to-main-content link, logical heading hierarchy, visible `2px` `--accent` `:focus-visible` rings, keyboard-scrollable table regions (`tabindex="0"`, `role="region"`), and native `<dialog>` focus trapping.
- **Responsive Breakpoints**: Verified `0px` horizontal overflow across `1440×900` (Desktop), `1280×800` (Laptop), `768×1024` (Tablet), and `390×844` (Mobile) with frosted slide-over mobile navigation drawer and `44px` coarse-pointer touch targets.

# DESIGN.md — Build & Launch AI

> This file is the single source of truth for how the product looks, moves, and speaks.
> Read it fully before writing any component. Every value used in the codebase comes from
> here. If you need something that isn't in this file, **add it to this file first**, then
> use it. Never style ad hoc, never invent a hex code inline, never eyeball a spacing value.
>
> The point of this document is that six months from now, adding a new screen requires zero
> design decisions.

---

## 1. The thesis

Most tool platforms look like a dashboard. This one is a **workshop that ships**.

The product is one person shipping automation tools on a relentless cadence, in public. Two
things follow from that, and they drive every decision below:

**The signature is the run.** The moment a member clicks Run is the emotional core of this
product. It's the payoff for applying, waiting, getting approved, connecting a key. That
moment gets a designed choreography — a small, precise, satisfying sequence. This is where
the entire boldness budget is spent. *Everything else stays quiet.*

**The proof is the cadence.** The landing page doesn't argue that the tools are good. It
shows a vertical, dated, versioned log of everything shipped, newest first. The design's job
is to make velocity legible.

Restraint everywhere else is not timidity — it's what makes those two things land. When in
doubt, remove.

**Premium is light, not decoration.** A later addition to this thesis, learned from studying
what makes a SaaS surface read as *expensive*: it is **lit**. The ground is never flat black —
it behaves like a room with one soft, motivated light in it. Depth arrives in small steps,
glass is a scarce spotlight, and the single accent is allowed to appear as light and as data,
not only as a button. None of this contradicts restraint — restraint is exactly what keeps it
from tipping into the generic "AI-SaaS template" look. The premium layer is added *quietly*,
and mostly to marketing; the app receives a whisper of it at most. See the two intensities
below, and the mechanics in §2 (light, data-colour), §3 (the serif), §5 (radius), §6 (glass,
float shadow).

### What this is not

A hard no-list. If a design decision drifts toward any of these, it's wrong. Three of these
were absolute bans and are now *scoped* — glow and glass are permitted, but only when scarce,
motivated, and purposeful. The scoping is the discipline; the ban underneath it is unchanged.

- Purple-to-pink gradients. Any gradient used as **flat decoration or wallpaper**. (A single
  soft **glow** as motivated light — one per view — is allowed and encouraged; see §2. The ban
  is on gradient-as-texture, not on lighting.)
- **Glass on content cards, navigation, tables, or as a background.** (Glass is allowed *only*
  where it is scarce and motivated: floating marketing mockups, and the run moment — see §6.
  Everywhere else it is still forbidden.)
- Floating 3D blobs, orbs, meshes, particles, or an animated starfield.
- Emoji used as interface icons.
- Drop shadows on flat cards **in the app**. (Floating layers get shadows — §6 — and a
  marketing hero card may take a soft `--shadow-float`. In-app content cards still get none.)
- More than one **action** accent on a screen. (`--illuminate` is data and light, never an
  action, so it does not count as a second accent — see §2.)
- "AI-powered", "supercharge", "unleash", "revolutionize", "seamlessly" anywhere in the copy.
  (Still absolute. The reference we drew the *look* from leads with "AI-powered"; we take the
  lighting, not the words. We sell the cadence and the tools.)
- Rounded-full buttons. In the app, anything over 14px except pills and avatars. (Marketing may
  use `--radius-xl`, 18px, on large surfaces — and no larger.)
- A spinner as the answer to any wait longer than one second.
- Hero copy that says what the company believes instead of what the product does.

### Two intensities — marketing, and the app

The product is two surfaces wearing one design system at two volumes. Same tokens, same type,
same single accent — the *theatrical* elements (light, glass, the serif, hero scale) dial from
loud to near-silent. This split governs every decision in the sections below.

| Element         | Marketing / landing — **loud**       | Authenticated app — calm                     |
|-----------------|--------------------------------------|----------------------------------------------|
| Lighting        | A glow behind the hero and CTAs      | A whisper at the shell top, or none          |
| Glass           | Floating product mockups             | The **run** moment only — never on cards     |
| Editorial serif | Emphasis words in headlines          | None — Sora + Instrument Sans only           |
| Section scale   | Big hero, 96px rhythm                | Dense 15px rhythm, 40px sections             |
| Shadow          | Soft cool float on hero cards        | Border-defined + a restrained hover lift     |
| Radius          | up to `--radius-xl` (18px)           | 6 / 10 / 14, unchanged                       |
| Accent          | light + data + action                | action & data; light stays quiet             |
| Goal            | create desire; feel expensive        | calm, scannable, usable for hours            |

Rule of thumb: **if a member will look at a surface for more than a minute at a time, it
belongs to the calm tier.** Dashboards, the runner, keys, settings, admin — all calm. Glow and
glass are for the surfaces people pass *through*, not the ones they *work in*.

---

## 2. Color

**The "Spark" identity.** The product is a single **dark forest-green** world with one **acid
lime** accent, matched to the reference (grainy green gradients, a lime glow, a twelve-petal
daisy mark). It ships dark-only for now: the theme toggle is gone and both `[data-theme]`
blocks resolve to the same green palette, so a stale preference can never surface a broken
skin. A genuine **light** mode — the reference's bright cream-green CTA slides — is a
deferred, marketing-only milestone; when it lands the tokens diverge and the toggle returns.
Until then, do not build light surfaces ad hoc.

The base is not black. It's a **deep forest green** — a warm green cast runs through every
surface step, matched to the landing hero (the visual benchmark for the whole product). Pure
`#000` with white text is harsh and cheap; a neutral graphite reads flat next to the lime
light, which is why the ground itself carries green. A **grain** film (§6) sits over the whole
app so those flat green fills read as graded, not plastic.

### Tokens

```css
:root[data-theme="dark"] {
  /* surfaces — four steps, no more. Deep forest green, a warm cast in every step. */
  --canvas:        #081D12;   /* page background — deep forest green */
  --surface:       #0D2A1C;   /* cards, panels, inputs */
  --elevated:      #143724;   /* dropdowns, dialogs, popovers, hover states */
  --sunken:        #05140C;   /* code blocks, output wells, terminal areas */

  /* lines — green-tinted hairlines. Cards are defined by a border, not a shadow. */
  --line:          #244635;   /* default hairline */
  --line-strong:   #345A47;   /* hover, focus-within, active row */

  /* text — warm cream, faintly yellow-green */
  --text:          #F1F5EC;   /* primary */
  --text-muted:    #A9C1B3;   /* secondary, labels, meta */
  --text-faint:    #7A9586;   /* placeholders, disabled, timestamps */

  /* accent — the acid LIME. Actions, links, focus rings, selected states.
     One hue, three roles: action, light (--glow), data (chart fills). Never a second
     action colour. Lime is LIGHT, so text ON accent is dark forest ink, not white. */
  --accent:        #CCF84E;
  --accent-rgb:    204 248 78;  /* channels, for rgb(var(--accent-rgb) / a) glows and borders */
  --accent-hover:  #DAFB7A;
  --accent-quiet:  rgba(204, 248, 78, 0.15);   /* tinted backgrounds */
  --accent-text:   #081D12;                     /* dark forest ink on top of --accent */

  /* illumination — a brighter LIME companion. DATA AND LIGHT ONLY, never an action colour.
     It exists so charts and glows can read "electric" without inventing a second button hue.
     If it ever fills a button or marks a link, that is the bug. */
  --illuminate:       #D8F56A;
  --illuminate-quiet: rgba(216, 245, 106, 0.14);

  /* light as a material (§1). The hero's lime glow; scarce in the app (§ two intensities). */
  --glow:          rgba(170, 230, 80, 0.3);

  /* status — semantic only. Never decorative. Emerald stays distinct from the lime accent
     so "live" never reads as "action". */
  --live:          #34D399;   /* running, success, active membership, verified key */
  --live-quiet:    rgba(52, 211, 153, 0.14);
  --warn:          #E6BB45;   /* pending, locked, coming soon, missing key */
  --warn-quiet:    rgba(230, 187, 69, 0.14);
  --danger:        #E0705F;   /* error, invalid key, destructive */
  --danger-quiet:  rgba(224, 112, 95, 0.14);
}

/* Single dark identity for now: the light block MIRRORS dark, so a stale `light`
   preference (or an OS forcing it) can never fall back to a broken palette. The genuine
   cream-green light theme is a deferred marketing milestone; when it lands, these diverge. */
:root[data-theme="light"] {
  --canvas:        #081D12;
  --surface:       #0D2A1C;
  --elevated:      #143724;
  --sunken:        #05140C;

  --line:          #244635;
  --line-strong:   #345A47;

  --text:          #F1F5EC;
  --text-muted:    #A9C1B3;
  --text-faint:    #7A9586;

  --accent:        #CCF84E;
  --accent-hover:  #DAFB7A;
  --accent-quiet:  rgba(204, 248, 78, 0.15);
  --accent-text:   #081D12;

  --illuminate:       #D8F56A;
  --illuminate-quiet: rgba(216, 245, 106, 0.14);
  --glow:          rgba(170, 230, 80, 0.3);

  --live:          #34D399;
  --live-quiet:    rgba(52, 211, 153, 0.14);
  --warn:          #E6BB45;
  --warn-quiet:    rgba(230, 187, 69, 0.14);
  --danger:        #E0705F;
  --danger-quiet:  rgba(224, 112, 95, 0.14);
}
```

### Rules

- **One accent per screen — one hue, three roles.** `--accent` (lime) marks the single most
  important *action*; if a screen has two lime buttons, one of them is wrong. The evolution:
  that one hue may *also* appear as **light** (`--glow`) and as **data** (chart fills). Same
  lime, three roles — action, light, data — and still never a second *action* colour.
- **Text on lime is dark, not white.** Lime is a light colour; `--accent-text` is a deep forest
  ink (`#081D12`). A white label on a lime button is unreadable — the one reskin gotcha, since
  the old cobalt took white. Any on-accent text uses `--accent-text`.
- **`--illuminate` is not an accent.** The brighter lime is for data visualisation and lighting
  only: a chart's second series, a sparkline's lit endpoint, a highlight inside a glow. It never
  fills a button, marks a link, or signals a state. The moment it behaves like an action, it
  has become a second accent — which is the one thing the rule above forbids.
- **Light is scarce and motivated.** `--glow` is *one* soft radial per view, placed as if a
  real lamp sat behind the hero or a single CTA — low opacity, no hard edge, never two in a
  viewport. It is a marketing device; in the app it is a whisper (a faint wash at the shell's
  top) or absent entirely. See the two intensities in §1.
- **Status colors are never decoration.** Green means it's actually running or actually
  succeeded. Amber means the user actually has to do something. Red means something actually
  broke. Nothing is colored to look nice.
- Tinted backgrounds (`--*-quiet`) are for chips, banners, and selected rows. Never for
  large surfaces.
- Every colored chip and banner also carries a text label or an icon. Color alone never
  carries meaning — 8% of your male users can't reliably distinguish red from green.
- Contrast floor: 4.5:1 for body text, 3:1 for text ≥ 18px and for UI borders. Check it.

### The premium layer — correct and incorrect

The whole risk of this evolution is that glow, glass, cyan, and the serif quietly spread until
the product looks like every other AI template. These examples are the guardrail. `✓` is
correct; `✗` is a design bug, not a matter of taste.

**Glow** (`--glow`)
- ✓ One soft radial behind the landing hero, fading to nothing by 60–70% of its box.
- ✓ A faint wash beneath a single primary CTA on a marketing section.
- ✗ A glow behind every section, or two glows in one viewport.
- ✗ Any glow on `/dashboard`, `/admin`, a settings panel, or a tool card. The app is lit by a
  whisper at most — a single faint top wash on the shell, or nothing.

**Glass** (`--glass`, `--glass-top`)
- ✓ A floating dashboard mockup in the marketing hero, with the light-catching top border.
- ✓ The run-moment surface (§8) — the one signature interaction that earns glass in the app.
- ✗ Glass on a tool card, a nav rail, a settings panel, a table, or any admin surface.
- ✗ Glass as a page background, or on more than one or two elements in a single view.

**Brighter lime** (`--illuminate`)
- ✓ The second series in a chart; a sparkline's lit endpoint; a highlight inside a glow.
- ✗ An illuminate button, link, or active-nav state. That makes it a second action accent.

**Editorial serif** (`--font-serif`, italic)
- ✓ One or two lifted words in a marketing headline: "ship a new tool every *week*".
- ✗ Body copy, a UI label, a button, a full headline set in it, or *anything* in the app.

**Radius** (`--radius-xl`, 18px)
- ✓ A large marketing surface — a hero mockup, a pricing-style panel.
- ✗ `--radius-xl` anywhere in the app. Cards, inputs, and panels stay at 6 / 10 / 14.

---

## 3. Typography

Type is where this product gets its personality. Four faces, four jobs, no exceptions — and
the fourth is a spice, not a staple.

```css
--font-display: 'Sora', system-ui, sans-serif;            /* 300, 400, 600, 700 */
--font-sans:    'Instrument Sans', system-ui, sans-serif;  /* 400, 500, 600 */
--font-mono:    'JetBrains Mono', ui-monospace, monospace; /* 400, 500 */
--font-serif:   'Instrument Serif', Georgia, serif;        /* 400 italic — MARKETING EMPHASIS ONLY */
```

> **Rendering note.** These four are loaded by `next/font`, which sets `--font-sora` etc. on
> `<body>`. The `--font-display` / `--font-sans` aliases are declared as *real* variables on
> `<body>` (not only as `@theme inline` tokens), because the hand-authored type-scale
> `@utility` rules reference `var(--font-display)` directly — an inline-only token resolves to
> empty there and silently drops to a system font. If a heading ever looks like the OS default,
> that variable chain is broken. See the `body { --font-* }` block in `globals.css`.

**Sora** for display: geometric, slightly unusual letterforms, technical without being cold.
Used only for page titles and the landing page. Never for UI chrome. In the "Spark" identity
the big display sizes are set **thin** (300–400 weight, wide) the way the reference sets its
hero words; **emphasis is a bold or serif span inside the line, never the whole heading.**
Working-UI titles (`h1` and smaller) stay solid — thin type is a marketing gesture, not a
legibility tax on every page header.

**Instrument Serif**, italic, is the one editorial note — the single premium-layer addition to
type. It carries **one or two emphasis words** inside a marketing headline ("ship a new tool
every *week*"), never a whole heading and never a full sentence. It pairs with Instrument Sans
by design — same family intent — so it reads as considered, not as a random serif bolted on.
It is a spice: **marketing only, and sparing even there.** It never appears in the
authenticated app, in body copy, in a UI label, or on a control. If it isn't a word being
*lifted* for effect on a public page, it isn't serif.

**Instrument Sans** for everything in the interface. It is not Inter. It has a little more
character in the terminals and a tighter rhythm, and it stops the app from looking like every
other Tailwind starter.

**JetBrains Mono** is the thread that ties the product together, and it is used *with meaning,
never for texture*. Mono says "this is machinery, this is a real value, this came from a
system." It appears on exactly these things and nothing else:

- tool slugs (`youtube-lead-finder`)
- run IDs (`run_a1b2c3d4`)
- timestamps and durations (`2.4s`, `14 Jul 2026`)
- version numbers (`v1.2.0`)
- status labels in chips (`RUNNING`, `LOCKED`)
- provider names on key chips (`needs: openai`)
- JSON output, code blocks, handler names
- shipping-log dates

If it isn't a machine-generated or machine-shaped value, it isn't mono.

### Scale

Base is **15px**, not 16. It's deliberate: a denser, more instrument-like rhythm, and it
reads as considered rather than default.

| Token | Size / line-height | Weight | Tracking | Face | Use |
|---|---|---|---|---|---|
| `display-xl` | 54 / 1.04 | 300 | -0.02em | display | Landing hero only (thin) |
| `display-l` | 36 / 1.12 | 400 | -0.015em | display | Section heads, tool page title (thin) |
| `h1` | 26 / 1.25 | 600 | -0.01em | display | Page titles in the app |
| `h2` | 20 / 1.35 | 600 | -0.005em | sans | Card headers, section titles |
| `h3` | 16 / 1.4 | 600 | 0 | sans | Sub-sections, dialog titles |
| `body` | 15 / 1.6 | 400 | 0 | sans | Default |
| `body-strong` | 15 / 1.6 | 500 | 0 | sans | Emphasis inside body |
| `small` | 13 / 1.5 | 400 | 0 | sans | Secondary text, help text |
| `label` | 13 / 1.4 | 500 | 0 | sans | Form labels |
| `eyebrow` | 11 / 1.3 | 600 | 0.08em | sans | UPPERCASE section markers |
| `mono` | 13 / 1.5 | 400 | 0 | mono | Values, IDs, code |
| `mono-chip` | 11 / 1 | 500 | 0.04em | mono | Status chips |

### Rules

- **Sentence case everywhere.** Buttons, headings, labels, menu items. Never Title Case, never
  ALL CAPS except `eyebrow` and `mono-chip`.
- Body text maxes out at **68 characters** per line. Set `max-width: 62ch` on prose.
- Never center-align a paragraph longer than two lines.
- Numbers in tables use `font-variant-numeric: tabular-nums`. Always.
- No text below 11px. Ever.

---

## 4. Space

4px base unit. These are the only spacing values that exist:

```
4  8  12  16  20  24  32  40  56  72  96
```

If a gap wants to be 18px, it is 16 or 20. There is no 18.

| Context | Value |
|---|---|
| Icon → label | 8 |
| Inside a chip | 4 / 8 |
| Inside an input | 10 / 12 |
| Inside a button (md) | 10 / 16 |
| Inside a card | 20 |
| Between form fields | 20 |
| Between cards in a grid | 16 |
| Between sections in a page | 40 |
| Between sections on the landing page | 96 |
| Page gutter (mobile / desktop) | 20 / 32 |

**Content width:** app pages max out at 1200px. The tool runner uses the full width. Prose
(tool descriptions, guides, emails) maxes at 720px.

---

## 5. Shape

```css
--radius-sm:  6px;    /* inputs, buttons, chips, checkboxes */
--radius-md:  10px;   /* cards, panels, output blocks */
--radius-lg:  14px;   /* dialogs, sheets, popovers */
--radius-xl:  18px;   /* MARKETING ONLY — large hero surfaces, floating mockups. Never in-app. */
--radius-pill: 999px; /* status pills, avatars, tag filters */
```

That's the whole vocabulary. Nothing is square. Nothing is a giant blob. The app uses only
`sm / md / lg`; `--radius-xl` is a marketing-tier value for large, floating surfaces, and it
is the ceiling — nothing rounder than 18px exists anywhere (see the two intensities in §1).

**Borders are the primary structural device.** Every card, input, panel, and table is defined
by a `1px solid var(--line)`. Not by a shadow, not by a fill difference. This is what gives
the product its precise, instrument-panel feel, and it's why the palette needs a real
hairline color instead of a translucent white.

---

## 6. Elevation

Shadows are **only** for things that float above the page. A card that sits in the layout gets
a border and nothing else.

```css
--shadow-pop:   0 4px 12px -2px rgba(0,0,0,0.32);   /* dropdown, tooltip, toast */
--shadow-modal: 0 24px 56px -16px rgba(0,0,0,0.60); /* dialog, sheet */
--shadow-float: 0 34px 90px -30px rgba(90,170,60,0.45); /* MARKETING floating cards only.
                   Green-lit, not neutral black — a LIT shadow, as if the lime glow cast it. */
```

In light mode, halve the opacity of pop, modal, and float. **In-app content cards still get no
shadow** — border and hover-lift only; that rule is unchanged and load-bearing. The exceptions
are marketing-tier: a floating hero card may take `--shadow-float` (soft, green-tinted — a lit
shadow, never a grey one), and glass surfaces carry their own light. Neither ever appears on a
dashboard.

### Grain — the Spark texture

A single fixed, screen-locked film of fractal noise (`.grain`, `mix-blend-mode: soft-light`,
opacity ~0.4) sits over the whole app and marketing ground, so the flat green fills read as a
graded surface rather than a plastic gradient. It is mounted **once** per page tree (the app
shell and the marketing layout each mount one), sits above the shell chrome but below portaled
overlays (dialogs, the palette), and never intercepts a pointer. It is atmosphere, not an
element — nothing is ever placed "on" the grain.

### The Spark mark

The brand mark is a **twelve-petal daisy/asterisk** (`components/brand/spark-mark.tsx`),
petals in `currentColor` so it takes the accent from its wrapper, with a pale-lime center pip.
It replaces the old gradient square as the logo (app shell + marketing header) and is always
decorative (`aria-hidden`) — never a substitute for the "Build & Launch" wordmark beside it.

### Glass — the material, and where it is allowed

Glass is the premium layer's most dangerous tool: it is gorgeous once and cheap five times.
The tokens exist; the discipline is that they touch almost nothing.

```css
/* Scarce and motivated (§1, §2). Marketing mockups + the run moment (§8) ONLY. */
--glass:       rgba(16, 42, 33, 0.60);      /* dark: green translucent surface, sits over a glow */
--glass-top:   rgba(205, 242, 150, 0.22);   /* the light-catching lime top edge — this sells it */
--glass-edge:  rgba(160, 210, 120, 0.08);   /* the dimmer side and bottom edges */
/* apply with: backdrop-filter: blur(20px) saturate(1.5); border-top uses --glass-top,
   the other edges use --glass-edge. (Light mode mirrors dark for now — see §2.) */
```

### Light beams — the hero's signature (marketing only)

The landing hero's lime-lit green sky is fanned by **soft light beams** — faint god-rays descending
from the top, built from a blurred, masked conic gradient (`.hero-beams`), purely decorative
and static (so reduced-motion is a no-op). They are the loudest single element in the product
and they live in **exactly one place**: the landing hero. Beams never appear in the app, never
on a content page below the hero, never twice in a view. Like glass, their scarcity is the
whole reason they read as premium rather than as noise.

- Glass appears on **exactly two kinds of surface**: floating marketing mockups, and the run
  moment (§8) — the one signature interaction that earns it in the app.
- The **top edge is brighter** than the sides. That single asymmetry — light catching the top —
  is what makes glass read as a lit pane instead of a grey blur. Get it right or don't use glass.
- Glass always sits over something lit (a glow, an image). Glass over flat canvas is just a
  murky panel; it needs light behind it to become glass.
- Never on content cards, nav, tables, inputs, settings, or admin. If you are reaching for glass
  on a surface a member operates daily, the answer is a border (§5) — see §2 for the examples.

---

## 7. Motion

Motion is what makes this feel expensive. It is also the fastest way to make it feel cheap.
The discipline: **short, few, purposeful.**

```css
--dur-micro:  120ms;   /* hover, press, checkbox, color change */
--dur-enter:  200ms;   /* dropdowns, dialogs, toasts, tooltips */
--dur-layout: 320ms;   /* panels, drawers, height changes, reordering */
--dur-moment: 640ms;   /* the run choreography ONLY. Nothing else earns this. */

--ease:       cubic-bezier(0.2, 0.8, 0.2, 1);    /* default */
--ease-enter: cubic-bezier(0.16, 1, 0.3, 1);     /* things arriving */
--ease-exit:  cubic-bezier(0.4, 0, 1, 1);        /* things leaving, faster */
```

### Rules

- **Animate `transform` and `opacity` only.** Never `width`, `height`, `top`, `left`,
  `margin`, or `box-shadow`. If you need a height transition, use `grid-template-rows: 0fr →
  1fr`, which is GPU-cheap.
- Cards on hover: `border-color` shifts to `--line-strong` and `translateY(-1px)`. Never
  `scale()`. Scaling cards is the single most common tell of an AI-generated interface.
- Exits are faster than entrances (`--dur-micro` out, `--dur-enter` in). Things should feel
  eager to get out of the way.
- Lists that appear together stagger at **40ms** intervals, capped at 8 items. Beyond that,
  everything after the 8th arrives at once. A 30-item stagger is a loading screen pretending
  to be a design.
- Nothing loops forever except a genuine indeterminate progress indicator.

### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Opacity fades may remain. Everything else snaps. The run choreography degrades to: status
text changes, output appears. It still communicates; it just doesn't perform.

---

## 8. The run choreography — the signature

This is the one screen to get perfect. Read it twice.

**Layout.** On desktop, a two-panel split: the form on the left (420px, fixed), the output on
the right (fluid, fills the rest). A `1px` divider between. On mobile, they stack: form first,
output below, and the Run button becomes a sticky bottom bar.

**Before the run.** The output panel is not empty-grey-nothing. It shows a `--sunken` well
with a single centered line in `--text-faint`, `mono`: the tool's slug, and under it, in
`small`, one line describing what will appear here. It's a stage waiting for its actor.

**The sequence, on click:**

1. **0ms** — The Run button's label swaps to `Running` and a small indeterminate dot begins
   pulsing to its left. The button width is locked (measured before the swap) so nothing
   jumps. The button stays enabled-looking but is not clickable.
2. **0ms** — A **2px indeterminate progress line** appears along the top edge of the output
   panel, in `--accent`. It sweeps left-to-right on a 1.4s loop. This is the only infinite
   animation in the product, and it is honest: we truly don't know how long the tool will take.
3. **80ms** — The waiting well cross-fades out and a **skeleton of the actual output shape**
   fades in, built from the tool's `output_schema`. If the tool returns a table, the skeleton
   is a table. If it returns markdown, the skeleton is text lines of varying width. The user
   sees the shape of their answer before the answer arrives. Skeletons shimmer with a slow
   opacity pulse — `0.5 → 0.8 → 0.5` over 1.6s. **Never a shimmer-gradient sweep.**
4. **A status pill** sits at the top-right of the output panel, `mono-chip`, tracking state:
   `QUEUED` (faint) → `RUNNING` (accent, with a pulsing dot) → `DONE` (live) or `FAILED`
   (danger). The transitions are colour + text, 120ms, no movement.
5. **On success** — the progress line completes to 100% and fades. The skeleton cross-fades
   out over 160ms. Then the real output blocks arrive: each one fades in from
   `opacity: 0, translateY(8px)` over 200ms with `--ease-enter`, staggered 40ms apart.
6. **The receipt.** Under the last output block, a single quiet mono line appears:
   `2.4s · run_a1b2c3d4 · openai` — duration, run ID, provider used. Small, faint, factual.
   This detail is why the product feels like real machinery instead of a wrapper. Do not skip
   it, and do not make it big.
7. **The button** returns to `Run again`, and a `Save` / `Copy` / `Download` row appears
   beside the receipt.

**On failure** — the progress line turns `--danger` and fades. The output panel border goes
`--danger`. The panel shows, in order: what happened, in plain words; what to check; a Retry
button. See §12 for the exact voice.

**The 401 case is special.** If the provider rejected the member's key, this is not a generic
error. The panel says which provider rejected it, that the key has been marked invalid, and
gives a button that goes straight to the key vault, filtered to that provider. Most BYOK
failures are this. Design for it as a first-class path, not an edge case.

### The run is not a page state. It's a row.

Runs are async (CLAUDE.md §9): the member clicks Run, we hand the job to an Edge Function, and it
writes the result back minutes later. The run lives in the database, not in a React state variable. **They can close the
tab. They can close the laptop.** The run keeps going without them and it will be there when they
come back. This is a feature, and the design has to make them believe it.

So the choreography above is not "what happens after you click". It is **a rendering of whatever
state the row is in, whenever you happen to look at it.** Build it that way and the hard cases
disappear.

**Resumed, still running** — a cold load of a run that's still going. This is the state that
proves the promise, so it gets designed, not defaulted. It renders the *identical* live UI:
progress line sweeping, skeleton in the shape of this tool's output, `RUNNING` pill pulsing —
and subscribes to the row over Realtime. The **only** difference from a live run is a single
`--text-faint` `small` line under the status pill:

> Started 4 minutes ago. You can close this — it'll keep going.

No "reconnecting", no "restoring session", no spinner-before-the-spinner. The member must not be
able to tell whether they have been watching for two minutes or just walked back to their desk.
Any UI that reveals the difference is a bug.

**Resumed, finished** — a cold load of a completed run. **No choreography.** The output is simply
*there*, on first paint, with the receipt line. Do not replay the entrance stagger. The
choreography is the payoff for *waiting*; performing it for someone who wasn't waiting is a lie,
and worse, it's a lie that costs them 640ms before they can read their answer. Animation earned
by an event, never by a page load.

**Leaving mid-run** — nothing to do, and that's the point. No "are you sure?" dialog, no beforeunload
prompt. The Run button's state, after the row is created, is a link, not a lock. If the member
navigates away, a toast: *"Still running. It'll be in your run history."* with a `[View run]`
action. One toast, then silence.

**Coming back to a run they missed** — the notification bell and `/dashboard/runs` are the
recovery path. A finished run they never saw is not "unread"; it's just a run. Don't badge it,
don't celebrate it, don't make them dismiss anything.

### The three states, plainly

| Row state | What the panel shows |
|---|---|
| `queued` / `running`, started by you, in this tab | The full choreography, live |
| `queued` / `running`, loaded cold | The same live UI + "Started N minutes ago. You can close this." |
| `success` / `error` / `timeout`, loaded cold | The finished output, instantly, no animation |

One component. Three inputs. If you find yourself writing a second output panel for the "resumed"
case, stop — you've built the wrong thing.

**`timeout` is its own state, not an error.** The tool was killed at the platform's wall-clock
limit, or died without writing a result; the reaper marked it. The member did nothing wrong and their key wasn't charged. Say so. See §12.

---

## 9. Components

The complete inventory. Nothing outside this list gets built without adding it here first.

### Button

Sizes: `sm` (32px tall, 13px text) · `md` (38px, 15px) · `lg` (44px, 15px, landing CTAs only).

| Variant | Fill | Border | Text | Use |
|---|---|---|---|---|
| `primary` | `--accent` | none | `--accent-text` | The one main action per screen |
| `secondary` | `--surface` | `--line` | `--text` | Everything else |
| `ghost` | transparent | none | `--text-muted` | Toolbar, icon buttons, table row actions |
| `danger` | transparent | `--danger` | `--danger` | Destructive. Fills `--danger` on hover. |

Every button implements six states: **rest, hover, active (`translateY(1px)`), focus-visible,
disabled, pending.**

**Pending state:** the label is replaced by a spinner *at the measured width of the label*, so
the button does not resize. Every button that triggers an async action has one. No exceptions.

**A disabled button always has a tooltip explaining why.** A dead button with no explanation is
a bug, not a design.

### Input / Textarea / Select

- `--surface` fill, `1px --line` border, `--radius-sm`, 38px tall (textarea: min 96px).
- Hover: border → `--line-strong`. Focus: border → `--accent` + a 2px `--accent-quiet` ring.
- **Labels are always visible, above the field.** Placeholders are examples, never labels. A
  placeholder-as-label disappears the moment someone types, and then they can't check their
  own work.
- Help text sits *below* the field in `small`/`--text-muted`. Errors replace it in
  `--danger` with a small icon.
- Errors appear on blur, not on keystroke. Nobody wants to be shouted at mid-word.
- Required fields get a `--danger` asterisk. Optional is the exception; mark the exception.

### Card / Panel

The standard content surface, and the authenticated app's main cohesion lever. `--surface`
fill, `1px --line` border, **`--radius-lg`** (matching the flagship tool card), 20px padding,
and a **light-catching top edge** — the top border is `--line-strong` while the other three
sides stay `--line`, so the panel reads as lit from above. That top edge is the motif shared
by the tool card, the glass footer, and the shell; it is what makes a grid of panels feel
designed rather than boxed. **No shadow** — static content does not float (§6). Hover only if
interactive: border → `--line-strong`, `translateY(-1px)`, 120ms.

Built once as **`<Panel>`** (and `<Panel flush>` for list/table containers, which drop the
padding and clip their rows to the radius). A titled section inside a panel uses
**`<SectionHeader icon=… title=… description=… />`**, which carries the icon-tile motif from
the shell. Never hand-roll a `rounded-* border bg-surface` container — reach for `<Panel>`.

**Elevation & radius nesting.** Larger radius outside, smaller inside — that nesting is what
reads as intentional: outer panels / cards / list-containers `--radius-lg` (14px) → inner
sub-panels and icon tiles `--radius-md` (10px) → inputs / buttons `--radius-sm` (6px) →
status and key chips `--radius-pill`. Shadows appear only on things that genuinely float
(dialogs, popovers, the run moment), never on a resting panel.

### Callout

An inline, semantic notice — a tool in maintenance, a missing key, a saved draft, the
data-vs-behaviour note in the tool editor. One shape (`<Callout tone=… icon=… action=…>`): a
lit hairline panel tinted by tone, an optional leading icon, an optional trailing action.
Tones map to the status palette — `info` (accent), `warn`, `danger`, `success` — and the
tone carries the meaning; color is never decoration (§2). Replaces every hand-rolled
`border-warn bg-warn-quiet`-style banner.

### ToolCard — three states, and they matter

The tool card is the most-seen component in the product. It appears on the landing page, the
public catalog, and the member dashboard. It has exactly three states:

**Unlocked** — icon, name, `mono` slug, tagline, category chip, and the key chip (below).
Primary action: **Run**.

**Locked** — the exact same card, at full opacity, **with the name and tagline fully legible**.
Do not blur it. Do not grey it out. Desire needs an object; hiding the tool from someone who
wants it is how you lose them. The only differences: a small lock icon top-right, and the Run
button is replaced by a `secondary` button reading **Apply for access**. A `--warn-quiet` mono
chip explains the gate: `members only`.

**Coming soon** — same card. Instead of a slug, a `--warn-quiet` chip reading `coming soon`.
The action is **Notify me**, which toggles to `We'll tell you` on click, optimistically. This
is your demand-measurement instrument; make it a single, frictionless click.

### The key chip — three states, not two

A tool's `required_providers` chip has to distinguish *verified*, *present but unproven*, and
*missing*. Two states can't, and the difference is not cosmetic: a key we've never verified might
be a typo, and the member deserves to know that *before* they wait four minutes for a run to fail
on a 401.

`--live` in this system means "actually verified" — §2 is explicit that status colors are never
decoration — so an unverified key must not be green. It gets no color at all.

| Key state | Chip | Run button |
|---|---|---|
| **Verified** (`status = 'valid'`) | `--live-quiet` / `--live`, `mono-chip`: `openai ✓` | Enabled |
| **Unverified** (`status = 'unverified'`) | `--surface` + `--line` border, `--text-muted`, `mono-chip`: `openai` — no tick, no color. A *button*: clicking verifies it in place. | **Enabled.** We don't block on verification — a run is a verification, and blocking here would be friction for a key that's probably fine. |
| **Missing or invalid** | `--warn-quiet` / `--warn`, `mono-chip`: `needs: openai`. A *button* → key vault, pre-filtered to that provider. | Disabled, tooltip: *"Connect your OpenAI key to run this."* |

A tool with `required_providers = '{}'` shows **no chip at all** — not a chip reading "no key
needed". The absence is the message, and it's the quietest card on the page, which is exactly
right for the one a brand-new signup should click first.

A tool needing multiple providers shows one chip per provider, in schema order. Three chips is
the practical ceiling; if a tool needs four keys, the tool is the problem, not the card.

### Status pill

`--radius-pill`, `mono-chip`, 4px/8px padding, `--*-quiet` background, `--*` text. A 6px dot
before the label. The dot pulses (opacity 0.4 → 1 → 0.4, 1.6s) only in `RUNNING`.

`QUEUED` faint · `RUNNING` accent · `DONE` live · `FAILED` danger · `TIMEOUT` danger ·
`ACTIVE` live · `PENDING` warn · `LOCKED` warn · `INVALID` danger

### Table

Sticky header, `eyebrow` column labels, `1px --line` row dividers, **no zebra striping**
(the hairlines already do that job, and stripes make dense data noisy). Row hover: background
→ `--elevated`. Numbers tabular. Row actions live in a `ghost` icon button that appears on
hover but is *always present in the DOM* for keyboard users.

**On mobile, tables become cards.** Not horizontal scroll. Never horizontal scroll.

### Dialog

`--elevated`, `--radius-lg`, `--shadow-modal`, max 520px, the light-catching top edge. Enters
at `opacity 0, scale 0.98`, 200ms, `--ease-enter` — a CSS animation on mount, since the
subtree only exists while open. Backdrop `--backdrop`, no blur. Focus trapped and returned to
the trigger on close. Escape closes. Title is `h3`. The primary action goes on the right.
Built once as **`<Dialog open onClose title footer>`**; never hand-roll a modal.

**Destructive dialogs require typed confirmation** only when the action is irreversible and
affects someone else (revoking a membership, deleting a tool with run history). Otherwise a
plain confirm is enough — don't make me type "DELETE" to remove a draft.

### Toast

Bottom-right on desktop, top on mobile. `--elevated`, `--shadow-pop`, `--radius-md`. Slides in
from 12px, 200ms. Auto-dismiss at 4s. **One at a time** — a stack of toasts is a failure of
design. Every destructive toast carries an **Undo** for 4s, and Undo must actually work.

### Skeleton

`--elevated` fill, `--radius-sm`, matching the exact dimensions of what's coming. Pulses
opacity 0.5 → 0.8 → 0.5 over 1.6s. **No shimmer sweep gradient.** Built as **`<Skeleton>`**;
composed shapes (`CardGridSkeleton`, `ListSkeleton`, `PanelSkeleton`, `RunnerSkeleton`) are
the shape of each page and drive its route `loading.tsx`, so a navigation shows the answer's
shape before the data lands. Every data route also has an `error.tsx` (§12 voice, a Retry) and
the app a `not-found.tsx` (neutral copy — the access engine 404s on denial and must not hint).

### Empty state

Not a shrug. A centered block, max 400px: the icon sits in a **lit tile** (the same tile motif
as the shell nav and section heads, `--text-faint` on `--surface` with the top edge), then an
`h3`, one line of `small`/`--text-muted` explaining what goes here, and one `primary` action.
Built once as **`<EmptyState icon title description action>`** so every empty screen — dashboard,
runs, keys, requests, users, codes — is the same component. See §12 for the copy.

### Embedded app (`runtime = 'iframe'`)

Some tools are whole apps we built elsewhere and embed. The hub's job on that screen is to
get out of the way: the app has its own design, its own signature moment, and its own idea of
what it looks like — hub chrome wrapped around it would produce two products arguing inside
one viewport.

So the embed is **focus mode**: the app takes the **entire viewport**, and the shell —
sidebar, top bar, page padding — does not render behind it at all. Framing an app inside the
dashboard made it read as a video playing inside another platform; handing it the screen makes
it feel like the member stepped *into* the app, with an obvious way back. The frame is:

- **One slim glass bar**, 56px, the same material as the shell's top bar (`--glass` + blur,
  hairline bottom): an `Apps` back button (the way out, always visible), a hairline divider,
  the tool's lit icon tile, its name (display face) over its `mono` slug — and, right-aligned
  on desktop, the one line of truth: *Your work stays in this app — it won't show in run
  history.* An embedded app keeps its own data, and saying so here prevents the member hunting
  `/dashboard/runs` for something that was never going to be there.
- The app itself fills everything below the bar: full-bleed, `--canvas` fill, no border, no
  radius — there is no hub surface left to seam against.
- The overlay sits above the shell (z-40; under the command palette) and enters with a fade,
  not a pop. Maintenance and embed-error states keep the normal shelled page — there is no app
  to hand the screen to.
- The iframe grants `clipboard-read; clipboard-write; fullscreen` via the permissions policy —
  the apps copy share links and go fullscreen for review, and without the grant those fail
  silently inside a frame.
- **No loading spinner over the frame.** The app renders its own loading state, and a hub
  spinner on top of an app spinner is two products saying "wait" at once.

**The reduced-motion rule does not reach inside the iframe.** We cannot style a document we
do not own, and the app is responsible for its own accessibility floor. TEMPLATE.md holds
every embedded app to the same floor, which is where that requirement belongs.

### Command palette (⌘K)

**Build it in Phase 4**, not Phase 1. It is still the single highest-leverage perceived-quality
feature in the product and it still costs about half a day — but in Phase 1 there are no tools,
no runs and no users, so it would fuzzy-search an empty array. Build it when there is something
to find. Fuzzy search across: tools, runs, admin pages, settings, theme toggle. For the admin, it
also searches users by name and email.

---

## 10. Layout

### App shell (`/dashboard`, `/admin`)

- **Left sidebar**, 240px, `--canvas` background, `1px --line` right edge. Collapses to icons
  at 1024px, becomes a bottom sheet under 768px.
- Nav items: 36px tall, `--radius-sm`, `body` text. Active: `--accent-quiet` background,
  `--accent` text, and a 2px `--accent` bar on the left edge.
- **Top bar**, 56px: page title (`h1`), then, pushed right — search (⌘K), notification bell,
  theme toggle, avatar menu.
- Admin gets a persistent `--warn-quiet` chip in the top bar reading `ADMIN`. You will
  eventually forget which account you're in. This prevents that.

### Landing page

**This order is the one that ships.** CLAUDE.md §8 summarizes the landing page in passing and
lists the sections in a different order; that summary is not the spec. This file is. The
difference matters: "how access works" has to land *before* the tool grid, so that a stranger
scrolling into a wall of locked cards already knows why they're locked and what to do about it.
A locked card is only frustrating if you don't yet know the door has a handle.

The order, and nothing else:

1. **Hero.** The headline states what the product does in one plain sentence. Under it, one
   sentence on how access works. Two buttons: `Apply for access` (primary), `Browse the tools`
   (secondary). No image. No video. No gradient. The restraint *is* the statement.
2. **The Shipping Log** — the signature. A vertical rail down the left, hairline, with a small
   node at each entry. Each entry: the launch date in `mono` on the left of the rail, and on
   the right, the tool name (`h2`), its version chip, its one-line tagline, and a link. Newest
   first. It renders straight from the `tools` table, so it grows every time you ship — a
   design that gets *better* the more you work is the correct design for this business.
   Numbering is legitimate here: the content genuinely is a dated sequence, and the sequence
   is the argument.
3. **What you get.** Three short columns. Plain language. No icons-in-circles.
4. **How access works.** Four steps: Apply → Get approved → Connect your keys → Run.
   Numbered, because it is genuinely a sequence.
5. **Tool grid.** The full catalog, locked cards, full opacity.
6. **One closing CTA.** The same apply button. Same words.

No testimonials until real ones exist. No logo bar. No stats you had to invent.

---

## 11. Responsive

Breakpoints: `640` `768` `1024` `1280`.

Design mobile-first for the app, desktop-first for the admin (nobody approves applications on
a phone — but make it *work* there anyway, because you will).

Non-negotiable mobile rules:

- Tap targets ≥ 44px.
- Tool runner: form stacks above output, Run button is a sticky bottom bar.
- Tables become cards.
- Sidebar becomes a bottom sheet.
- The command palette is reachable from a top-bar icon, since there's no ⌘K.
- Nothing scrolls horizontally. Nothing.

---

## 12. Voice and copy

Copy is design material. It's most of what the user actually experiences.

### Rules

- **Sentence case.** Everywhere.
- **Active voice, always.** The button says what happens: `Save changes`, not `Submit`.
- **A word keeps its meaning through the whole flow.** The button says `Run` → the state says
  `Running` → the toast says `Run complete`. Never `Run` → `Processing` → `Success!`.
- **Name things the way the user thinks about them.** They connect a *key*, not a credential.
  They *run* a tool, they don't *execute a workflow*. They *apply*, they don't *submit an
  application request*.
- **Errors don't apologize and are never vague.** Say what happened, then what to do. No
  "Oops!" No "Something went wrong." No exclamation marks.
- **No filler.** Delete "please", "simply", "just", "easily". If a sentence survives its own
  deletion, delete it.

### The screens that matter most

**Dashboard, no access yet:**
> **Nothing here yet**
> Tools unlock when your application is approved. It usually takes a day.
> `[Check your application]`

**Dashboard, application pending:**
> **You're in the queue**
> Applied 2 days ago. I review these personally, usually within 48 hours. In the meantime,
> three tools are open to everyone — no approval, no key needed.
> `[Try the open tools]`

**Dashboard, approved, tools waiting:**
> **3 tools unlocked**
> `[grid]`

**Key vault, empty:**
> **No keys connected**
> Tools run on your own API keys, so you pay your provider directly and nothing runs through
> my bill. Most tools need one key. Some need none.
> `[Connect a key]`

**Key vault, what we do with the key — this exact wording, and nothing stronger, anywhere:**
> Your key is encrypted before it's stored. No screen in this product will show it back to you —
> or to me. The only thing that can read it is a tool you run, and the apps you install — the
> desktop app, the browser extension — each only after you allow it, one provider at a time. A
> leaked database is useless without a key I keep off the server.

> **Amended twice — desktop app, then browser extension.** The sentence used to stop at "or to
> me", which was true while every tool ran inside our own Edge Functions. The desktop app reads a
> decrypted key onto the member's own machine; the UpworkPilot extension reads one into their
> browser. Each time, the old wording became an over-promise — exactly the thing the note below
> says not to write — and each time the clause naming the case is the repair, not a softening.
> Consent is per-client and per-provider, revocable at `/dashboard/keys/permissions`, and every
> read is listed there.

> **The permissions screen is where the difference gets said, not here.** A desktop app and a
> browser extension are not equally safe places to keep a key, so they do not share a disclosure:
> the extension's names the three things that are actually different — it runs alongside the pages
> you visit, it updates itself silently through the Chrome Web Store, and its code is readable
> JavaScript on your machine — and then states the memory-only commitment along with the fact that
> no server can enforce it. That disclosure is longer than the desktop's. Leave it longer. Padding
> the shorter one to match would be filler (§12), and trimming the longer one would be a softening
> dressed up as consistency.

> The temptation is to write "not even I can read it." Don't. I hold the encryption key and the
> database credentials; with enough determination I could decrypt anything in here, and the
> people this product is for know that. The sentence above is true in every clause, and a claim
> that survives scrutiny is worth more than one that flatters us. Never soften it and never
> inflate it.

**Run history, empty:**
> **No runs yet**
> Every tool you run is saved here — inputs, outputs, and the exact time it took.
> `[Pick a tool]`

**Run still going, on a page you just opened:**
> Started 4 minutes ago. You can close this — it'll keep going.

**Navigating away mid-run (toast):**
> Still running. It'll be in your run history.
> `[View run]`

**Run failed on a bad key:**
> **OpenAI rejected your key**
> The key ending in `••••a9F2` was refused. It may have been revoked, or it may be out of
> credit on OpenAI's side. Your run wasn't charged to anything.
> `[Update your key]`

**Run failed, tool error:**
> **The tool didn't finish**
> It ran for 38 seconds and returned an error: `rate limit exceeded`. This usually clears in
> a minute.
> `[Run again]`

**Run timed out — the tool never reported back:**
> **The tool never came back**
> It's been running for 10 minutes with no response, so I've stopped waiting. This is on my
> side, not yours, and nothing was charged to your key.
> `[Run again]`

**A file output that has aged out (30 days):**
> **File expired**
> Files are kept for 30 days. Everything else from this run is still here.
> `[Run again]`

(And on the runner, before they ever hit it, in `small` / `--text-muted` under the output:
*Files are kept for 30 days. Text output is kept forever.*)

**Tool in maintenance:**
> **Being rebuilt**
> This tool is offline while I fix something. It'll be back — you'll get a notification.

**Applications closed:**
> **Applications are closed right now**
> I open them up as I add capacity. Leave your email and you'll be first to know.

Notice what none of these do: apologize, use an exclamation mark, or make the user feel
stupid. The timeout copy takes the blame, because the blame is ours.

---

## 13. Accessibility — the floor, not the ceiling

Not a checklist to feel good about. These are bugs if they're missing.

- Every interactive element is reachable and operable by keyboard, in a sensible order.
- `:focus-visible` is a 2px `--accent` ring at 2px offset. **Never** `outline: none` without
  a replacement.
- Contrast: 4.5:1 body, 3:1 large text and UI borders.
- Labels are real `<label>` elements bound to their input. Placeholders are not labels.
- Icon-only buttons have an `aria-label`.
- The run status pill is an `aria-live="polite"` region, so a screen reader announces when a
  run finishes.
- Errors are tied to their field with `aria-describedby`.
- Dialogs trap focus and return it to the trigger on close.
- Color never carries meaning alone.
- `prefers-reduced-motion` is honoured, fully.

---

## 14. Implementation

### Tailwind v4, CSS-first

We are on **Tailwind v4**. There is **no `tailwind.config.ts`** — v4 is configured in CSS. The
tokens in §2–§7 are the source of truth and they live in `globals.css`, exposed to Tailwind
through `@theme`, so `bg-surface`, `text-muted`, `rounded-md`, and `duration-enter` all resolve
to the values in this document and nowhere else.

Theme switching stays on the **`[data-theme]` attribute**, exactly as §2 declares it. shadcn/ui
and Tailwind both default to a `.dark` *class*; we override that with a custom variant rather
than rewriting the selectors in this file, because the token block above is the contract and the
tooling bends to it, not the reverse:

```css
/* globals.css */
@import "tailwindcss";

/* Make `dark:` mean [data-theme="dark"], not .dark */
@custom-variant dark (&:where([data-theme="dark"], [data-theme="dark"] *));

:root[data-theme="dark"] { /* ...the §2 dark tokens, verbatim... */ }
:root[data-theme="light"] { /* ...the §2 light tokens, verbatim... */ }

@theme inline {
  --color-canvas:      var(--canvas);
  --color-surface:     var(--surface);
  --color-elevated:    var(--elevated);
  --color-sunken:      var(--sunken);
  --color-line:        var(--line);
  --color-line-strong: var(--line-strong);
  --color-text:        var(--text);
  --color-text-muted:  var(--text-muted);
  --color-text-faint:  var(--text-faint);
  --color-accent:      var(--accent);
  --color-illuminate:  var(--illuminate);   /* data + light only (§2) */
  /* ...and so on. Every token in §2 — including --glow, --glass, --glass-top,
     --glass-edge, and --shadow-float, wired the same way. No exceptions, no extras. */

  --radius-sm:   6px;
  --radius-md:  10px;
  --radius-lg:  14px;
  --radius-xl:  18px;   /* marketing surfaces only (§5) */

  --font-display: 'Sora', system-ui, sans-serif;
  --font-sans:    'Instrument Sans', system-ui, sans-serif;
  --font-mono:    'JetBrains Mono', ui-monospace, monospace;
  --font-serif:   'Instrument Serif', Georgia, serif;   /* marketing emphasis only (§3) */
}
```

The premium-layer faces load the same way the existing three do (`next/font`), and
`--font-serif` is registered only where marketing components can reach it. `--glow` and
`--glass` are used through small, named helpers (a `.glow` background layer, a `.glass` surface
class) rather than sprinkled inline — so "scarce and motivated" is enforced by there being one
place each lives, not by everyone remembering the rule.

`@theme inline` (not plain `@theme`) is what lets a utility resolve through the `var()` chain, so
one attribute flip on `<html>` reskins the entire app with no class churn and no flash.

The theme is set on `<html>` before first paint by a tiny blocking script reading
`localStorage` → `prefers-color-scheme`. A theme flash is a bug, not a tradeoff.

### The rest

- **Never a raw hex in a component. Never an arbitrary value** like `p-[18px]` — §4 says there
  is no 18.
- **shadcn/ui as the base**, restyled to these tokens. Do not use its defaults — the whole
  point is not looking like the default. Its generated components ship with `.dark` selectors
  and its own token names; retoken them on the way in, once, rather than patching them per screen.
- One component, one file, in `components/ui/` (primitives) or `components/tools/` (domain).
- If you write the same three Tailwind classes twice, it's a component.
- Every component supports both themes from day one. Never hardcode a dark-mode color.
- Fonts self-hosted via `next/font` with `display: swap`. No FOUT, no layout shift.
- Icons: **Lucide**, 16px in UI, 20px in nav, `1.5` stroke. Never mix icon sets. Never emoji.

### Before you call any screen done

- [ ] Zero raw hex codes, zero arbitrary spacing values in the component.
- [ ] Every async action has a pending state; every button that can be disabled has a tooltip.
- [ ] Loading is a skeleton shaped like the real content, not a spinner.
- [ ] The empty state sells and directs. It does not say "No data".
- [ ] The error state says what broke and what to do.
- [ ] It works at 375px wide.
- [ ] Tab through it with the mouse untouched. Everything is reachable, focus is always visible.
- [ ] Turn on reduced motion. It still works.
- [ ] Switch to light mode. It still looks intentional.
- [ ] Remove one thing. It's probably better now.

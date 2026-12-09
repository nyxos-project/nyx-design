# Nyx Design 3.0

Design system for NyxOS apps and shell surfaces.

**Lab:** `mockups/design-lab/`  
**Tokens & components:** `mockups/design-lab/css/mock.css`  
**Component catalog:** `mockups/design-lab/index.html`  
**Overlays:** `mockups/design-lab/overlays.html`, `mockups/design-lab/biometrics.html`  
**Full-app reference:** `mockups/design-lab/mockups/settings/` — Settings uses nearly every control; use it to see the system in context, not as the definition of the system.  
**Previous versions:** [docs/STYLE-v2.md](docs/STYLE-v2.md) (2.0), [docs/STYLE-v1.md](docs/STYLE-v1.md) (1.0).

---

## 1. Intent

Nyx Design 3.0 is a dark, dense, hairline UI language: satin controls, soft accent selection, and clear hierarchy without heavy chrome. Apps share one token set and one control recipe so Settings, Mail, Files, and shell overlays feel like one product.

---

## 2. Principles

1. **One accent for selection.** Interactive selection (on, checked, primary rim) uses `--accent`. Page identity uses `--section` for chrome only (kickers, tab underlines, preview atmosphere).
2. **Satin, not flat fill.** Controls share a light top-to-bottom wash, optional color glow, and a hairline rim (the Umbra tile recipe).
3. **Hierarchy by rim, not by fill weight.** Secondary → accent border → primary (thicker rim + glow) → danger → flat.
4. **Press sinks.** Active states deepen wash and add inset shadow; drill-ins deepen wash and nudge the chevron instead of squashing like a button.
5. **Density by default.** Comfortable information density: ~13.5px base type, 48px rows, tight group titles, hairlines between rows.
6. **Section color is atmosphere.** Each major area can tint chrome with `--section`; selected controls still resolve to `--accent`.

---

## 3. Foundations

### 3.1 Color

| Token | Role | Value |
|-------|------|--------|
| `--bg` | App canvas | `#0d0e12` |
| `--bg-deep` | Deeper backdrop | `#08090d` |
| `--sidebar` | Navigation rail | `#0a0b0f` |
| `--header` | Top bar | `#0d0e12` |
| `--card` | Group surface | `#191a21` |
| `--card-2` / `--raised` | Raised surface | `#1f2028` |
| `--text` | Primary text | `#e7e8ee` |
| `--dim` | Secondary text | `#a2a5ba` |
| `--mute` | Tertiary / captions | `#8a8ea8` |
| `--accent` | Selection & brand accent | `#3d8ae8` |
| `--accent-soft` | Soft selection wash | accent ~18% |
| `--nav-active` | Nav selection wash | accent ~16% on bg |
| `--danger` | Destructive | `#f2655f` |
| `--line` / `--hair` / `--edge` | Dividers & rims | low-alpha text mixes |
| `--field` | Field / search fill | text ~3.5% |
| `--track` | Switch / slider track | text ~10% |
| `--shadow` | Depth | `#060609` |

### 3.2 Type

| Spec | Value |
|------|--------|
| Family | Inter, system UI |
| Base | **13.5px / 1.35** |
| Titles | ~22px / 600 (page); group titles ~12px uppercase / 700 |
| Kickers | ~11px uppercase / 700, often `--section` |

### 3.3 Shape & space

| Spec | Value |
|------|--------|
| Card / control radius | **11px** (`--radius`, `--r-card`) |
| Small controls | **7px** (`--r-small`) |
| List row | min-height **48px**, padding **11px 14px** |
| Nav row | min-height **48px**, padding **6px 8px**, radius **10px** |
| Umbra tile (nav / badge) | **28×28**, radius **8px** |

---

## 4. Umbra tile

Shared recipe for colored marks (nav tiles, badges, app marks):

- Satin vertical wash from the background  
- Soft radial glow at top-left in `--tc` (tile accent)  
- Hairline rim in `--tc`  
- Glyph / letter in `--tc`

`--tc` is local color; selection chrome still uses `--accent` when the control is “on.”

---

## 5. Components

Catalogued in `index.html`; styled in `css/mock.css`.

### Buttons (`.btn`)

Same satin body at every level. Levels differ by rim:

| Level | Treatment |
|-------|-----------|
| Secondary | Default hairline |
| Accent | Thin accent border; glyph in accent |
| Primary | Thicker accent rim + outer glow |
| Danger | Danger border, text, glyph |
| Flat | Transparent; muted until hover (glyph included) |

**Glyphs:** Labeled buttons carry a leading `.btn-ico` (mask icon) at every level — secondary (Edit, Manage, Connect), accent, primary, danger, and flat (Open, Back). The label and glyph are one control; flat is not text-only. Icon-only buttons use `.ico-only` with the same `.btn-ico` set (plus, back, download, trash, and the rest in `mock.css`).

**Press:** sink + inset shadow. **Focus-visible:** soft outer halo (wider/lighter than primary’s idle glow).

### Toggles (`.toggle`)

38×22 switch. Off = track. On = accent wash + accent knob.

### Segmented control (`.seg`)

Mutually exclusive options in a field track; active segment uses accent wash.

### Chips (`.chip`)

Filters and presets. Active = accent wash + rim.

### Fields

- **Select** (`.select`) — satin control language  
- **Slider** (`.slider`) — track, fill, thumb, optional value  

### Rows & cards

- **Group title** — uppercase, mute  
- **Card** — `--card` fill, rounded, hairlines between rows  
- **Row** — title + optional description; trailing control  
- **Nav / drill-in row** — chevron; press deepens wash and nudges chevron  

### Choice cards & profiles

Selected = accent wash + **1.5px accent rim** (`--accent`).

- **Choice grid** (`.choice-card`) — e.g. GPU modes  
- **Power profiles** (`.pwr-profile`) — Quiet / Balanced / Fast  

### Action tiles (`.action-tile`)

Quick actions with tinted Umbra wash (Lock, Restart, Shut down). Danger variant uses `--danger`.

### App marks / defaults

Letter tiles with `--tc`; used in defaults lists beside selects.

### Theme tiles (`.theme`)

Appearance pickers with mini desktop preview. Selected rim uses `--accent`.

### Net / Wi‑Fi rows (`.net-row`)

List selection with signal glyph. On = accent rim; press deepens wash (same family as drill-ins).

### Tabs (`.tab`)

Page-level tabs under the page head. Active weight + underline in `--section`.

### Banners

Inline attention strips inside a page (e.g. update waiting).

### Subpanel

Drill-in content replacing or stacking under the main controls column (back control + groups).

### Preview / split

Controls column + sticky preview stage (label, caption, rich preview). Preview atmosphere may use `--section`.

### Badges / counts

Compact Umbra badges for counts and status.

---

## 6. App shell patterns

Patterns that compose an application window (as exercised in Settings):

| Region | Role |
|--------|------|
| **Header** | Brand mark + name; centered search field (~28px, track up to 420px) |
| **Sidebar** | Category nav (~248px): Umbra tile + name + optional sub line; active soft accent wash |
| **Page head** | Kicker (`--section`) · title · about · optional config action · tabs |
| **Page body** | Groups of cards; often a **split** with preview |
| **Search** | Lands on a control or tab when the app defines deep links |

These are layout conventions for Nyx apps, not Settings-only widgets.

---

## 7. Selection vs section

| Use | Token |
|-----|--------|
| Selected / on / primary interactive rim | `--accent` |
| Page kicker, active tab underline, preview glow | `--section` (falls back to `--accent`) |
| Umbra glyph / tile local color | `--tc` |

Do not drive button “selected” rims from `--section`.

---

## 8. Motion & interaction

| Interaction | Behavior |
|-------------|----------|
| Hover | Slightly brighter wash / hairline |
| Press (buttons, tiles, themes) | Sink + inset shadow |
| Press (drill-in / net rows) | Deeper wash; chevron nudge |
| Focus-visible | Soft outer halo |
| Reduced motion | Lab respects preference where demos animate |

---

## 9. Overlays & auth

Separate lab pages, same tokens:

| Page | Covers |
|------|--------|
| `overlays.html` | Menus, dialogs, toasts, system notifications, OSDs |
| `biometrics.html` | Face, fingerprint, security key, password unlock |

---

## 10. Reference surfaces

| Surface | Why it matters |
|---------|----------------|
| `index.html` | Isolated component specimens |
| `mockups/settings/` | End-to-end app using the full control set (nav, rows, toggles, choices, profiles, action tiles, gauges, auth patterns, splits) |
| `overlays.html` / `biometrics.html` | Transient and unlock UI |

When specifying a new Nyx app screen, start from tokens + components here; open Settings only to see how those pieces compose at scale.

---
seite: Foundations › Color & Variables (Seiten 3 + 4 der Foundations-Struktur)
stand: Entwurf Claude, Mo 7.12.2026 — Grundlage Variablen-Export 3.12.2026 (1650 Variablen)
sprache: Doku-Text EN, Anmerkungen DE
status: zur Durchsicht Selina
---

# Color & Variables — Entwurf

## ❓ Offene Fragen an Selina (max. 3)

1. **Dark Mode:** 200 von 267 Rollen haben im Modus «Dark» einen anderen Wert als in «Light». Ist Dark offiziell unterstützt, oder «vorbereitet, nicht freigegeben»? → bestimmt den Satz in Abschnitt A7.
2. **Altlasten benennen:** `Schemes/*`, `State Layers/*` (Material 3), `*Maincolors/not-use-Strong/*` und die `…-shadeXXX`-Rollen als «Legacy — do not use in new work» dokumentieren? (Meinung Claude: ja, ehrlich benennen statt verschweigen; Aufräumen ist Übergabe-Thema.)
3. **Freigabe neuer Rollen:** Wen nennen wir in A9 (Person/Rolle)? Hängt an der Antwort von Karin/Luca. Bis dahin Platzhalter «DS owner».

> Alles andere habe ich entschieden; Stellen mit ⚑ sind Annahmen, die du kurz bestätigen solltest.

---

# PART A — COLOR

## A1 Intro

Color in PDX is never applied directly. Every color a component uses comes from a **role**: a variable that names *what the color is for*, not what it looks like. Roles point to **theme ramps**, theme ramps point to the **base palette**. This keeps components stable when colors change, makes dark mode and future product themes possible, and lets designers and developers talk about the same thing.

## A2 The three layers

| Layer | Collection | What it holds | Example | Bind to components? |
|---|---|---|---|---|
| 1 Base | `01 Colors Base` | Raw color values in full ramps. No meaning. | `color/mint/intense/mint-50` | **Never** |
| 2 Theme | `02 Colors Alias` | Semantic ramps: which base hue is *Primary*, *Error*, *Accent-Purple* … | `Theme/Primary/Primary-500` | **Never** |
| 3 Roles | `03 Color Roles` | Purpose: where and why a color is used. Has Light/Dark modes. | `*Maincolors/Maincolors/primary` | **Always** |

**Example chain**

`color/mint/intense/mint-50` → `Theme/Primary/Primary-500` → `*Maincolors/Maincolors/primary` → fill of the *Filled button*

**Rule:** Components bind to roles only. If no fitting role exists, create one (see A8) — never bind to Base or Theme, not even "temporarily".

**Why**
- Change the brand color once in the Theme layer → every role and component follows.
- A role can point to a different shade in Dark mode or in another product theme; a direct base binding cannot.
- The role name documents intent. `surface-primary-shade960` tells you nothing; `*Surface/State/Tint/selected` tells you exactly when to use it.

> 🧩 Bau: neues Diagramm-Komponent `.Documentation/Layer-Diagram` (3 Spalten Base → Theme → Role, Pfeile, darunter eine echte Button-Instanz). Variante «Do» / «Don't» (Don't: Pfeil direkt von Base zum Button, rot durchgestrichen).

## A3 Base palette

- **19 hue families**: mint, grey, blue, darkblue, lightblue, green, linth-green, orange, yellow, red, purple, magenta, brown, func-green, func-red, func-orange, func-yellow, plus black and white.
- Each family has an **intense** and a **muted** ramp.
- **22 steps per ramp**: `00` (black) … `50` (the reference color) … `100` (white). The number roughly follows lightness: lower = darker, higher = lighter. Fine steps at the light end (`90, 92, 94, 95, 96, 98, 99`) exist for surfaces and subtle states.
- `func-*` families are the functional colors (success, error, warning, attention), tuned for contrast.
- **Ramps stay complete**, even if a step is not used today. Gaps make future themes and dark mode harder; unused base steps cost nothing.

> 🧩 Bau: Swatch-Reihen pro Familie mit `.Color` (bestehend ⚑ prüfen) oder neues `.Documentation/Swatch` (Farbfeld + Variablenname + Hex). Nur ausgewählte Familien zeigen (mint, grey, func-*), Rest als Verweis auf die Variablen-Ansicht.

## A4 Theme ramps

- Theme ramps give base hues a **semantic name**: `Primary`, `Secondary`, `Tertiary`, `Neutral-Variant`, `Disabled`, the status ramps `Error`, `Warning`, `Success`, `Info`, and the accent ramps `Accent-Blue`, `-Darkblue`, `-Green`, `-Lightblue`, `-Linthgreen`, `-Orange`, `-Purple`, `-Yellow`; plus `Black` and `White`.
- **Steps `000` … `1000`**, mirroring the base steps ×10: `Primary-500` = `mint-50`. Same logic: lower = darker, higher = lighter.
- Swapping the base hue behind a theme ramp is how a color gets replaced system-wide (e.g. a different Primary for another product).
- Typical use of steps (pattern, not a rule):
  - `500` main color (fills, strong outlines)
  - `300` text and icons on light tinted surfaces (`on-surface-*`)
  - `900`–`990` tinted surfaces and subtle states (hover, selected)

> 🧩 Bau: eine Ramp-Reihe (Primary 000–1000) mit Markierung der typisch genutzten Stufen.

## A5 Roles — how they are named

Pattern: **`*<Category>/<Family>/<role>`** (the `*` keeps roles at the top of the variable picker).

| Category | Used for | Examples |
|---|---|---|
| `*Surface` | Fills of areas, containers, states | `*Surface/Status/surface-error`, `*Surface/State/Control/selected-hover` |
| `*Font-Colors` | Text | `*Font-Colors/Label`, `*Font-Colors/Disabled`, `*Font-Colors/Status/success` |
| `*Icon-Colors` | Icons | `*Icon-Colors/default`, `*Icon-Colors/brand`, `*Icon-Colors/on-brand` |
| `*Outline` | Strokes, dividers | `*Outline/Status/outline-error`, `*Outline/Component/divider` |
| `*Maincolors` | Strong brand/status/accent colors | `*Maincolors/Maincolors/primary`, `*Maincolors/Accent/accent-purple` |
| `*Interaction` | Focus rings | `*Interaction/focus-ring`, `focus-ring-on-primary`, `focus-ring-neutral` |
| `*Component-Colors` | Purpose unique to one component | `*Component-Colors/Track/inactive`, `Content-Background` |

**Families** inside a category group roles by context: `Maincolors`, `Status`, `Accent`, `State` (hover, focus, pressed, selected), `Transparent` (opacity overlays), `Component`.

**`On-` pairs:** every strong fill has a matching content color — `*Maincolors/Accent/accent-purple` ↔ `*Maincolors/On-Accent/on-accent-purple`. Use the pair together; contrast is checked for the pair.

## A6 Which role do I use?

1. **Is there a role whose purpose matches?** → Use it. Read the description, not just the name.
2. **Do several components share this purpose?** → It needs a **generic role**.
   *Example:* checkbox, radio button and slider halo all use `*Surface/State/Control/selected-hover` — one role, three components.
3. **Is the purpose unique to one component?** → `*Component-Colors/<Component>/…`.
   *Example:* `*Component-Colors/Track/inactive` exists because no other component has a track.
4. **Still unsure?** → Don't create anything yet. Ask the DS owner (see A9).

**Balance: as specific as needed, as generic as possible.**

| Don't | Do |
|---|---|
| Bind the button fill to `Theme/Primary/Primary-500` | Bind it to `*Maincolors/Maincolors/primary` |
| Create `Button/primary-bg`, `Chip/primary-bg`, `Tab/primary-bg` with the same value | Use one role with a purpose all three share |
| Use `*Surface/Maincolors/surface-primary-shade960` because the hex matches | Use the role whose *purpose* matches, e.g. `*Surface/State/Tint/selected` |
| Reuse a role whose name fits but whose description says something else | Pick by description; if nothing fits, propose a new role |

> 🧩 Bau: Entscheidungsbaum als neues Komponent `.Documentation/Decision-Tree` (4 Knoten, Ja/Nein). Do/Don't als neues `.Documentation/Do-Dont` (Variante Do = grüne Kopfzeile + Check-Icon, Don't = rote Kopfzeile + X), Inhalt = Slot für echte Instanzen + Textblock. Wird auf allen Foundations-Seiten wiederverwendet.

## A7 Modes: Light, Dark — and products

- `03 Color Roles` has two modes, **Light** and **Dark**. Components never change; only the value behind each role does. ⚑ *(Satz zum Support-Status von Dark nach deiner Antwort auf Frage 1.)*
- **Several products, one theme.** smartPEP, myPOLYPOINT and PEP use the same roles. Colors only one product needs get their **own role with a purpose**, and the description says where it may be used (precedent: accent colors for avatars).
- **Separate product modes** are only worth it when the *same* role must look different per product (e.g. a different Primary). Today this is not the case.

## A8 Creating a new role — checklist

1. Checked A6 — no existing role fits the purpose.
2. Name follows `*<Category>/<Family>/<role>`; the name states the purpose, not the color or shade.
3. Points to a **Theme** step (never to Base, never a raw hex).
4. Dark mode value set.
5. **Scope** set (fill / stroke / text) so it only appears where it makes sense.
6. **Description** written: purpose + example + where used. Template: *"<What it colors> in <context>, e.g. <component/state>."*
7. Contrast checked against its `On-` partner / background (see Accessibility).
8. Approved by the DS owner and announced in the DS channel.

## A9 Ownership

New roles, renamed roles and deletions go through the **DS owner** ⚑ *(Name/Rolle nach Antwort Karin/Luca)*. Without one owner, products start adding their own variables and the system drifts apart again.

## A10 Legacy — do not use in new work ⚑

| What | Why it still exists | Plan |
|---|---|---|
| `Schemes/*`, `State Layers/*` | Material 3 starter kit | Rebind by purpose, then delete |
| `*Maincolors/not-use-Strong/*` | Old strong surfaces | Do not use; replace by `*Maincolors/*` |
| Roles ending in `-shadeXXX` | Transitional: carry a shade, not a purpose | Replace by purpose roles when touching a component |

Bindings to these are **open work**, even if no pixel changes.

---

# PART B — VARIABLES (all collections)

## B1 Collections at a glance

| Collection | Content | Modes |
|---|---|---|
| `01 Colors Base` | Base palette | – |
| `02 Colors Alias` | Theme ramps | – |
| `03 Color Roles` | Color roles | Light, Dark |
| `Typeface` | Font family (AkkuratStd), weights Light–Black | Baseline, Wireframe |
| `Typescale` | Display, Headline, Title, Body, Label (size, line height, tracking, weight), paragraph spacing | Baseline |
| `Shape` | Radius, border width, component sizes | – |
| `Spacing` | Spacing scale, text alignment corrections | – |

## B2 The same principle outside color

Shape follows the same two-step logic as color: **primitive → component role**.

- Primitives: `Radius/None 0 · Minimal 2 · Extra-small 4 · Small 8 · Medium 12 · Large 16 · Extra-large 24 · Full 1000`; `Border/none 0 · hairline 1 · emphasis 2`.
- Component roles: `Radius Component/Button`, `…/Input`, `Border Component/Focus-Ring`, `Border Component/Handle` …
- Bind components to the **component role** when one exists. Change `Radius Component/Button` once → all buttons follow.

Spacing is a single **scale** (`Basic/none 0` … `Basic/xxxxxl 128`: 0, 2, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128) and is bound directly — spacing has no per-component meaning that would need a role.

## B3 Naming

- Path segments = groups in the picker: `Category/Family/name`.
- Names describe **purpose or scale step**, never a value (`Basic/md`, not `16px`).
- `*` prefix = color role (top of picker). `.` prefix on components = not published.

## B4 Scopes and descriptions

- **Scopes** limit where a variable is offered (fill, stroke, text, gap, radius …). Base and Theme are hidden from the picker ⚑ *(prüfen)* so they cannot be bound by accident.
- **Descriptions** are part of the variable: purpose + example. Today 75 of 267 color roles have one — the rest is open work (see Governance).

## B5 Text Alignment Correction

`Spacing/Text Alignment Correction/*` (2–8 px) compensates the font's vertical metrics in specific components (badge, button, label, app bar, icon + text). They are **optical corrections, not spacing**: use only in the component they are named after. ⚑ *(Nach «Recompute text layout» gezielt auf 0 setzen — Stand in Known issues.)*

---

## 🧩 Bau-Übersicht (für die Umsetzung im Branch)

**Bestehend wiederverwenden**
- `.Documentation` (Typ=Documentation) als Seitenkopf
- `.Documentation/Content-Documentation` pro Abschnitt (Headline + bis 7 Contentblocks + Media-Slot)
- `.Hint` für Hinweise («Rule», «Why»)

**Neu anlegen** (alle an Variablen gebunden, `.`-Präfix, auf «File Assets»)
- `.Documentation/Layer-Diagram` — A2
- `.Documentation/Swatch` — A3/A4 (falls `.Color` nicht passt)
- `.Documentation/Decision-Tree` — A6
- `.Documentation/Do-Dont` — A6, wiederverwendbar auf allen Foundations-Seiten
- `.Documentation/Token-Table-Row` — Tabellen A2, A5, B1 (Spalten per Text-Properties)

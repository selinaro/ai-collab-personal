---
seite: Foundations › Color & Variables (Seiten 3 + 4 der Foundations-Struktur)
stand: Entwurf Claude, Mo 7.12.2026 — Grundlage Variablen-Export 3.12.2026 (1650 Variablen)
sprache: Doku-Text EN, Anmerkungen DE
status: zur Durchsicht Selina
---

# Color & Variables — Entwurf

## ❓ Offene Fragen an Selina (max. 3)

1. **Dark Mode:** 200 von 267 Rollen haben im Modus «Dark» einen anderen Wert als in «Light». Ist Dark offiziell unterstützt, oder «vorbereitet, nicht freigegeben»? → bestimmt den Satz in Abschnitt A7.
   Antwort: Dark-Mode wird kommen. Aber erst später. Wann ist nicht klar. Offiziell, unterstützt das System Dark noch nicht. Einiges is angelegt aber noch nicht fertiggestellt. Ev. referenz machen in Lgacy?
2. **Altlasten benennen:** `Schemes/*`, `State Layers/*` (Material 3), `*Maincolors/not-use-Strong/*` und die `…-shadeXXX`-Rollen als «Legacy — do not use in new work» dokumentieren? (Meinung Claude: ja, ehrlich benennen statt verschweigen; Aufräumen ist Übergabe-Thema.)
   antwort: Ja, unbedingt benennen.
3. **Freigabe neuer Rollen:** Wen nennen wir in A9 (Person/Rolle)? Hängt an der Antwort von Karin/Luca. Bis dahin Platzhalter «DS owner».
   Antwort: Niemand hat sich comitted. Karin, Luca und ev. sogar Zoltan, werden das DS zu dritt bewirtschaften.

> Alles andere habe ich entschieden; Stellen mit ⚑ sind Annahmen, die du kurz bestätigen solltest.

---

# PART A — COLOR

## A1 Intro

Color in PDX is never applied directly. Every color a component uses comes from a **role**: a variable that names *what the color is for*, not what it looks like. Roles point to **theme ramps**, theme ramps point to the **base palette**. This keeps components stable when colors change, makes dark mode and future product themes possible, and gives designers and developers one shared vocabulary.

## A2 The three layers

| Layer   | Collection        | What it holds                                                           | Example                          | Bind to components? |
| ------- | ----------------- | ----------------------------------------------------------------------- | -------------------------------- | ------------------- |
| 1 Base  | `01 Colors Base`  | Raw color values in full ramps. No meaning.                             | `color/mint/intense/mint-50`     | **Never**           |
| 2 Theme | `02 Colors Theme` | Semantic ramps: which base hue is *Primary*, *Error*, *Accent-Purple* … | `Theme/Primary/Primary-500`      | **Never**           |
| 3 Roles | `03 Color Roles`  | Purpose: where and why a color is used. Has Light/Dark modes.           | `*Maincolors/Maincolors/primary` | **Always**          |

**Example chain**

`color/mint/intense/mint-50` → `Theme/Primary/Primary-500` → `*Maincolors/Maincolors/primary` → fill of the *Filled button*

**Rule:** Components bind to roles only. If no fitting role exists, create one (see A8) — never bind to Base or Theme, not even "temporarily".

**Why**
- Change the brand color once in the Theme layer → every role and component follows.
- A role can point to a different shade in Dark mode or in another product theme; a direct base binding cannot.
- The role name documents intent. `surface-primary-shade960` tells you nothing; `*Surface/State/Tint/selected` tells you exactly when to use it.

> 🧩 Bau: neues Diagramm-Komponent `.Documentation/Layer-Diagram` (3 Spalten Base → Theme → Role, Pfeile, darunter eine echte Button-Instanz). Variante «Do» / «Don't» (Don't: Pfeil direkt von Base zum Button, rot durchgestrichen).

## A3 Base palette

- **13 color families** with an **intense** and a **muted** ramp: mint, grey, blue, darkblue, lightblue, green, linth-green, orange, yellow, red, purple, magenta, brown.
- **4 functional families** with an intense ramp only: func-green, func-red, func-orange, func-yellow — the status colors (success, error, warning, attention), tuned for contrast.
- Plus single values for **black** and **white**.
- **21 steps per ramp**: `00` (black), `05`–`40` in steps of 5, `50` (the reference color), `60`, `70`, `80`, `90`, `92`, `94`, `95`, `96`, `98`, `99`, `100` (white). func-green and func-orange have an extra `45`. The number follows lightness: lower = darker, higher = lighter. The fine steps at the light end exist for tinted backgrounds and subtle states.
- **Ramps stay complete**, even if a step is not used today. Gaps make future themes and dark mode harder; unused base steps cost nothing.

> 🧩 Bau: Swatch-Reihen mit `.Documentation/Swatch` (Farbfeld + Variablenname + Hex). Das bestehende `.Color` (File Assets) zeigt alte M3-Kürzel («P-50») und passt nicht zur heutigen Benennung → nicht verwenden. Nur ausgewählte Familien zeigen (mint, grey, func-*), Rest als Verweis auf die Variablen-Ansicht.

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

Pattern: **`*<Category>/<role>`** or **`*<Category>/<Family>/<role>`** — two segments for roles that need no grouping (`*Font-Colors/Label`), three when a family groups several roles (`*Surface/Status/surface-error`). The `*` keeps roles at the top of the variable picker.

| Category | Used for | Examples |
|---|---|---|
| `*Surface` | Fills of areas, containers, states | `*Surface/Status/surface-error`, `*Surface/State/Control/selected-hover` |
| `*Font-Colors` | Text | `*Font-Colors/Label`, `*Font-Colors/Disabled`, `*Font-Colors/Status/success` |
| `*Icon-Colors` | Icons | `*Icon-Colors/default`, `*Icon-Colors/brand`, `*Icon-Colors/on-brand` |
| `*Outline` | Strokes, dividers | `*Outline/Status/outline-error`, `*Outline/Component/divider` |
| `*Maincolors` | Strong brand/status/accent colors | `*Maincolors/Maincolors/primary`, `*Maincolors/Accent/accent-purple` |
| `*Interaction` | Focus rings | `*Interaction/focus-ring`, `focus-ring-on-primary`, `focus-ring-neutral` |
| `*Component-Colors` | Purpose unique to one component | `*Component-Colors/Track/inactive`, `Content-Background` |

**Families** inside a category group roles by context: `Maincolors`, `Status`, `Accent`, `State` (hover, focus, pressed, selected), `Transparent` (fixed opacity overlays, the only roles with raw values), `Component`, and the `On-…` families (`On-Maincolors`, `On-Status`, `On-Accent`).

**`On-` pairs:** a strong fill has a matching content color — `*Maincolors/Accent/accent-purple` ↔ `*Maincolors/On-Accent/on-accent-purple`. Use the pair together and check contrast for the pair (see Accessibility).

**Single-purpose exception:** `*Maincolors/LOGO POLYPOINT` is only for the Polypoint logo.

## A6 Which role do I use?

1. **Is there a role whose purpose matches?** → Use it. Read the description, not just the name (e.g. `*Icon-Colors/on-brand`: "Icon on a brand surface, e.g. inside a Filled button"). If a role has no description yet, ask before you rely on the name.
2. **Do two or more components share this purpose?** → It needs a **generic role**.
   *Example:* the selected checkbox, the selected radio button and the slider handle show the same hover halo, so they share `*Surface/State/Control/selected-hover` — one role, three components.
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

- `03 Color Roles` has two modes, **Light** and **Dark**. Components never change; only the value behind each role does.
- **Dark mode is prepared, not released.** Many roles already have a Dark value, but the set is not complete or reviewed. Dark is planned for later; until then, design and review in Light only and treat Dark values as work in progress (see Legacy & open work).
- **Several products, one theme.** smartPEP, myPOLYPOINT and PEP use the same roles. Colors only one product needs get their **own role with a purpose**, and the description says where it may be used (precedent: accent colors for avatars).
- **Separate product modes** are only worth it when the *same* role must look different per product (e.g. a different Primary). Today this is not the case.

## A8 Creating a new role — checklist

1. Checked A6 — no existing role fits the purpose.
2. Name follows `*<Category>/<Family>/<role>`; the name states the purpose, not the color or shade.
3. Points to a **Theme** step — or to another role when it deliberately follows it (e.g. a state that must always match its base role). Never to Base, never a raw hex. Only exception: `*Surface/Transparent/*` opacity overlays.
4. Dark mode value set.
5. **Scope** set (fill / stroke / text) so it only appears where it makes sense.
6. **Description** written: purpose + example + where used. Template: *"<What it colors> in <context>, e.g. <component/state>."*
7. Contrast checked against its `On-` partner / background (see Accessibility).
8. Agreed by the DS team (see A9) and announced in the DS channel.
9. Shared with development under the same name, so Figma and code stay aligned.

## A9 Ownership

The design system is maintained jointly by the DS team (Karin, Luca, Zoltan). New roles, renamed roles and deletions are **agreed by the team before they are created** — not added by one person for one product. Without this step, products start adding their own variables and the system drifts apart again. If the team does not agree, the **majority decides (2 of 3)**.

## A10 Legacy & open work — do not use in new work

| What | Why it still exists | Plan |
|---|---|---|
| `Schemes/*`, `State Layers/*` | Material 3 starter kit | Rebind by purpose, then delete |
| `*Maincolors/not-use-Strong/*` | Old strong surfaces | Do not use; replace by `*Maincolors/*` |
| Roles ending in `-shadeXXX` | Transitional: carry a shade, not a purpose. Still bound in several components, mostly without description | Create the missing purpose roles, then rebind when touching a component |
| Old icon set `Icon` | Replaced by `.Icon-alternative`; still used in many components | Swap to `.Icon-alternative`, then **check the icon color**: a color override on the old icon carries over to the new one when the layers have the same name. If it is a raw hex or a legacy variable, rebind it to the right `*Icon-Colors/…` role (or reset the fill override if the icon should use its default color). Don't use «Reset all changes» blindly — it also removes intended overrides. |
| Dark values in `03 Color Roles` | Dark mode prepared, not released | Complete and review before Dark goes live |

Bindings to these are **open work**, even if no pixel changes.

---

# PART B — VARIABLES (all collections)

## B1 Collections at a glance

| Collection | Layer | Content | Modes |
|---|---|---|---|
| `01 Colors Base` | Base | Base palette | one |
| `02 Colors Theme` | Theme | Theme ramps | one |
| `03 Color Roles` | Roles | Color roles | Light, Dark (prepared) |
| `Typeface` | – | Font family (AkkuratStd), weights Light–Black | Baseline, Wireframe (switches to a neutral wireframe font) |
| `Typescale` | – | Display, Headline, Title, Body, Label (size, line height, tracking, weight), paragraph spacing | one |
| `Shape` | Primitives + component roles | Radius, border width, component sizes | one |
| `Spacing` | Scale | Spacing scale, text alignment corrections | one |

## B2 The same principle outside color

Shape follows the same two-step logic as color: **primitive → component role**.

- Primitives: `Radius/None 0 · Minimal 2 · Extra-small 4 · Small 8 · Medium 12 · Large 16 · Extra-large 24 · Full 1000`; `Border/none 0 · hairline 1 · emphasis 2`.
- Component roles: `Radius Component/Button`, `…/Input`, `Border Component/Focus-Ring`, `Border Component/Handle` …
- Bind components to the **component role** when one exists. Change `Radius Component/Button` once → all buttons follow.
- **Why component roles here, but not for color?** Shape decisions are made per component (a button and an input may need different corner radii later, even if they are equal today), and the list stays short. Color has hundreds of uses; per-component color variables would multiply into an unmaintainable list. So: color roles are grouped by **purpose**, shape roles by **component**.

Spacing is a single **scale** (`Basic/none 0` … `Basic/xxxxxl 128`: 0, 2, 4, 8, 12, 16, 24, 32, 48, 64, 96, 128) and is bound directly — spacing has no per-component meaning that would need a role.

## B3 Naming

- Path segments = groups in the picker: `Category/Family/name`.
- Names describe **purpose or scale step**, never a value (`Basic/md`, not `16px`).
- `*` prefix = color role (top of picker). `.` prefix on components = not published.

## B4 Scopes and descriptions

- **Scopes** limit where a variable is offered (fill, stroke, text, gap, radius …). Base and Theme variables have no scope, so they never appear in the picker and cannot be bound by accident. ⚑ *(Ausnahme: Base-Variable `Text` hat «All scopes» und ist verwaist → löschen? Paket 1.)*
- **Descriptions** are part of the variable: purpose + example. Today 75 of 267 active color roles (legacy not counted) have one — the rest is open work (see Governance).

## B5 Text Alignment Correction

`Spacing/Text Alignment Correction/*` (six values, 2–8 px) compensates the font's vertical metrics in specific components (badge, button, autocomplete menu item, label, app bar, icon + text). They are **optical corrections, not spacing**: use only in the component they are named after. Their scopes are not restricted yet, so the picker offers them everywhere — open work. ⚑ *(Nach «Recompute text layout» gezielt auf 0 setzen — Stand in Known issues.)*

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

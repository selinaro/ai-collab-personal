---
audience: personal
scope: universal
topic: work-style
---

# Rolle aus der Referenzkomponente ableiten, nicht aus dem alten Wert

Bevor ich in einer Komponente eine Farbe auf eine Rolle umhänge, schaue ich nach, wie die
**vergleichbare, bereits fertige Komponente** denselben Zweck löst, und übernehme deren Rolle.
Gleicher Zweck auf gleichem Untergrund heisst gleiche Rolle:

- **Fokusring:** auf Brand-Fläche wie der Filled-Button (`*Interaction/focus-ring-on-primary`),
  auf neutraler Fläche wie der Outlined-Button (`focus-ring-neutral`), auf Fehler wie Destructive.
- **Icon-Farbe:** zuerst eine Rolle im `Icon`-Set (Role-Property), nie eine Override-Farbe,
  solange der Wert einer Rolle entspricht. «Sonderfarbe behalten» nur nach Wertvergleich gegen alle Rollen.
- **Hover/Pressed/Disabled:** wie Checkbox/Radio/Button (`*Surface/State/…`).

Vorgehen: (1) Referenzkomponente nennen, (2) deren Bindung lesen, (3) übernehmen oder die
Abweichung begründen, (4) im Befund an Selina die Referenz mitnennen («wie Filled-Button»).

**Why:** Am 17.12.2026 hängte ich den Fokusring des Slide Toggle wertgleich auf
`*Interaction/focus-ring` (vom alten `outline-primary` abgeleitet). Richtig war die Rolle des
Filled-Buttons, `focus-ring-on-primary`. Selina musste es finden. Am selben Tag liess ich
51 Icons mit Override-Farben stehen, obwohl der Wert einer Icon-Rolle entsprach.

**How to apply:** Bei jedem Umhängen und jeder Rollenwahl, vor dem Vorschlag an Selina.
Ergänzt [fertig-heisst-alle-farben-auf-zweckrolle](fertig-heisst-alle-farben-auf-zweckrolle.md):
«Zweckrolle» heisst die Rolle, die das DS für diesen Zweck schon verwendet.

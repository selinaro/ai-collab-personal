---
name: Selinas Design-System-Prinzipien
description: Selinas eigene Strukturentscheide zu Design-Systemen mit Begründung, projektübergreifend und ohne konkrete Werte - zur persönlichen Weiterentwicklung.
---

# Design-System-Prinzipien (Selina)

Gesammelt aus Selinas Entscheiden in Projekten (Start: PEP, Polypoint). Hier stehen **Prinzipien und ihre Begründung**, keine Farbwerte, keine projektspezifischen Variablennamen. Beispiele nur als Herkunft in Klammern. Neue Entscheide mit Datum und Projekt ergänzen; wenn ein Entscheid einen früheren ablöst, den alten durchstreichen statt löschen, damit die Entwicklung sichtbar bleibt.

Gegenstück für die allgemeine Projektarbeit: [projektarbeit.md](projektarbeit.md).

## Token-Architektur

- **Zwei Ebenen: Shades tragen keine Anwendungsinformation, Rollen tragen den Zweck.** Eine Komponente bindet an eine Rolle (Zweck), die Rolle zeigt auf eine Abstufung der Rampe. Wer eine Shade direkt bindet, verliert beim Theming und beim Dark Mode die Bedeutung. (PEP, Sept. 2026)
- **Rollen flächig anwenden, keine Spezialrollen pro Komponente.** Bevor eine neue Rolle entsteht, prüfen, ob eine bestehende Rolle denselben Zweck hat (z. B. Halo von Slider = Halo von Checkbox/Radio). Neue Rollen nur, wenn der Zweck wirklich neu ist. Begründung: jede Spezialrolle macht das System schwerer verständlich und pflegt sich schlecht («Variablen-Fieber»). (PEP, 1.12. / 3.12.2026)
- **Komponenten-Rollen nur, wo eine Komponente eine eigene Grösse hat, die sonst nirgends vorkommt** (z. B. Slider-Track). Auch dann generisch benennen, damit sie wiederverwendbar bleibt. (PEP, Dez. 2026)
- **Jede neue Variable bekommt eine kurze Description** (Zweck/Einsatzort, ein Satz). Stimmt die Description nicht mit dem Wert überein, wird der Text korrigiert, nicht der Wert. (PEP, Okt./Nov. 2026)
- **Benennung von Variablen ist Sache der Design-System-Verantwortlichen**, keine Teamabstimmung. (PEP, 22.10.2026)

## «Fertig» / Ready for dev

- **Fertig heisst vollständig gebunden:** alle Farben auf Rollen, dazu Strichstärken, Radien, Abstände und Textstile. Wertgleiche Bindungen an die falsche Ebene sind offene Arbeit, nicht Kosmetik. (PEP, Sept. 2026)
- **Neue Regel ⇒ sofort die bereits abgehakten Komponenten nachziehen**, bevor jemand von aussen nachfragt. Sonst sind «fertige» Komponenten nur scheinbar fertig. (PEP, 30.11.2026)
- **Optische Korrekturen sind erlaubt und erkennbar benannt** (z. B. 1-px-Ausgleich, −1 Abstand zwischen Stücken mit eigener Kontur), damit sie nicht als Fehler gelten. (PEP, Nov. 2026)

## Dokumentation

- **Feste Struktur pro Komponente** (Intro · When to use · Variants · Structure · States · Behavior · Interactions · Guidelines), damit Leser:innen überall am selben Ort suchen. (PEP, Juli 2026)
- **Beispiele in der Doku sind echte Komponenten-Instanzen, nie Bilder** — sonst veraltet die Doku still. (PEP)
- **Die Umsetzung (Storybook/Code) ist der Ist-Stand; das Design zieht nach, wenn die Umsetzung sinnvoll ist.** Doku-Texte vor dem Schreiben gegen die Umsetzung abgleichen. (PEP, Okt./Nov. 2026)

## Mehrere Produkte, ein Design System

- **Ein Theme für alle Produkte.** Farben, die nur einzelne Produkte brauchen, bekommen darin eine eigene Rolle mit Zweck. Die Description sagt, wo sie verwendet wird (Vorbild: Accent-Farben beim Avatar). (PEP, 7.12.2026)
- **Getrennte Themes bzw. Modi pro Produkt erst, wenn dieselbe Rolle je Produkt anders aussehen muss** (z. B. eine andere Primary-Farbe). Bei einer Marke mit kleinen Abweichungen lohnt sich das nicht; bei mehreren Marken schon (Muster SMG: eine Marke = ein Modus). (PEP, 7.12.2026)
- **Fremde Farbsets zuerst abgleichen, nicht übernehmen:** gleich mit Rolle · gleich ohne Rolle · fast gleich (angleichen) · sichtbar anders (Entscheid). Die echten Lücken zeigen sich dann meist als eine Familie mit klarem Zweck (PEP: Dienst-Farben). (PEP, 7.12.2026)
- **Jemand muss neue Rollen freigeben und einordnen**, sonst entstehen pro Produkt eigene Variablen und das System driftet auseinander. (PEP, 7.12.2026)

## Aufräumen

- **Alte Komponenten archivieren, nicht löschen** — eigene Archivseite pro Komponente, nicht publizierbar markiert. Test- und Screenshot-Material dagegen löschen (der Versionsverlauf genügt). (PEP, 8.10.2026)
- **«Unbenutzte» Variablen vor dem Löschen frisch prüfen und nach Ursache sortieren.** Bindungen auf allen Seiten, Alias-Verweise und Styles prüfen, kurz vor dem Löschen und nicht mit einer Liste von vor zwei Wochen. Unbenutzte Typografie-Variablen sind oft keine Leichen: Die Textstile binden wertgleiche Geschwister (z. B. Tracking der nächsten Grösse). Dann umhängen statt löschen, sonst verschwindet der Fehler nur aus dem Blick. Skalen (Abstände, Radien, Rampen) bleiben vollständig, auch wenn eine Stufe unbenutzt ist. (PEP, 17.12.2026)

- **Instanz-Tausch per Skript (Lehre 17.12.2026):** `swapComponent` + `resetOverrides()` setzt auch Layout-Eigenschaften der Instanz zurück (absolute Position!) und Farb-Overrides, die über den Ebenenpfad der getauschten Glyphe laufen. Vorher layoutPositioning, x/y, constraints, opacity sichern und wiederherstellen; danach jede betroffene Komponente per Screenshot prüfen, nicht nur Properties zählen.

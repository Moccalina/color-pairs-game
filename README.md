# 🎨 Color Pairs – 5-Level Memory Game

**Color Pairs** ist ein modernes, barrierefreies Farb-Memory-Spiel (*by moccagames*) mit fünf ansteigenden Schwierigkeitsgraden und acht wählbaren Farbpaletten-Modi – entwickelt als schlanke Single-Page-Webanwendung ohne externe Frameworks.

👉 **[Jetzt direkt im Browser spielen (GitHub Pages)]([https://github.io](https://moccalina.github.io/color-pairs-game/))**


---

## ✨ Features

* **5 Schwierigkeitsgrade:** Vom schnellen Einstieg in **Level 1 (9 Paare)** bis zur echten Konzentrations-Challenge in **Level 5 (96 Paare)**.
* **8 Farbpaletten-Modi (Tailwind-Palette & dynamischer HSL-Generator):** Spiele im bunten Mix (🌈), trainiere deine Farbwahrnehmung gezielt in Gelb/Orange (🟡), Rot (🔴), Lila (🟣), Blau (🔵), Grün (🟢) oder Graustufen (⚪) – oder stelle dir im **Custom-Mix-Modus (🎨)** deine eigene Farbkombination per Checkbox zusammen.
* **Barrierefreiheit (WCAG 2.2) & Screenreader-Support:**
  * **Visuelle Unterstützung:** Jede aufgedeckte Karte zeigt zusätzlich eine eindeutige Paar-Nummer (`01` bis `96`), damit auch feinste Farbnuancen fair unterscheidbar bleiben.
  * **Volle Tastaturbedienbarkeit:** Alle Menüs, Farbfilter, Spielkarten (`Tab`, `Enter`, `Leertaste`) und Modals (`Esc`) sind komplett ohne Maus steuerbar – inklusive deutlicher `:focus-visible`-Rahmen und automatischem Überspringen bereits gefundener Paare (`tabindex="-1"`).
  * **Screenreader-Optimierung (NVDA / VoiceOver):** Dynamische `aria-label`-Beschreibungen pro Karte (Reihe, Spalte, Farbton, Paar-Nummer) sowie Echtzeit-Ansagen über eine `aria-live="polite"`-Region für Züge, Treffer und Level-Abschluss.
* **Lokaler Highscore:** Dein persönlicher Bestwert (geringste Anzahl an Zügen) wird pro Level automatisch im Browser (`localStorage`) gespeichert.
* **Responsive Design:** Optimiert für Smartphone, Tablet und Desktop – komplett ohne Installation oder Anmeldung.

---

## 🛠️ Tech-Stack

* **Frontend:** Reines HTML5, CSS3 (Grid & Flexbox), Vanilla JavaScript (ES6+) und WAI-ARIA
* **Hosting & Distribution:** GitHub Pages & itch.io (HTML5-Webspiel)
* **Qualitätssicherung:** Vollautomatisierte End-to-End- & Regressionstests mit **Playwright** (CI/CD via GitHub Actions) sowie manuelle & statische WCAG-2.2-Audits (**NVDA** & **Firefox Accessibility Inspector**)

---

## 🔗 Weiterführende Links

* 🧪 **Automatisierte Playwright-Testsuite:** [Moccalina/qa-ui-automation-lab]([https://github.com](https://moccalina.github.io/color-pairs-game/))
* ♿ **Accessibility Audit & Test-Dokumentation (WCAG 2.2):** [QA UI Automation – Accessibility Audit]([https://blogspot.com](https://qa-ui-automation.blogspot.com/p/accessibility-audit.html))
* 📝 **QA-Case-Study & Hintergrundartikel:** [QA UI Automation Blog]([https://blogspot.com](https://qa-ui-automation.blogspot.com/))

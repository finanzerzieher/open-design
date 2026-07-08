# Dashboard-Analyse aus Persona-Sicht — 2026-07-08

Auftrag: „Das Dashboard gefällt mir noch nicht." Multi-Persona-Review der In-App-**Übersicht** (`cockpit-celestial.html`, 952 Z.), mit Seitenblick auf die Wochenkalender-Ansicht (`plan.html`), die der angehängte Screenshot zeigt.

**Wichtige Klärung vorab:** Der Screenshot (leeres Stundenraster Mo–So, abgeschnittene Titel „Steuererkläru…", „Weltportfolio i…", „INSTAGRAM · POST" unten weggeschnitten) ist **nicht** die Übersicht, sondern die Wochen-Detailansicht aus `plan.html`. Falls mit „Dashboard" dieser Kalender gemeint ist, steht die Kritik in Abschnitt **P2 / Nutzer**. Der Rest analysiert die Übersicht. Bitte kurz bestätigen, welche der beiden Seiten primär gemeint ist — das ändert die Priorisierung.

---

## Kurzfazit (für Eilige)

Die Übersicht ist **hübsch, aber unentschieden**: Sie ist halb Marketing-Hero, halb Arbeitswerkzeug. Das kostet sie genau das, was ein Dashboard leisten soll — auf einen Blick sagen „Wo stehe ich, was ist als Nächstes dran, was funktioniert". Die drei häufigsten Befunde über alle Personas:

1. **Der Hero frisst die halbe erste Bildschirmhöhe** für einen dekorativen Composer, während die eigentliche Arbeit (Pipeline, Woche) unter den Fold rutscht.
2. **Kein ehrliches Erfolgs-Signal.** Zahlen sind verstreut (Credits, Badges, ein 68.442-Ausreißer), aber es gibt keinen Moment „deine Inhalte haben diese Woche X Menschen erreicht" — das, was die Zielgruppe emotional bindet.
3. **Der Wochenkalender ist im Screenshot fast leer und typografisch abgeschnitten** — er sieht nach „ungenutztem Tool" statt „lebendigem Plan" aus.

---

## Persona 1 — Frontend-/Visual-Designer (editorial)

**Blickwinkel:** Passt die Ausführung zur eigenen Design-Leitlinie (editorial, Serif, Gold, Hairlines, „Foto dominiert 85/15", keine Glow-Orbs)?

- **Hero widerspricht der eigenen Anti-Slop-Regel.** Der Hero (Z. 453–493) trägt Glow-Dekor, Orbit-SVG und drei Tauben-SVGs plus Farbverlauf-Serif-Headline. Die Projektregel sagt ausdrücklich „keine Glow-Orbs, keine dekorativen SVG-Illustrationen". Hier ist der Glow zwar kein Orb, wirkt aber als dieselbe Kategorie „himmlische Deko um ein Eingabefeld". Ein editorial-Dashboard braucht diesen Altar nicht.
- **Zwei konkurrierende Fokuspunkte.** Farbverlauf-Headline UND runder Send-Button UND Format-Chips buhlen im selben Block. Editorial lebt von *einem* dominanten Element. Empfehlung: Composer entweder auf eine ruhige einzeilige Leiste eindampfen oder ganz ins Studio verlagern (er dupliziert ohnehin `studio.html`).
- **Gold wird inflationär.** Gold sitzt gleichzeitig auf: Kicker, Headline-Verlauf, Send-Button, Format-Chip-active, Pipeline-CTA, Ideen-CTA, Wochen-Dots, Credits-Pill. Die eigene Regel „ein Akzent, max. zweimal pro Screen" ist klar verletzt. Gold sollte *Erfolg/CTA* bedeuten und sonst schweigen.
- **Serif für Zahlen ist charmant, aber riskant.** Cormorant Garamond für „68.442" ist schön; für dichte KPI-Reihen wird es dünn und schwer scanbar. Für harte Kennzahlen tabular-nums in Sans/Mono, Serif nur für die eine Hero-Zahl.
- **Positiv:** OKLCH-Tokenset, Hairline-Karten, Aquarell-Wash und Mono-Kicker sind sauber und markentreu. Das Fundament ist gut — es wird nur überdekoriert.

**Designer-Score:** Ausführung 4/5, Restraint 2/5, Philosophie-Treue 3/5.

---

## Persona 2 — Dashboard-/Data-Viz-Spezialist

**Blickwinkel:** Beantwortet der Screen die drei Dashboard-Kernfragen — Status, Nächste Aktion, Performance — in <5 Sekunden?

- **Es fehlt die „Answer-First"-Zeile.** Ein Dashboard sollte oben eine verdichtete Statuszeile haben: *„3 startklar · 2 diese Woche geplant · 1 angefangen"*. Stattdessen muss der Nutzer Pipeline, Woche und WIP-Hint einzeln zusammensuchen. Die Zahlen existieren bereits im JS (`renderPipe`, `renderWipHint`) — sie sind nur nicht als KPI-Kopf verdichtet.
- **Kennzahlen sind verstreut und teils widersprüchlich.** Sidebar-Badge „Inhalte 24", „Wissen 10", aber Identitätskarte „12 Quellen". 10 vs. 12 ist genau die Art Inkonsistenz, die Vertrauen in ein Datenprodukt untergräbt. Eine einzige Quelle der Wahrheit pro Zahl.
- **Ein Ausreißer ohne Kontext.** „68.442 Views" steht groß da, aber ohne Vergleich (vs. Schnitt? vs. Vorwoche? gut/schlecht?). Eine nackte Großzahl ohne Baseline ist Stat-Slop-nah. Besser: Delta oder Sparkline („68.442 · 4× dein Schnitt").
- **Keine Zeitreihe.** Für ein Content-Tool ist „Reichweite über die letzten 4 Wochen" die naheliegendste und fehlende Visualisierung. Selbst eine schlanke Sparkline-Reihe (dataviz-Skill vorhanden) würde das Dashboard von „Linkliste mit Bildern" zu „Werkzeug" heben.
- **Pipeline ohne Fortschrittssemantik.** Status review/scheduled/draft werden als Pills gezeigt, aber nicht als Fluss (Entwurf → Freigabe → Geplant → Veröffentlicht). Ein schlanker Stage-Indikator würde den Kernloop sichtbar machen.

**Spezialist-Score:** Informationsdichte 2/5, Scanbarkeit 2/5, Datenehrlichkeit 3/5.

---

## Persona 3 — UX-/Interaction-Designer

**Blickwinkel:** Führt der Screen zur nächsten sinnvollen Handlung? Wie fühlt sich der leere und der volle Zustand an?

- **Doppelter Einstieg konkurriert.** Composer im Hero *und* Sidebar-Studio *und* Pipeline-CTA „Studio öffnen" führen alle ins selbe `studio.html`. Drei Türen zum selben Raum verwässern die primäre Aktion.
- **Reihenfolge folgt nicht dem Nutzer-Job.** Aktuelle vertikale Ordnung: Hero → Pipeline+Woche → Ideen → Zuletzt veröffentlicht → Identität. Der wiederkehrende Nutzer will zuerst *„was ist heute dran"* (Woche/Pipeline), der neue Nutzer will *„womit fange ich an"*. Der Hero-Composer bedient keinen von beiden optimal, steht aber ganz oben.
- **Empty-States sind gut gedacht, aber ungleich stark.** Pipeline-Empty (Kicker + Text + Gold-CTA) ist vorbildlich. Ideen-Empty ist nur eine Mono-Zeile, „Zuletzt veröffentlicht" verschwindet im Erststart komplett (`display:none`) — dadurch kippt die ganze Seite optisch, weil ein großer Block fehlt statt einen Platzhalter zu zeigen.
- **Setup-Hint-Banner über dem Hero** (Z. 944) konkurriert mit dem Hero um die oberste Zeile — zwei „Willkommen"-Signale übereinander.
- **Positiv:** Resume-/WIP-Hint („X angefangene Entwürfe · Weitermachen") ist genau das richtige Wiedereinstiegs-Pattern. Es ist nur zu leise (Mono-Zeile) für etwas so Wertvolles.

**UX-Score:** Handlungsführung 3/5, Zustandsdesign 3/5, Fokus 2/5.

---

## Persona 4 — Nutzer A: gestresste:r Solo-Selbstständige:r (Kern-Zielgruppe, kamerascheu)

**Blickwinkel:** „Ich habe 10 Minuten, keine Lust auf Technik. Sag mir, dass es läuft, und was ich tun soll."

- **Emotionale Belohnung fehlt.** Diese Person bleibt, wenn sie sieht *„deine Inhalte haben letzte Woche 3.400 Menschen erreicht, ohne dass du vor der Kamera standst"*. Genau dieser Satz existiert nirgends. Die Zahlen sind da, die *Bedeutung* fehlt.
- **„Credits 186" macht Druck statt Sicherheit.** Ein prominenter Zähler oben rechts liest sich für Nicht-Techies wie ein ablaufendes Guthaben. Ohne Kontext („reicht für ~12 Reels") erzeugt er leise Angst statt Ruhe.
- **Fachjargon in der Topbar.** „§34d-Add-on aktiv" ist für die breite Zielgruppe (nicht Finanzberater) bedeutungslos bis irritierend — laut Projektregel ist §34d ein Add-on für eine Minderheit. Für die Demo-Persona ok, als Default-Chrome fragwürdig.
- **Was diese Person liebt:** die drei „Frische Ideen"-Karten mit Cover + „Ins Studio". Das ist der stärkste Block der Seite — konkret, bebildert, ein Klick zum Ergebnis. Er sollte prominenter, nicht auf Position 3 versteckt sein.

---

## Persona 5 — Nutzer B: Viktor (Demo-Persona, Finanzberater mit §34d)

- **Für ihn stimmt die Tonalität** — Finanz-Content, §34d-Siegel, seriöses Gold. Er ist aber der *Sonderfall*, nicht der Durchschnitt. Gefahr: Das Dashboard ist so stark auf Viktor getrimmt, dass es für die eigentliche Breitenzielgruppe zu „Finanzberater-Tool" wird (genau die Positionierungsfalle aus der Statusdatei).
- **Freigabe-Moment ist unsichtbar.** Der Kernloop endet laut Projekt bei „Zur Freigabe → Geplant". Auf dem Dashboard taucht „startklar zur Freigabe" nur als Pipeline-Pill auf, nicht als eigener, belohnender Call. Für Viktor wäre *„2 Beiträge warten auf deine Freigabe"* die wichtigste Zeile der Seite.

---

## Persona 6 — Nutzer C: Neuling / Erststart

- **Erststart-Umbau ist durchdacht** (Avatar→Initialen, Ideen→Zeile, Veröffentlicht ausgeblendet, Identität→Platzhalter). Aber: durch das Ausblenden ganzer Blöcke wirkt der leere Screen *kürzer und verlorener*, statt zu führen.
- **Kein klarer 1-2-3-Pfad.** Der Neuling sieht Setup-Banner + Hero-Composer + leere Karten, aber keine nummerierte „So kommst du zum ersten Video"-Sequenz. Ein 3-Schritt-Onboarding-Streifen (Abbild → Stimme → erstes Thema) würde den leeren Zustand in eine Einladung verwandeln.

---

## Persona 7 — Wochenkalender / der Screenshot (`plan.html`, falls „Dashboard" = Kalender)

Bezieht sich auf das angehängte Bild:

- **Leerraum dominiert.** 06:00–16:00 × 7 Tage, aber nur 5 Termine — ~90 % der Fläche ist leer. Das Raster schreit „ungenutzt". Für so dünne Belegung ist ein Stundenraster das falsche Format; eine **Agenda-/Listenansicht** („Diese Woche: 5 geplante Beiträge") wäre ehrlicher und voller.
- **Titel werden brutal abgeschnitten.** „Steuererkläru…", „Weltportfolio i…", und „INSTAGRAM · POST" ist am unteren Chip-Rand halb weggeschnitten (overflow). Das ist der sichtbarste Qualitätsmangel im Bild.
- **Wochenend-Spalten mit schweren schwarzen Rändern** (Sa/So) wirken wie ein Rendering-Bug statt bewusster Markierung — sie ziehen den Blick auf die *leersten* Spalten.
- **Kein „heute"-Anker im sichtbaren Bereich** außer der zarten Mi-Tönung; die aktuelle Uhrzeit-Linie fehlt.
- **Empfehlung:** Standard auf Agenda-Liste umstellen, Stundenraster als optionale Ansicht; Chips mit `line-clamp:2` statt Ellipsis-in-einer-Zeile; Wochenend-Rahmen entfernen, stattdessen leichte Tönung.

---

## Priorisierte Verbesserungs-Roadmap

### P0 — Fokus & Antwort-Zeile (größter Hebel)
1. **KPI-/Status-Kopf** direkt unter der Topbar: eine ruhige Zeile *„X zur Freigabe · Y diese Woche geplant · Z angefangen · N erreicht (7 Tage)"*. Daten liegen schon im JS vor.
2. **Hero entschlacken:** Glow/Orbit/Tauben raus, Composer auf eine ruhige einzeilige Leiste (oder ganz ins Studio). Gewonnene Höhe geht an Pipeline/Woche über dem Fold.
3. **Gold-Budget durchsetzen:** Gold nur noch für die primäre Aktion + Erfolgszahl. Rest auf Ink/Muted.

### P1 — Ehrliche Performance
4. **Eine Sparkline-Reihe „Reichweite letzte 4 Wochen"** (dataviz-Skill nutzen). Verwandelt Linkliste in Werkzeug.
5. **68.442 mit Baseline** versehen (Delta/„×dein Schnitt").
6. **Zahlen-Inkonsistenz beheben** (10 vs. 12 Quellen — eine Quelle der Wahrheit).
7. **„Frische Ideen" nach oben** ziehen (stärkster Block, aktuell zu tief).

### P2 — Wochenkalender / Screenshot
8. **Agenda-Listenansicht als Default**, Stundenraster optional.
9. **Chip-Titel `line-clamp:2`**, kein Ellipsis-Abschnitt; Kanal-Sublabel nicht abschneiden.
10. **Wochenend-Rahmen** durch dezente Tönung ersetzen; „Jetzt"-Linie ergänzen.

### P3 — Zustände & Onboarding
11. **Erststart:** nummerierter 3-Schritt-Streifen statt ausgeblendeter Blöcke; „Zuletzt veröffentlicht" als Platzhalter statt `display:none`.
12. **Freigabe-Moment** als eigene belohnende Zeile, wenn `review`-Posts existieren.
13. **Credits mit Kontext** („reicht für ~N Reels") statt nackter Zahl.

---

## Nächster Schritt (Vorschlag)

Sinnvoll wäre, **P0 zuerst als eine visuelle Variante** zu bauen (entschlackter Hero + KPI-Statuszeile + Reihenfolge-Umbau) und daneben die bestehende Version zu stellen — dann entscheidest du an echtem Screen statt an Text. Sag mir, ob (a) primär die Übersicht oder der Kalender gemeint war und (b) ob ich mit der P0-Variante starten soll.

## Provenance

Formalized by Open Design from candidate 87b30784-3e9f-46ab-8573-0f6397c0bd7b.

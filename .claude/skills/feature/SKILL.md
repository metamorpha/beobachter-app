---
name: feature
description: Führt ein neues Feature der Beobachter-App durch den Pflichtablauf aus CLAUDE.md — Branch, User Story, UX, ggf. Architektur, Testfälle, Umsetzung, Abnahme — mit den Agents po, ux, architect, tester und dev und Freigaben durch den Nutzer. Verwenden, wenn der Nutzer ein neues Feature umsetzen oder eine neue User Story angehen will.
argument-hint: <Beschreibung des Features>
---

# Feature-Ablauf

Feature: $ARGUMENTS

Du steuerst den Ablauf aus der Hauptsitzung. Die Fachaufgaben erledigen die Agents; Freigaben holst du beim Nutzer ein. Subagents können den Nutzer nicht fragen — offene Fragen aus ihren Antworten gibst du weiter.

Jedem Agent übergibst du: die Feature-Beschreibung, die US-Nummer (ab Schritt 1), die Pfade der bereits entstandenen Dokumente und die Antworten des Nutzers auf offene Fragen. Agents kennen den bisherigen Gesprächsverlauf nicht.

## 0. Vorprüfung und Branch

1. Ist das Feature schon als Story in `docs/02_us_*.md` beschrieben? Wenn ja, US-Nummer merken und Schritt 1 nur zur Kontrolle der Akzeptanzkriterien nutzen.
2. Git-Regeln aus CLAUDE.md prüfen:
   - `git status` muss sauber sein; sonst nachfragen.
   - Höchstens ein offener Feature-Branch: `git branch --list 'feature/*'` und `gh pr list --state open`. Gibt es einen nicht gemergten Feature-Branch, abbrechen und dem Nutzer sagen, welcher es ist.
3. `git fetch`, `main` per fast-forward auf `origin/main`, dann `git switch -c feature/<kurzname>` von `main`. Kurzname mit dem Nutzer abstimmen, wenn er nicht offensichtlich ist.

## 1. User Story — Agent `po`

`po` schreibt die Story in die passende `docs/02_us_<epic>.md`.

**Freigabe:** Story vollständig zeigen, offene Fragen stellen, auf Bestätigung warten. Bei Änderungswünschen `po` erneut aufrufen. Ohne Bestätigung nicht weiter.

## 2. UX — Agent `ux`

`ux` prüft die Story und ergänzt Flow und Wireframes in `docs/04_ux_design.md`. Meldet `ux` Probleme mit der Story, zurück zu Schritt 1.

## 3. Architektur — Agent `architect` (nur bei Bedarf)

Aufrufen, wenn das Feature eine Schemaänderung, neue Tabellen, Repository-Methoden, plattformspezifischen Code (Kanäle, Plugins) oder einen neuen Ablauf über mehrere Schichten braucht. Bei reinen UI-Änderungen überspringen und das dem Nutzer sagen.

## 4. Testfälle — Agent `tester`

`tester` legt `docs/NN_<feature>_tests.md` an und trägt sie in CLAUDE.md ein.

**Freigabe:** UX-Flow, ggf. Architekturbewertung und Testfälle zusammengefasst zeigen (Taps pro Ablauf, Schemaänderung ja/nein, Anzahl Testfälle und Abdeckung der Akzeptanzkriterien). Auf Bestätigung warten.

## 5. Umsetzung — Agent `dev`

`dev` setzt testgetrieben um. Ergebnis von `flutter analyze` und `flutter test` muss grün sein; Fehler mit Ausgabe an den Nutzer melden, nicht übergehen.

## 6. Abnahme — Agents `tester` und `po`

1. `tester` prüft die Umsetzung gegen die Testfälle.
2. `po` prüft die Akzeptanzkriterien und hakt sie in `docs/02_us_<epic>.md` ab.

Gefundene Mängel zurück an `dev`, dann Abnahme wiederholen.

## 7. Abschluss

Kurze Zusammenfassung für den Nutzer: Story, geänderte Dateien, Testergebnis, offene Punkte, nicht erfüllte Kriterien. Commit, Push und Pull Request nur auf Wunsch; ein PR geht immer nach `main`.

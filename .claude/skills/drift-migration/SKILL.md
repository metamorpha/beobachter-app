---
name: drift-migration
description: Checkliste für Schemaänderungen an der Drift-Datenbank der Beobachter-App — neue Tabelle oder Spalte, Typänderung, Datenmigration. Verwenden, sobald eine Tabelle unter src/lib/data/database/tables/ geändert oder schemaVersion erhöht werden soll.
---

# Drift-Schemaänderung

Datenbank: `src/lib/data/database/app_database.dart`, Tabellen unter `src/lib/data/database/tables/`. Die aktuelle Schemaversion steht in `schemaVersion` und in CLAUDE.md („DB schema is vN").

Oberste Regel: Bestehende Spiele, Ereignisse und Tore von Nutzern dürfen bei der Migration nicht verloren gehen oder verfälscht werden.

## Planen

- Lässt sich das Ziel ohne Schemaänderung erreichen (abgeleiteter Wert, vorhandene Spalte)? Abgeleitete Werte wie `Score` werden nicht gespeichert.
- Neue Spalten nullable oder mit Default anlegen, damit Altzeilen gültig bleiben.
- Enums als Text speichern (Name des Werts), wie bei den vorhandenen Tabellen.
- Koordinaten normalisiert (0.0–1.0), Zeiten als `elapsedMs`.
- Fremdschlüssel mit Cascade-Delete; `PRAGMA foreign_keys = ON` setzt `beforeOpen`.
- Spalten nicht löschen — nicht mehr genutzte Spalten bleiben als Legacy stehen und werden in CLAUDE.md so benannt (vgl. `events.goal_scorer_*`).

## Umsetzen

1. Tabelle ändern bzw. anlegen; neue Tabellen mit `@DataClassName('XxxRow')` und in `@DriftDatabase(tables: …)` eintragen.
2. `schemaVersion` um genau 1 erhöhen.
3. In `onUpgrade` einen neuen Block `if (from < N) { … }` ans Ende anhängen. Vorhandene Blöcke nie ändern.
   - Spalte: `m.addColumn(tabelle, tabelle.spalte)`
   - Tabelle: `m.createTable(tabelle)`
   - Typ/Nullability ändern: `m.alterTable(TableMigration(tabelle))` (SQLite baut die Tabelle neu)
   - Daten umziehen: eigene Methode mit `customStatement`, Kommentar mit US-Nummer (vgl. `_migrateGoalDecisions`)
4. Domain-Entity, Repository-Interface, Repository-Implementierung und Mapping Row ↔ Entity anpassen.
5. Im Verzeichnis `src/`: `flutter pub run build_runner build`.

## Testen

Migrationstest im Feature-Test (Vorbild: `TC-111-04` in `src/test/trikotfarben_test.dart`):

1. `AppDatabase.forTesting(NativeDatabase.memory(setup: …))`
2. Im `setup` die betroffenen Tabellen im Stand der Vorversion per `CREATE TABLE` anlegen, Altdaten einfügen, `PRAGMA user_version = N-1;` setzen.
3. Datenbank öffnen und prüfen: Altdaten unverändert lesbar, neue Spalten mit erwartetem Default, migrierte Daten korrekt.

Danach `flutter analyze` und `flutter test` — beides grün.

## Dokumentieren

- CLAUDE.md: Satz „DB schema is vN (…)" mit kurzem Hinweis auf die Änderung, Domänenmodell und ggf. Tabellenanzahl.
- `docs/06_architecture.md`: Datenmodell und Migration.
- `docs/07_implementation.md`: Abschnitt der Story.

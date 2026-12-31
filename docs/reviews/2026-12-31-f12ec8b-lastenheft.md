# Review-Report: f12ec8b + Arbeitsbaum, `spec/lastenheft.md` — 2026-12-31

**Review-Art:** Spec-Review — keine der drei Arten aus Modul 10. Geprüft wurde das Lastenheft gegen Regelwerk, Vorlage
und innere Widerspruchsfreiheit. Kategorien sinngemäß übertragen: HIGH = Kernverhalten ist nicht festgelegt,
MEDIUM = mehrdeutig oder nicht prüfbar, LOW = Form oder Konsistenz mit Konventions-Anker.

**Gegenstand:** `spec/lastenheft.md`, Version 0.1.0, Status Draft, uncommittete Fassung über Commit f12ec8b

**Skill:** `.harness/skills/reviewer.md` @ f12ec8b (Platzhalter für repo-spezifische HIGH-Regeln noch nicht ausgefüllt)
**Modell:** claude-opus-5-6 · **Datum:** 2026-12-31

> **Zitier-Form** *(dieser Block bleibt stehen — er ist Norm, kein
> Ausfüll-Hinweis; die `<Platzhalter>` darin sind Formbeispiele)*. Dieser
> Report friert ein; was er zitiert, bewegt sich
> weiter. Deshalb: **Kennung, nicht Adresse** — `slice-<Kennung>` statt seines
> Lifecycle-Pfads, `make <target>` statt eines Links auf die Sensor-Datei, eine
> Baseline-Stelle als **Tag + Pfad in Inline-Code** statt als Link
> (`v<X.Y.Z>` · `regelwerk/<datei>.md` §<Abschnitt>). Der vendored Baum trägt
> genau einen Tag; der Sprung löscht den alten, und ein Link darauf färbt beim
> nächsten Bump ein Artefakt rot, das niemand mehr anfassen darf. Ein `pfad`-Feld
> auf den **geprüften Gegenstand** ist davon nicht betroffen — es zitiert den
> Stand des Laufs und darf ihn festhalten (`v<X.Y.Z>` ·
> `regelwerk/grundlagen-harness-dateien.md` §harness/README.md als
> Einstiegspunkt — diese Zeile ist selbst ein Beispiel der Form).

**Eingangs-Kontext:**

- `v7.2.0` · `regelwerk/modul-03-spec.md`
- `v7.2.0` · `regelwerk/grundlagen-source-precedence.md` §Spec-Stratifizierung, §ID-Schema als Klammer
- `v7.2.0` · `regelwerk/grundlagen-referenz-richtung.md` §Spec-Straten
- `v7.2.0` · `templates/spec/lastenheft.template.md`
- `AGENTS.md` (Hard Rules), `harness/conventions.md`, `.d-check.yml`
- LH-FA-01 bis LH-FA-14, LH-QA-01 bis LH-QA-10, LH-RB-01 bis LH-RB-04
- Slice-Plan und ADRs: keine vorhanden

---

## Findings

Jedes Finding folgt dem **§Output-Schema des Reviewer-Skills** — der
verbindlichen Single Source of Truth. Die Spalten unten sind nur
**gespiegelt** (Bequemlichkeit beim Ausfüllen), nicht neu definiert; bei
Abweichung gilt der Skill bzw. dessen Quelle
`v7.2.0` · `regelwerk/modul-10-review-harness.md` §Ziel-Form: Reviewer-Skill.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-1 | HIGH | Anmeldung sowie die Rollen Leser und Betreiber werden verlangt, aber keine LH-FA regelt Konten, Rollenzuweisung, ersten Betreiber oder Rechteentzug. Auch die Ausweisung maschineller Clients ist offen, sodass ein Implementer das Zugriffsmodell selbst erfindet. | LH-FA-14, LH-QA-03, LH-FA-09 | `spec/lastenheft.md` · „Given ein nicht angemeldeter Anwender“ | nein — kein vorhandener Gate-Lauf | Vorausgesetzte Funktion ohne eigene Anforderung |
| F-2 | HIGH | Es ist nicht festgelegt, ob Vorfälle automatisch oder durch Betreiber gebildet, verknüpft und eingestuft werden; für „unabhängige“ Berichterstattung fehlt ein Kriterium. Ein Textklassifikator und reine Handarbeit wären beide konform. | LH-FA-03, LH-FA-05 | `spec/lastenheft.md` · „Nachrichten können mit Vorfällen verknüpft werden“ | nein — kein vorhandener Gate-Lauf | Passivformulierung ohne handelnden Akteur |
| F-3 | HIGH | Das Glossar definiert das Datum je Meldung, Filter und Zeitreihen verwenden es je Vorfall. Erste, letzte oder jede Meldung liefern verschiedene Treffer und Zählungen. | LH-FA-06, LH-FA-08 | `spec/lastenheft.md` · „Zeitpunkt oder Datum der Veröffentlichung einer Meldung“ | nein — kein vorhandener Gate-Lauf | Begriff auf anderer Ebene definiert als verwendet |
| F-4 | MEDIUM | Für die Aktualität zählen nur vollständige Erfolge. Liefert eine Quelle dauerhaft einen fehlerhaften Datensatz, gilt sie trotz aktueller Daten als veraltet oder unbekannt. | LH-FA-02, LH-FA-11, LH-QA-02 | `spec/lastenheft.md` · „Überschreitet die Zeit seit diesem Erfolg“ | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-5 | MEDIUM | Ein zurückgezogener Vorfall ohne Evidenz erhält den Status unbekannt und ist von anderen unbekannten nicht zu unterscheiden. Die Statistik muss ihn aber ausschließen. | LH-FA-05, LH-FA-08 | `spec/lastenheft.md` · „Zurückgezogene Vorfälle“ | nein — kein vorhandener Gate-Lauf | Zustand verwendet, aber nicht definiert |
| F-6 | MEDIUM | Weder die Löschung durch Betreiber noch das Verbot der Rückkehr durch Import oder Wiederherstellung hat ein Akzeptanzkriterium. Offen ist, welches Merkmal eines gelöschten Datensatzes dafür erhalten bleiben darf. | LH-FA-13 | `spec/lastenheft.md` · „gelöschte Inhalte dürfen nicht“ | nein — kein vorhandener Gate-Lauf | Zusage ohne Akzeptanzkriterium |
| F-7 | MEDIUM | Für Nachrichtenmeldungen fehlen Recherche und Detailansicht, für Schwachstellen und Indikatoren die Filterregeln. LH-FA-14 setzt Recherche in allen Datenklassen voraus. | LH-FA-06, LH-FA-07, LH-FA-10, LH-FA-12, LH-FA-14 | `spec/lastenheft.md` · „Anwender müssen Vorfälle nach Freitext“ | nein — kein vorhandener Gate-Lauf | Vorausgesetzte Funktion ohne eigene Anforderung |
| F-8 | MEDIUM | Exportfreigabe, Aufbewahrungsfrist und Aktualitätsfrist manueller Quellen werden anderswo vorausgesetzt, fehlen aber in der Quellenverwaltung. Die „Nutzungsarten“ aus LH-RB-03 sind nicht aufgezählt. | LH-FA-01, LH-FA-09, LH-FA-13, LH-QA-02, LH-RB-03 | `spec/lastenheft.md` · „Nicht freigegebene Nutzungsarten“ | nein — kein vorhandener Gate-Lauf | Vorausgesetzte Funktion ohne eigene Anforderung |
| F-9 | MEDIUM | Es ist nicht festgelegt, ob manueller Abruf oder Dateiimport bei deaktivierter Quelle zulässig ist. Die Boundary deckt nur den regelmäßigen Abrufzyklus ab. | LH-FA-01 | `spec/lastenheft.md` · „Given eine deaktivierte Quelle mit historischen Daten“ | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-10 | MEDIUM | Für „ähnlich benannt“ und „mögliche Dublette“ fehlt ein prüfbares Kriterium. Ein Abnahmetest kann weder fehlende noch überzählige Markierungen als Fehler werten. | LH-FA-04 | `spec/lastenheft.md` · „Given zwei ähnlich benannte Unternehmen“ | nein — kein vorhandener Gate-Lauf | Kriterium nicht messbar |
| F-11 | MEDIUM | Offen sind die Felder der Freitextsuche, die Herkunft der angezeigten Zeitzone und ob „die letzten sieben Veröffentlichungstage“ heute einschließen. An Tagesgrenzen liefern konforme Umsetzungen verschiedene Treffer. | LH-FA-06, LH-RB-04 | `spec/lastenheft.md` · „sind einschließlich des gewählten Kalendertags“ | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-12 | MEDIUM | Nennen zwei Quellen verschiedene Länder, ist nicht festgelegt, ob der Vorfall je Land zählt oder als Konflikt behandelt wird. Die Länderstatistik ist damit nicht eindeutig. | LH-FA-04, LH-FA-08 | `spec/lastenheft.md` · „Bei Mehrfachzuordnungen“ | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-13 | MEDIUM | Die Referenzlast enthält keine Nachrichtenmeldungen. Der gemeinsame p95 über 500 Abfragen wird auch erfüllt, wenn 25 der 100 Freitextabfragen zu langsam sind. | LH-QA-01 | `spec/lastenheft.md` · „mindestens 500 Suchabfragen“ | nein — kein vorhandener Gate-Lauf | Messmethode deckt Anforderung nicht |
| F-14 | MEDIUM | Genannt sind Versionsverwaltung, Exporte und Logs. Speicherung, Sicherungen und die Anzeige gespeicherter Zugangsdaten in der Oberfläche sind nicht geregelt. | LH-QA-03, LH-FA-01 | `spec/lastenheft.md` · „Keine Zugangsdaten in Versionsverwaltung“ | nein — kein vorhandener Gate-Lauf | Schutzeigenschaft unvollständig |
| F-15 | MEDIUM | „Vorgesehen“ lässt offen, ob alle sieben Integrationen geschuldet sind. Die „fachliche Zustimmung“ zur Streichung ist schwächer als der ab `Accepted` nötige Change Request. | LH-RB-02 · `v7.2.0` · `regelwerk/grundlagen-source-precedence.md` §Spec-Stratifizierung | `spec/lastenheft.md` · „Für den initialen Integrationsumfang“ | nein — kein vorhandener Gate-Lauf | Verbindlichkeit unklar |
| F-16 | MEDIUM | Der Nachweis nennt Konfiguration, Herkunft und Nutzungsfälle, nicht aber das Verbot, personenbezogene Leak-Inhalte zu sammeln. Ein Verstoß bliebe bei der Abnahme unbemerkt. | LH-RB-03 | `spec/lastenheft.md` · „Keine gezielte Sammlung“ | nein — kein vorhandener Gate-Lauf | Messmethode deckt Anforderung nicht |
| F-17 | LOW | „Entwurfsvorschläge“ und „Vorschläge zur Freigabe“ doppeln den Dokumentstatus und widersprechen ihm ab `Accepted`. | `v7.2.0` · `regelwerk/grundlagen-source-precedence.md` §Spec-Stratifizierung | `spec/lastenheft.md` · „Alle numerischen Zielwerte sind Vorschläge zur Freigabe“ | nein — kein vorhandener Gate-Lauf | Status außerhalb des Dokumentkopfs |
| F-18 | LOW | Das Standardabrufintervall ist ein Default und wäre hier nur per Change Request änderbar. | `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Spezifikation | `spec/lastenheft.md` · „Standardabrufintervall 60 Minuten“ | nein — kein vorhandener Gate-Lauf | Technische Festlegung im Lastenheft |
| F-19 | LOW | Mehrere Pfade enthalten zusätzliche Szenarien, teils ohne Given/When/Then; LH-QA-03 bündelt mehrere Eigenschaften unter einer ID. Betroffen sind unter anderem LH-FA-02, LH-FA-04 und LH-FA-09. | `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium | `spec/lastenheft.md` · „Bei einer gültigen Exportdatei“ | nein — kein vorhandener Gate-Lauf | Mehrere Szenarien in einem Pfad |
| F-20 | LOW | Die Aussagen zur juristischen Prüfung durch den Entwickler und zur kommerziellen Nutzung (§5) beschreiben weder prüfbares Systemverhalten noch einen Funktionsausschluss. | `v7.2.0` · `regelwerk/modul-03-spec.md` §Regeln gegen typische Fehlannahmen | `spec/lastenheft.md` · „keine juristische Prüfung durch den Entwickler“ | nein — kein vorhandener Gate-Lauf | Aussage ohne prüfbaren Gehalt |
| F-21 | LOW | „Vorfall“ und „Cybervorfall“ sowie „IOC“ und „Indikator“ stehen nebeneinander, die Rollen fehlen. „Behauptet“ ist anders definiert als in LH-FA-05. | `v7.2.0` · `templates/spec/lastenheft.template.md` §6, LH-FA-05 | `spec/lastenheft.md` · „ohne ausreichende unabhängige Bestätigung“ | nein — kein vorhandener Gate-Lauf | Begriff uneinheitlich verwendet |
| F-22 | LOW | LH-QA-07 beginnt bei 360 CSS-Pixeln, WCAG 2.2 AA (Erfolgskriterium 1.4.10, Reflow) aus LH-QA-10 verlangt 320. | LH-QA-07, LH-QA-10 | `spec/lastenheft.md` · „360 bis 1920 CSS-Pixeln“ | nein — kein vorhandener Gate-Lauf | Zwei Anforderungen mit verschiedenen Grenzwerten |
| F-23 | LOW | Bei täglicher Sicherung kann der Datenverlust um die Dauer der Sicherung über 24 Stunden liegen. | LH-QA-05 | `spec/lastenheft.md` · „maximal 24 Stunden Datenverlust“ | nein — kein vorhandener Gate-Lauf | Zwei Anforderungen mit verschiedenen Grenzwerten |
| F-24 | LOW | Zwischen den funktionalen Anforderungen steht nur vor LH-FA-14 eine Trennlinie; die Vorlage setzt sie zwischen allen. | `v7.2.0` · `templates/spec/lastenheft.template.md` §3 | `spec/lastenheft.md` · „LH-FA-14 — Browserbasierte Benutzeroberfläche“ | nein — kein vorhandener Gate-Lauf | Abweichung von der Vorlagenform |
| F-25 | INFO | Es gibt weder ein Verfügbarkeitsziel noch einen Ausschluss; ausgenommen sind nur Hochverfügbarkeitscluster. | `v7.2.0` · `templates/spec/lastenheft.template.md` §4 | `spec/lastenheft.md` · „Hochverfügbarkeitscluster“ | nein — kein vorhandener Gate-Lauf | Qualitätskategorie nicht behandelt |
| F-26 | INFO | Das Präfix `LH` und die Stelle des Versions-Bumps sind in der Konventions-Datei nicht festgelegt. | `v7.2.0` · `regelwerk/grundlagen-source-precedence.md` §Spec-Stratifizierung | `harness/conventions.md` · „MR-000 — Baseline-Aussage“ | nein — kein vorhandener Gate-Lauf | Repo-Deklaration fehlt |
| F-27 | INFO | Das Muster für Anforderungs-IDs ist auskommentiert, obwohl sein Trigger (eigene Kennungen im Lastenheft) eingetreten ist. | Maintainability | `.d-check.yml` · „Requirement-Praefix gehoert dem Adopter“ | nein — kein vorhandener Gate-Lauf | Repo-Deklaration fehlt |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Aufbau: sieben Vorlagen-Abschnitte, keine Platzhalter | geprüft, ohne Befund |
| IDs: eindeutig und lückenlos | geprüft, ohne Befund |
| Je LH-FA drei Pfade und Out-of-Scope | geprüft, ohne Befund |
| Je LH-QA Messmethode, je LH-RB Art und Nachweis | geprüft, ohne Befund |
| Decken-Regel: kein Verweis auf ADR, Slice oder andere Spec-Datei | geprüft, ohne Befund |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 3 |
| MEDIUM | 13 |
| LOW | 8 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Vorausgesetzte Funktion ohne eigene Anforderung (3) · Randfall nicht festgelegt (2) ·
Wechselwirkung zweier Anforderungen nicht geregelt (2) · Messmethode deckt Anforderung nicht (2) · Zwei Anforderungen
mit verschiedenen Grenzwerten (2) · Repo-Deklaration fehlt (2) · alle übrigen je einmal

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (3 HIGH, 13 MEDIUM). Für einen Commit als `Draft` nein: Vor
`Accepted` ist das Lastenheft frei änderbar (`v7.2.0` · `regelwerk/grundlagen-source-precedence.md`
§Spec-Stratifizierung).

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. F-1 bis F-3 brauchen eine Entscheidung des Auftraggebers.
Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der Report ersetzt keine
Verifikation.

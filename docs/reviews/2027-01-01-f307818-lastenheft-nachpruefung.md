# Review-Report: Nachprüfung f307818, `spec/lastenheft.md` — 2027-01-01

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob die Korrekturen die
Findings F-39 bis F-56 erledigen und ob sie neue Widersprüche oder Lücken erzeugen. Kategorien wie in den
Vorgängerreports: HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht erfüllbar;
MEDIUM = Verhalten fehlt, ist mehrdeutig oder nicht prüfbar, mit konkretem Szenario; LOW = geringe Auswirkung, mit
Konventions-Anker; INFO = Hinweis.

**Gegenstand:** `git diff a1aaae4 f307818 -- spec/` und `spec/lastenheft.md` @ f307818 vollständig; 1005 Zeilen, SHA-256
beginnt mit `ebf96812adf5c1bc`. Die Zeilenangaben gelten für diesen Stand.

**Skill:** `.harness/skills/reviewer.md` @ f307818 (Platzhalter für repo-spezifische HIGH-Regeln nicht ausgefüllt)
**Modell:** claude-opus-5-6 · **Datum:** 2027-01-01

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

- `v7.2.0` · `regelwerk/modul-03-spec.md`, `regelwerk/modul-10-review-harness.md`
- `v7.2.0` · `templates/spec/lastenheft.template.md`, `templates/docs/reviews/review-report.template.md`
- `AGENTS.md` (Hard Rules), `harness/conventions.md`
- Vorgängerreports: `2026-12-31-a1aaae4-lastenheft.md`, `2026-12-31-a1aaae4-lastenheft-nachpruefung.md`
- `spec/specification.md`, `SPEC-007` bis `SPEC-010`; für LH-QA-13 auch `repo.mk`, `Makefile`, das Inventar und die
  Beschreibungen von `make environment-check` und `make pin-check`
- Rahmen des Auftraggebers laut Prüfauftrag: Zielbild, UI-Prototyp, lokale CLI mit Web-Schnittstelle, keine Anmeldung;
  nicht selbst Gegenstand von Findings
- LH-FA-01 bis LH-FA-17, LH-QA-01 bis LH-QA-13, LH-RB-01 bis LH-RB-04
- Slice-Plan und ADRs: keine vorhanden

---

## Findings

Jedes Finding folgt dem **§Output-Schema des Reviewer-Skills** — der
verbindlichen Single Source of Truth. Die Spalten unten sind nur
**gespiegelt** (Bequemlichkeit beim Ausfüllen), nicht neu definiert; bei
Abweichung gilt der Skill bzw. dessen Quelle
`v7.2.0` · `regelwerk/modul-10-review-harness.md` §Ziel-Form: Reviewer-Skill.

Die Tabelle enthält nur neue Findings; die Zählung setzt die der Vorgängerreports fort.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-57 | MEDIUM | Nach einer Wiederherstellung soll der Betreiber Löschungen wiederholen oder die Quelle deaktivieren können, bevor abgerufen wird. Beides geht nur in der Weboberfläche, deren Start jede fällige Quelle abruft; eine CLI-Funktion dafür fehlt (Z. 685–688). Fehlt der Schlüssel, holt der erste Start gelöschte Datensätze zurück, bevor er eingreifen kann. | LH-FA-13, LH-FA-02, LH-FA-17 | `spec/lastenheft.md` · „damit der Betreiber die Löschungen wiederholen oder die Quelle vorher deaktivieren kann“, Z. 551; dazu Z. 93–94, 685 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-58 | MEDIUM | Abgelaufene Datensätze bleiben ausgeschlossen, solange die Quelle sie unverändert liefert, auch wenn der Betreiber die Frist danach verlängert oder aufhebt. Eine versehentlich auf einen Tag gesetzte Frist entfernt so den NVD-Bestand ohne Rückweg, denn auch beim Einspielen einer Sicherung gelten die Löschvermerke. Ob eine geänderte Frist für vorhandene Datensätze gilt und was ohne eingestellte Frist gilt, steht nirgends. | LH-FA-13, LH-FA-01, LH-FA-02 | `spec/lastenheft.md` · „Nach Fristablauf entfernte Datensätze werden nicht wieder aufgenommen, solange“, Z. 540; dazu Z. 56, 101, 519, 547 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-59 | MEDIUM | Sicherungen auf Anforderung und vor einer Umstellung bleiben jetzt unbegrenzt. Der Löschhinweis nennt dagegen die „Ablösung“ als Ende, die es für sie nicht gibt. Wer eine Löschpflicht erfüllt und sieben Tage wartet, hält die Inhalte für entfernt, obwohl sie in der Umstellungssicherung weiter stehen. | LH-QA-05, LH-FA-13 | `spec/lastenheft.md` · „eine neuere Programmversion zählen nicht mit und bleiben, bis der Betreiber sie löscht“, Z. 791; dazu Z. 559–560 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-60 | MEDIUM | Nur beim Veröffentlichungsdatum ist geregelt, dass zurückgezogene Datensätze nicht zählen. Zieht CISA den KEV-Eintrag zurück und führt NVD die CVE weiter, ist offen, ob der Filter „bekannte Ausnutzung“ sie noch trifft. Dasselbe gilt für Schweregrad, einen zurückgezogenen OSV-Alias und das Land eines Vorfalls in der Statistik. | LH-FA-10, LH-FA-13, LH-FA-04, LH-FA-08 | `spec/lastenheft.md` · „bekannte Datum ihrer nicht zurückgezogenen Quellendatensätze“, Z. 445; dazu Z. 214, 383, 524 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-61 | MEDIUM | Nach einem später gelegten Beginn oder einer engeren Themenauswahl bleiben ältere Daten bestehen, ihre Datensätze werden beim Abruf aber ausgelassen. Nimmt die Quelle einen solchen Vorfall zurück oder korrigiert ihn, darf das System das übergehen; er bleibt dann als „behauptet“ in Recherche und Statistik. | LH-FA-02, LH-FA-13, LH-FA-05 | `spec/lastenheft.md` · „engere Themenauswahl löscht keine vorhandenen Daten“, Z. 104; dazu Z. 88, 98–101, 518 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-62 | MEDIUM | Ein abgebrochener Lauf zählt nicht als Versuch, also ruft jeder Neustart sofort wieder ab. Erlaubt der Anbieter einen Gesamtabruf pro Tag und startet der Anwender das Programm fünfmal kurz, entstehen fünf Abrufe; Quoten sind nur für manuelle Abrufe und Wiederholungen innerhalb eines Laufs genannt. Auch Fortschritt ist nicht verlangt: Dauert die Erstübernahme länger als jede Nutzung, darf sie jedes Mal von vorn beginnen und nie enden. | LH-FA-02, LH-QA-02 | `spec/lastenheft.md` · „einmalige Abruf; ein durch Beenden des Programms abgebrochener Lauf zählt nicht“, Z. 93; dazu Z. 66, 95, 130, 757 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-63 | MEDIUM | Verknüpft der Betreiber irrtümlich eine Meldung mit einem zurückgezogenen Vorfall, entfällt dessen Kennzeichnung, und die Meldung ist der letzte nicht zurückgezogene Beleg. Lösen wird dann abgelehnt, bei einem Handbeleg auch das Entfernen. Der Vorfall zählt wieder; ohne einen weiteren Beleg hilft nur, Meldung oder Vorfall dauerhaft zu löschen. | LH-FA-03, LH-FA-05 | `spec/lastenheft.md` · „eines Vorfalls lässt sich weder lösen noch, wenn er von Hand erfasst ist, entfernen“, Z. 158; dazu Z. 156, 275, 539 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-64 | LOW | LH-FA-12 zählt auf, welche Regeln aus LH-FA-06 für Indikatoren gelten; die Ausblendung zurückgezogener Einträge fehlt darin. Das Lagebild schließt sie jetzt für alle Datenklassen aus, daher können Recherche und Lagebild verschiedene Zahlen nennen. | LH-FA-12, LH-FA-06, LH-FA-08 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „unbekannt); für Kombination, Datumsgrenzen, Zeitzone, ungenaue und unbekannte Daten und Sortierung“, Z. 496; dazu Z. 327, 378 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-65 | LOW | Zu nicht anwendbaren Löschvermerken nennt das System nur Anzahl und Löschzeitpunkte, nicht die Quelle, obwohl der Vermerk sie enthält. Der Betreiber erfährt nicht, welche Quelle er deaktivieren müsste. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „dafür nötiger Schlüssel fehlt, nennt es deren Anzahl und die Löschzeitpunkte“, Z. 550; dazu Z. 541, 573 | nein — kein vorhandener Gate-Lauf | Kriterium greift nicht |
| F-66 | LOW | Da ein abgebrochener Lauf kein Versuch ist, ist offen, was die Betriebsübersicht danach zeigt. Nach einer abgebrochenen Erstübernahme wären „noch nicht abgefragt“ und „teilweise erfolgreich“ beide begründbar, obwohl schon Daten vorhanden sind. Offen ist auch, ob Absturz und Stromausfall als Beenden gelten. | LH-FA-11, LH-FA-02 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Given eine aktivierte, noch nie abgefragte Quelle“, Z. 480; dazu Z. 93, 110, 469 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |
| F-67 | LOW | Das Glossar folgt den neuen Regeln für Schwachstellen nicht. „Zurückgezogen“ verlangt nur bei Vorfällen, dass alle Belege zurückgenommen sind, und „Veröffentlichungsdatum“ verweist nur für Vorfälle auf eine Sonderregel. | LH-FA-13, LH-FA-10 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „bei Vorfällen sind alle verbliebenen Quellenbelege zurückgenommen“, Z. 969; dazu Z. 444, 524, 972 | nein — kein vorhandener Gate-Lauf | Glossar weicht von Anforderung ab |
| F-68 | LOW | Die Kennzeichnung „zurückgezogen“ entsteht jetzt aus dem Zustand aller Belege, endet aber nur, wenn ein Beleg hinzukommt. Hebt die Quelle ihre Rücknahme auf, kommt keiner hinzu; der wieder gültige Vorfall dürfte ausgeblendet bleiben. | LH-FA-05 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „zusätzlich zum letzten Verifizierungsstatus und entfällt, wenn ein nicht zurückgezogener Quellenbeleg hinzukommt“, Z. 275; dazu Z. 273 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-69 | LOW | Mehrere neue Regeln haben kein Akzeptanzkriterium: Sperre für das Entfernen des letzten Handbelegs (Z. 158), Zuordnung später hinzugekommener Belege (Z. 209), geänderter Beginn und geänderte Themenauswahl samt Anzeige der Unterdeckung (Z. 101–104). | LH-FA-02, LH-FA-03, LH-FA-04 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium | `spec/lastenheft.md` · „Betreiber dabei einem der Vorfälle zu“, Z. 210 | nein — kein vorhandener Gate-Lauf | Regel ohne Kriterium |
| F-70 | INFO | Die Messmethode ruft beide Targets einzeln auf und weist daher nicht nach, dass der Prüflauf vor allen anderen Prüfungen abbricht. `make gates` hält die Reihenfolge heute bei seriellem Lauf ein; mit `make -j` laufen die Prüfungen ohne Ordnungskante parallel. | LH-QA-13 | `spec/lastenheft.md` · „Werkzeug und mit abweichender Version jedes fest vorgegebenen Werkzeugs“, Z. 862; dazu Z. 858 | nein — `make gates` ist auch bei paralleler Ausführung grün | Messmethode deckt Anforderung nicht |
| F-71 | INFO | `SPEC-010` sortiert Indikatoren bei Gleichstand nach Typ und Wert. Liefert eine Quelle denselben Wert in zwei Datensätzen, ist die von LH-FA-06 verlangte eindeutige Reihenfolge damit nicht gegeben; das Lastenheft regelt deren Zusammenführung nicht. | LH-FA-06, LH-FA-12 | `spec/specification.md` · „Vorfall-ID, Meldungs-ID, Kennung; bei Bedrohungsindikatoren Typ und Wert“, Z. 67 | nein — kein vorhandener Gate-Lauf | Tie-Break nicht eindeutig |

### Status der Findings F-39 bis F-56

„Erledigt“ heißt: Der Text regelt den im Befund beschriebenen Fall. Folgelücken sind eigene Findings.

| ID | Status | Beleg im geprüften Stand |
|---|---|---|
| F-39 | erledigt | Z. 539–545, 580–583: Der Fristablauf hinterlässt einen Löschvermerk, eine geänderte Fassung wird mit neuer Frist übernommen; Folgelücke F-58 |
| F-40 | erledigt | Z. 524–525, 575–576: zurückgezogen erst, wenn alle vorhandenen Datensätze es sind; Folgelücken F-60, F-67 |
| F-41 | erledigt | Z. 444–446, 456–457: frühestes Datum der nicht zurückgezogenen Datensätze, mit Kriterium; Folgelücke F-60 |
| F-42 | erledigt | Z. 273–274, 291–292, 969: Der Zustand zählt, nicht das auslösende Ereignis; Folgelücke F-68 |
| F-43 | erledigt | Z. 157–159, 266, 535–537: Sperre gilt auch für Handbelege; fällt der letzte Quellendatensatz weg, gehen sie mit; Folgelücken F-63, F-69 |
| F-44 | erledigt | Z. 528–529, 535–537, 577–579: Handbelege halten einen Vorfall nicht am Leben |
| F-45 | erledigt | Z. 208–210, 236–238: Status und Belege von vorher, spätere Belege ordnet der Betreiber zu; Kriterium dafür fehlt, F-69 |
| F-46 | teilweise | Z. 549–551, 572–574: Nicht anwendbare Löschvermerke werden gemeldet. Die Rückkehr der Daten beim nächsten Abruf kann der Betreiber auf dem vorgesehenen Weg aber nicht verhindern, F-57 und F-65 |
| F-47 | erledigt | Z. 92–93, 140–141: Ein abgebrochener Lauf zählt nicht, die Quelle bleibt fällig; Folgelücken F-62, F-66 |
| F-48 | erledigt | Z. 786–787, 796: neuer Versuch spätestens nach einer Stunde, bis eine Sicherung gelingt |
| F-49 | erledigt | Z. 87–88, 886: Dateiimport bei EuRepoC verpflichtend, automatisierter Export zusätzlich zulässig |
| F-50 | erledigt | Z. 632–634, 648–653: Beschreibung und Kriterium nennen dieselben drei Auswege |
| F-51 | teilweise | Z. 377–378, 327, 443, 663: für Vorfälle, Nachrichten und Schwachstellen angeglichen, für Bedrohungsindikatoren nicht, F-64 |
| F-52 | erledigt | Z. 789–791, 795–796: Die Zahl gilt nur für automatische Sicherungen; Folgelücke F-59 |
| F-53 | erledigt | Z. 53–54, 101–105: Vorbehalt, manuelle Quellen, späterer Beginn und Themenauswahl geregelt; Folgelücken F-61, F-69 |
| F-54 | erledigt | Z. 746–747: Der Import schreibt fortlaufend neue oder geänderte Datensätze |
| F-55 | erledigt | Z. 380–381, 400–401: ungenaue Daten getrennt ausgewiesen, mit Kriterium |
| F-56 | teilweise | Z. 861–862 nennt jedes fest vorgegebene Werkzeug, `repo.mk` stellt `pin-check` hinter `environment-check` und vor die übrigen Gates; die Reihenfolge selbst deckt die Messmethode weiter nicht auf, F-70 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Rahmen des Auftraggebers (lokale CLI, kein Dienst, keine Anmeldung, Quellenzugänge): kein Widerspruch im Text | geprüft, ohne Befund |
| Aufbau, IDs, drei Pfade und Out-of-Scope je LH-FA, Messmethode je LH-QA, Art und Nachweis je LH-RB | geprüft, ohne Befund |
| Decken-Regel: kein Verweis auf ADR, Slice, Spezifikation oder Architektur als Beleg einer Anforderung | geprüft, ohne Befund |
| LH-FA-07, LH-FA-09, LH-FA-14, LH-FA-15, LH-FA-16 | geprüft, ohne Befund |
| LH-QA-01, LH-QA-03, LH-QA-04, LH-QA-06 bis LH-QA-12 | geprüft, ohne Befund |
| LH-RB-01 bis LH-RB-04 | geprüft, ohne Befund |
| LH-QA-13 gegen `SPEC-008`, `SPEC-009` und die Umsetzung in `repo.mk` | geprüft, ohne Befund außer F-70 |
| `SPEC-007` gegen LH-FA-01 und LH-QA-02 | geprüft, ohne Befund |
| Zeilenlänge des Fließtexts in `spec/lastenheft.md` (höchstens 120 Zeichen) | geprüft, ohne Befund |
| Übrige Abschnitte von `spec/specification.md` (überwiegend Platzhalter), `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft, nicht Gegenstand |
| Status von F-1 bis F-38 | nicht erneut geprüft |
| Tatsächliche Schnittstellen, Quoten und Nutzungsbedingungen der sieben Quellen | nicht geprüft |
| `make environment-check` und `make pin-check` mit entferntem oder abweichendem Werkzeug | nicht geprüft |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 7 |
| LOW | 6 |
| INFO | 2 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (6) · Randfall nicht festgelegt (3)
· Kriterium greift nicht · Begriff nicht eindeutig · Glossar weicht von Anforderung ab · Regel ohne Kriterium ·
Messmethode deckt Anforderung nicht · Tie-Break nicht eindeutig

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (7 MEDIUM), nein für den Stand als `Draft`. Von den 18
Findings sind 15 erledigt und drei teilweise erledigt (F-46, F-51, F-56); keines ist unverändert offen.

Gegen `Accepted` spricht vor allem, dass gelöschte Inhalte zurückkehren oder unbemerkt erhalten bleiben können (F-57,
F-59) und dass eine falsch gesetzte Frist Daten ohne Rückweg entfernt (F-58). Ab `Accepted` wäre jede dieser
Korrekturen eine Vertragsänderung mit Change Request. Die LOW- und INFO-Findings stehen dem Wechsel nicht entgegen.

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. F-58, F-59 und F-63 brauchen eine Entscheidung des
Auftraggebers, weil sie frühere Entscheidungen zu Fristen, Sicherungen und Quellenbelegen berühren. Eine Slice-Closure,
in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der Report ersetzt keine Verifikation.

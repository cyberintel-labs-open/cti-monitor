# Review-Report: Nachprüfung a1aaae4 + Arbeitsbaum, `spec/lastenheft.md` — 2026-12-31

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob die Korrekturen die
Findings F-1 bis F-38 erledigen und ob sie neue Widersprüche oder Lücken erzeugen. Kategorien wie im ersten Report:
HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht erfüllbar; MEDIUM = Verhalten
fehlt, ist mehrdeutig oder nicht prüfbar, mit konkretem Szenario; LOW = geringe Auswirkung, mit Konventions-Anker;
INFO = Hinweis.

**Gegenstand:** `git diff a1aaae4 -- spec/lastenheft.md spec/specification.md`, uncommittete Fassung über a1aaae4;
`spec/lastenheft.md` mit 968 Zeilen, SHA-256 beginnt mit `473cedb5f5a876f7`. Die Zeilenangaben gelten für diesen Stand.

**Skill:** `.harness/skills/reviewer.md` @ a1aaae4 (Platzhalter für repo-spezifische HIGH-Regeln nicht ausgefüllt)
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

- `v7.2.0` · `regelwerk/modul-03-spec.md`, `regelwerk/modul-10-review-harness.md`,
  `regelwerk/grundlagen-source-precedence.md`, `regelwerk/grundlagen-referenz-richtung.md`,
  `regelwerk/grundlagen-harness-dateien.md` §Template-Schichtung
- `v7.2.0` · `templates/spec/lastenheft.template.md`
- `AGENTS.md` (Hard Rules), `harness/conventions.md`, MR-001
- Erster Report: `2026-12-31-a1aaae4-lastenheft.md`
- Entscheidungen des Auftraggebers laut Prüfauftrag zu F-2, F-3, F-6 bis F-8, F-10 bis F-14, F-16, F-19, F-20, F-25,
  F-33, F-36 und LH-QA-13; sie sind nicht selbst Gegenstand von Findings
- LH-FA-01 bis LH-FA-17, LH-QA-01 bis LH-QA-13, LH-RB-01 bis LH-RB-04
- Slice-Plan und ADRs: keine vorhanden

---

## Findings

Jedes Finding folgt dem **§Output-Schema des Reviewer-Skills** — der
verbindlichen Single Source of Truth. Die Spalten unten sind nur
**gespiegelt** (Bequemlichkeit beim Ausfüllen), nicht neu definiert; bei
Abweichung gilt der Skill bzw. dessen Quelle
`v7.2.0` · `regelwerk/modul-10-review-harness.md` §Ziel-Form: Reviewer-Skill.

Die Tabelle enthält nur neue Findings; die Zählung setzt die des ersten Reports fort.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-39 | MEDIUM | Offen ist, ob auch der Fristablauf einen Löschvermerk hinterlässt. Ohne ihn kommt ein abgelaufener KEV-Eintrag beim nächsten Abruf zurück und seine Frist beginnt neu; mit ihm bleibt eine später von der Quelle geänderte Schwachstelle dauerhaft ausgeschlossen. | LH-FA-13 | `spec/lastenheft.md` · „Gelöschte Inhalte dürfen durch erneuten Import nicht“, Z. 517; dazu Z. 507, 513, 548 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-40 | MEDIUM | Schwachstellen werden jetzt automatisch zusammengeführt, die Rücknahme ist aber nur je Datensatz geregelt. Zieht OSV seinen Eintrag zurück, während NVD und KEV dieselbe CVE weiter führen, darf das System die ausgenutzte Schwachstelle standardmäßig ausblenden. | LH-FA-13, LH-FA-04, LH-FA-10 | `spec/lastenheft.md` · „Nimmt eine Quelle einen Datensatz zurück“, Z. 504; dazu Z. 206, 316, 534 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-41 | MEDIUM | Eine zusammengeführte Schwachstelle trägt je Quelle ein eigenes Veröffentlichungsdatum. LH-FA-06 bestimmt das maßgebliche Datum nur für Vorfälle, daher trifft der Zeitfilter je nach Umsetzung das Datum aus NVD, KEV, OSV oder jedes davon. | LH-FA-10, LH-FA-04, LH-FA-06 | `spec/lastenheft.md` · „Veröffentlichungszeitraum und Kennzeichnung als zurückgezogen; im Übrigen“, Z. 428; dazu Z. 307 | nein — kein vorhandener Gate-Lauf | Bezugspunkt nicht festgelegt |
| F-42 | MEDIUM | Quelle A hat ihre Meldung zurückgezogen, danach läuft die Frist der Meldung aus B ab. Es bleibt nur der zurückgezogene Beleg, aber keine Quelle hat den „letzten verbliebenen“ zurückgezogen: Nach LH-FA-05 fehlt der Fall, nach dem Glossar ist der Vorfall zurückgezogen. Bleibt er ungekennzeichnet, zählt er in der Statistik und hat kein Veröffentlichungsdatum. | LH-FA-05, LH-FA-06, LH-FA-13 | `spec/lastenheft.md` · „Hat die Quelle auch den letzten verbliebenen Beleg“, Z. 264; dazu Z. 261, 307, 514, 932 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-43 | MEDIUM | Ein von Hand erfasster Beleg „kann entfernt werden“, der letzte nicht zurückgezogene Beleg lässt sich aber „nicht lösen“. Ist nach einem Fristablauf nur der Handbeleg übrig, führt dessen Entfernung je nach Lesart zur Ablehnung (Z. 151) oder zum Entfernen des ganzen Vorfalls (Z. 515). | LH-FA-05, LH-FA-03, LH-FA-13 | `spec/lastenheft.md` · „solcher gekennzeichnet und kann geändert und entfernt“, Z. 257; dazu Z. 151, 515 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-44 | MEDIUM | Von Hand erfasste Belege haben keine Frist. Läuft die Frist der einzigen Quellenmeldung ab, entfallen Titel, Organisation und Land, der Vorfall bleibt wegen des Handbelegs aber unbegrenzt als leere Hülle bestehen und zählt weiter. | LH-FA-13, LH-FA-05 | `spec/lastenheft.md` · „Quelle; liefert die Quelle ihn unverändert erneut“, Z. 508; dazu Z. 513 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-45 | MEDIUM | Der Betreiber führt zwei Vorfälle zusammen, setzt den Status auf bestätigt und erfasst dazu einen Beleg von Hand. Macht er die Zusammenführung rückgängig, ist offen, welcher der beiden Vorfälle Beleg, Status und neue Verknüpfungen erhält; beide als bestätigt auszuweisen wäre konform. | LH-FA-04, LH-FA-05 | `spec/lastenheft.md` · „Given eine irrtümliche Zusammenführung“, Z. 228; dazu Z. 202, 252, 255 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-46 | MEDIUM | Geschützte Quellenidentitäten in Löschvermerken setzen ein Geheimnis außerhalb des Datenbestands voraus. Fällt der Datenträger aus, kann es mit verloren sein; dann greifen auch die älteren Löschvermerke der Sicherung nicht, und der nächste Abruf bringt die Daten zurück. Das Kriterium lässt das System trotzdem nur die Zeit seit der Sicherung nennen. | LH-FA-13, LH-FA-17 | `spec/lastenheft.md` · „seit der Sicherung als Zeitraum, für den Löschungen“, Z. 544; dazu Z. 518, 523 | nein — kein vorhandener Gate-Lauf | Kriterium greift nicht |
| F-47 | MEDIUM | Die Fälligkeit zählt ab dem Beginn des letzten Versuchs, auch wenn das Programm ihn abbrach. Beendet der Anwender das Programm während der ersten NVD-Übernahme und startet es fünf Minuten später neu, ruht der unvollständige Import bei 24-Stunden-Intervall bis zum nächsten Tag; bei täglich kurzer Nutzung wiederholt sich das. | LH-FA-02 | `spec/lastenheft.md` · „das Abrufintervall abgelaufen ist oder noch kein Versuch“, Z. 92; dazu Z. 112, 126 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-48 | MEDIUM | Fehlgeschlagene Sicherungen sind von der 24-Stunden-Grenze ausgenommen, ein neuer Versuch ist nicht verlangt. Scheitert eine Sicherung einmal wegen eines kurz getrennten Laufwerks, wäre ein tagelanger Lauf ohne weitere Sicherung konform. | LH-QA-05 | `spec/lastenheft.md` · „Ruhezustand ist, und fehlgeschlagene Sicherungen“, Z. 750 | nein — kein vorhandener Gate-Lauf | Fehlerpfad fehlt |
| F-49 | MEDIUM | Der Dateiimport ist Pflicht (Z. 87), nach der Tabelle aber nur bei EuRepoC und dort nur wahlweise vorgesehen. Wird EuRepoC per automatisiertem Export angebunden, ist die Tabelle erfüllt, und keine Quelle nimmt eine Datei an; Aktualitätsfrist und Datenstand manueller Quellen sind dann nicht abnehmbar. | LH-RB-02, LH-FA-02, LH-QA-02 | `spec/lastenheft.md` · „automatisierter Export oder manueller Dateiimport \| berichtet“, Z. 849; dazu Z. 87, 846 | nein — kein vorhandener Gate-Lauf | Verbindlichkeit unklar |
| F-50 | LOW | Das Kriterium hebt die Abrufsperre nach einer „erneuten Prüfung“ auf, die Beschreibung nur nach einer erfolgreichen oder nach Entfernen eines optionalen Zugangs. Lehnt der Anbieter den Zugang erneut ab, widersprechen sich beide. | LH-FA-15 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Ersetzung oder erneuten Prüfung erfolgen keine“, Z. 618; dazu Z. 598 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-51 | LOW | Zurückgezogene Nachrichten und Schwachstellen sind in der Recherche ausgeblendet, das Lagebild schließt nur zurückgezogene Vorfälle aus. Für dieselbe Auswahl nennen beide Ansichten verschiedene Zahlen. | LH-FA-08, LH-FA-10, LH-FA-16 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „zurückgezogen gekennzeichnete Vorfälle werden standardmäßig“, Z. 367; dazu Z. 316 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-52 | LOW | Alle Sicherungen teilen sich die Vorgabe sieben. Sichert der Betreiber bei einer Fehlersuche siebenmal in einer Stunde, sind alle älteren Stände gelöscht, auch die Sicherung vor einer Programmumstellung. | LH-QA-05, LH-FA-17 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Ablageort und Zahl der aufbewahrten Sicherungen“, Z. 753; dazu Z. 666 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-53 | LOW | „Lädt der nächste Abruf die fehlenden Datensätze nach“ gilt ohne Vorbehalt, obwohl eine Quelle ältere Daten womöglich nicht anbietet und manuelle Quellen keinen Abruf haben. Offen sind ein später gelegter Beginn und eine erweiterte Themenauswahl; diese fehlt auch in der Aufzählung von LH-FA-01. | LH-FA-02, LH-FA-01, LH-RB-02 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Verlegt der Betreiber den Beginn zurück“, Z. 100; dazu Z. 53, 856 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-54 | LOW | Der Lasttest darf denselben Import wiederholen. Ab dem zweiten Durchlauf sind alle 10.000 Datensätze unverändert und werden nicht geschrieben; gemessen wird dann ohne die Schreiblast eines echten Imports. | LH-QA-01 · `v7.2.0` · `templates/spec/lastenheft.template.md` §4 | `spec/lastenheft.md` · „gesamten Messung läuft und dafür bei Bedarf wiederholt“, Z. 712; dazu Z. 88 | nein — kein vorhandener Gate-Lauf | Messmethode deckt Anforderung nicht |
| F-55 | LOW | Ungenaue Daten zählen in Zeitreihen mit ihrem ersten Tag. Nur auf das Jahr genaue Vorfälle erscheinen dadurch als Häufung am 1. Januar; ein Hinweis ist für die Zeitreihe nicht verlangt. | LH-FA-06, LH-FA-08 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „überschneidet, und wird ungenau angezeigt“, Z. 314 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-56 | INFO | Bei abweichender d-check-Version bricht der Prüflauf heute nicht vor allen anderen Prüfungen ab: `make environment-check` prüft d-check nur auf Anwesenheit, `make pin-check` läuft nach den übrigen Gates. Das ist offene Arbeit an der Umsetzung; die Messmethode deckt es nicht auf, weil sie nur Go nennt. | LH-QA-13 | `spec/lastenheft.md` · „Werkzeug und mit abweichender Go-Version“, Z. 825; dazu Z. 821 | nein — `make gates` ist auch bei dieser Reihenfolge grün | Messmethode deckt Anforderung nicht |

### Vorschläge und Entscheidungsbedarf

Der Auftrag verlangt je Finding einen Vorschlag. Er steht getrennt vom Befund, weil Skill und Vorlage dort keinen
Lösungsvorschlag zulassen. „Ja“ heißt: Der Auftraggeber entscheidet; der Vorschlag ist dann eine Empfehlung.

| ID | Entscheidung nötig | Vorschlag |
|---|---|---|
| F-39 | ja | Nach Fristablauf bleibt ein Löschvermerk; unverändert gelieferte Datensätze werden nicht aufgenommen, eine danach von der Quelle geänderte Fassung schon, mit neuer Frist. Vom Betreiber gelöschte Datensätze bleiben auch bei Änderungen ausgeschlossen. Je ein Kriterium ergänzen. |
| F-40 | nein | Eine Schwachstelle gilt erst als zurückgezogen, wenn alle ihre verbliebenen Datensätze zurückgezogen sind; vorher ist nur der einzelne Beleg gekennzeichnet. Boundary mit OSV und NVD ergänzen. |
| F-41 | nein | Dieselbe Regel wie bei Vorfällen: frühestes bekanntes Datum der nicht zurückgezogenen Datensätze; die Einzeldaten bleiben sichtbar. |
| F-42 | nein | Als Zustand statt als Ereignis fassen: Sind Belege vorhanden, aber alle zurückgezogen, ist der Vorfall zurückgezogen, gleich wodurch der Zustand entstand. Das entspricht dem Glossar. |
| F-43 | nein | Die Sperre in LH-FA-03 ausdrücklich auf von Hand erfasste Belege ausdehnen und in LH-FA-05 darauf verweisen. |
| F-44 | ja | Handbelege halten einen Vorfall nicht am Leben, wenn alle Datensätze der Quellen durch Frist entfallen sind: Der Vorfall wird mit ihnen entfernt. Alternativ bleibt er bestehen, sofern der Betreiber eigene Angaben zu Titel und Organisation gemacht hat. |
| F-45 | nein | Beide Vorfälle erhalten Status und Belege von vor der Zusammenführung; später hinzugekommene Belege ordnet der Betreiber beim Rückgängigmachen zu, und beide werden zur erneuten Bewertung gekennzeichnet. |
| F-46 | nein | Kriterium ergänzen: Sind Löschvermerke der Sicherung nicht anwendbar, sagt das System das und nennt als Zeitraum den gesamten Bestand, nicht nur die Zeit seit der Sicherung. Es weist vor dem ersten Abruf darauf hin. |
| F-47 | nein | Ein durch das Programmende abgebrochener Lauf bleibt fällig und wird beim nächsten Start fortgesetzt oder wiederholt; Quoten gelten weiter. |
| F-48 | nein | Nach einer fehlgeschlagenen Sicherung einen neuen Versuch spätestens nach einer Stunde verlangen, bis eine gelingt; die Anzeige bleibt so lange bestehen. |
| F-49 | ja | Dateiimport für EuRepoC verpflichtend, automatisierter Export zusätzlich erlaubt. Alternativ den Dateiimport insgesamt wahlfrei stellen und LH-FA-02, LH-FA-11 und LH-QA-02 anpassen. |
| F-50 | nein | Im Kriterium die Aufzählung der Beschreibung übernehmen: ersetzt, erfolgreich geprüft oder, wenn optional, entfernt. |
| F-51 | nein | Den Ausschluss in LH-FA-08 auf alle Datenklassen mit dieser Kennzeichnung ausdehnen. |
| F-52 | nein | Die Zahl nur auf automatische Sicherungen anwenden; Sicherungen auf Anforderung und vor einer Umstellung löscht der Betreiber selbst. |
| F-53 | nein | „Soweit die Quelle sie bereitstellt“ ergänzen und eine Unterdeckung anzeigen; bei manuellen Quellen wirkt der neue Beginn beim nächsten Dateiimport. Ein später gelegter Beginn löscht nichts; eine erweiterte Themenauswahl wirkt wie ein zurückverlegter Beginn. Themenauswahl in LH-FA-01 nennen. |
| F-54 | nein | Verlangen, dass der Import während der Messung fortlaufend neue oder geänderte Datensätze schreibt. |
| F-55 | nein | In Zeitreihen den Anteil ungenauer Daten ausweisen; Vorfälle, deren Genauigkeit gröber ist als die Zeitstufe, getrennt zeigen. |
| F-56 | nein | Messmethode um eine abweichende d-check-Version ergänzen; die Reihenfolge der Prüfungen in der Umsetzung nachziehen. |

### Status der Findings F-1 bis F-38

| ID | Status | Beleg im geprüften Stand |
|---|---|---|
| F-1 | erledigt | Z. 88, 105–113, 124, 937 |
| F-2 | erledigt nach Entscheidung | Z. 522–524, 539, 542; Folgelücke F-46 |
| F-3 | erledigt | Z. 560, 658, 751 |
| F-4 | erledigt | Z. 201, 206–208, 216; Folgelücken F-40, F-41 |
| F-5 | erledigt | Z. 746–751, 757; Folgelücke F-48 |
| F-6 | erledigt | Z. 155–157, 172, 250, 284 |
| F-7 | erledigt | Z. 151, 181, 307, 328, 915 |
| F-8 | erledigt | Z. 255–259, 272, 286; Folgelücken F-43, F-44 |
| F-9 | erledigt | Z. 197, 222, 224 |
| F-10 | erledigt | Z. 202–204, 226, 262–264, 282, 299 |
| F-11 | erledigt | Z. 507; Folgelücke F-39 |
| F-12 | erledigt | Z. 509–515, 545; Folgelücke F-42 |
| F-13 | erledigt | Z. 400, 412, 873–877, 882 |
| F-14 | erledigt nach Entscheidung | Z. 532, 753; Folgelücke F-52 |
| F-15 | erledigt | Z. 660–663, 681, 686 |
| F-16 | erledigt | Z. 665–667, 679, 688 |
| F-17 | erledigt | Z. 721, 725 |
| F-18 | erledigt | Z. 387–389 |
| F-19 | erledigt nach Entscheidung | Z. 97–101, 131, 856; Folgelücke F-53 |
| F-20 | erledigt | Z. 707–713; Folgelücke F-54 |
| F-21 | erledigt | Z. 74, 596–600, 612, 614; Folgelücke F-50 |
| F-22 | erledigt | Z. 91–95, 134, 938; Folgelücke F-47 |
| F-23 | erledigt | Z. 55, 782–787 |
| F-24 | erledigt | Z. 160–162, 175 |
| F-25 | erledigt | Z. 846–854; Folgelücke F-49 |
| F-26 | erledigt | Z. 732, 735 |
| F-27 | erledigt | Z. 316, 332 |
| F-28 | erledigt | Z. 428, 504, 534, 628; Folgelücke F-51 |
| F-29 | erledigt | Z. 311, 313, 330; Folgelücke F-55 |
| F-30 | erledigt | Z. 772, 777 |
| F-31 | erledigt | Z. 880; der Satz zu den Pflichten des Softwareanbieters ist entfallen |
| F-32 | erledigt | Z. 519–520 |
| F-33 | erledigt | Z. 830, 834 |
| F-34 | erledigt | Z. 318; Schlüssel als `SPEC-010` in der Spezifikation |
| F-35 | erledigt | Z. 40–46, 946–964 |
| F-36 | erledigt nach Entscheidung | Werte bestätigt: Z. 198, 677, 700, 754 |
| F-37 | erledigt nach Entscheidung | Z. 820–825, Anforderung bleibt und ist um Soll und Ist je Lauf ergänzt; Hinweis F-56 |
| F-38 | erledigt | Z. 26 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen des Auftraggebers laut Prüfauftrag: alle im Text umgesetzt | geprüft, ohne Befund |
| Aufbau, IDs, drei Pfade je LH-FA, Messmethode je LH-QA, Art und Nachweis je LH-RB | geprüft, ohne Befund |
| Decken-Regel: kein Verweis auf eine konkrete ADR, einen Slice oder eine Festlegung der Spezifikation | geprüft, ohne Befund |
| `spec/specification.md`: neue Zeile `SPEC-010`, Kennung eindeutig, präzisiert ohne zu erweitern | geprüft, ohne Befund |
| Glossar gegen geänderte Begriffe | geprüft, ohne Befund außer F-42 |
| LH-FA-07, LH-FA-09, LH-FA-11, LH-FA-12, LH-FA-14, LH-QA-02 bis LH-QA-04, LH-QA-06 bis LH-QA-12, LH-RB-01, LH-RB-03, LH-RB-04 | geprüft, ohne Befund |
| Zeilenlänge des Fließtexts (höchstens 120 Zeichen) | geprüft, ohne Befund |
| Übrige Abschnitte von `spec/specification.md`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft, nicht Gegenstand |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 11 |
| LOW | 6 |
| INFO | 1 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (6) · Randfall nicht festgelegt (6)
· Messmethode deckt Anforderung nicht (2) · Bezugspunkt nicht festgelegt · Kriterium greift nicht · Fehlerpfad fehlt ·
Verbindlichkeit unklar

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (11 MEDIUM). Für einen Commit als `Draft` nein: Vor
`Accepted` ist das Lastenheft frei änderbar (`v7.2.0` · `regelwerk/grundlagen-source-precedence.md`
§Spec-Stratifizierung). Alle 38 Findings des ersten Reports sind erledigt.

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. Eine Entscheidung des Auftraggebers brauchen F-39, F-44
und F-49; alle übrigen lassen sich ohne sie beheben. Eine Slice-Closure, in die die Finding-Klassen eingehen könnten,
gibt es noch nicht. Der Report ersetzt keine Verifikation.

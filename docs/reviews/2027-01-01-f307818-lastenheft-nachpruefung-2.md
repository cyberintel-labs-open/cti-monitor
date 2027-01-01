# Review-Report: Nachprüfung 2 zu f307818, uncommittete Korrekturen am Lastenheft — 2027-01-01

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob die Korrekturen die
Findings F-57 bis F-71 und die Reste von F-46, F-51 und F-56 erledigen und ob sie neue Widersprüche oder Lücken
erzeugen. Kategorien: HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht
erfüllbar; MEDIUM = führt bei Umsetzung oder Abnahme zu falschem oder strittigem Ergebnis, mit konkretem Ablauf;
LOW = geringe Auswirkung, mit Konventions-Anker; INFO = Hinweis.

**Gegenstand:** Commit f307818 **plus uncommittete Änderungen** im Arbeitsbaum an `spec/lastenheft.md`,
`spec/specification.md` und `repo.mk` (`git diff`). `spec/lastenheft.md` wurde vollständig gelesen, 1067 Zeilen; alle
Zeilenangaben gelten für diesen Stand.

| Datei | SHA-256 des geprüften Stands |
|---|---|
| `spec/lastenheft.md` | `ad66ee7f7961c0f95a90a15ed6c563e5c8ac9c5c3a2ede73e5397bb828491c7d` |
| `spec/specification.md` | `7d5f0de97c0dd0280a5de63f8f98bbd650318761b5b14d0b97c992e841788cfe` |
| `repo.mk` | `6f5f5ab653187710cd10a1adcec62ab1a67c081d0fb7ed2f7ef6feae6e02b1c3` |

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

- `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium
- `v7.2.0` · `templates/docs/reviews/review-report.template.md`
- `AGENTS.md` (Hard Rules)
- Vorgängerreport `2027-01-01-f307818-lastenheft-nachpruefung.md`; Wortlaut von F-39 bis F-56 aus
  `2026-12-31-a1aaae4-lastenheft-nachpruefung.md`
- Für LH-QA-13: `Makefile`, `repo.mk`, `harness/mk/`, Inventar und Skripte von `make environment-check` und
  `make pin-check`, `SPEC-008` bis `SPEC-010`
- Entscheidungen des Auftraggebers laut Prüfauftrag; als Entscheidung nicht Gegenstand von Findings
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
| F-72 | MEDIUM | Die Wiederherstellung wendet ausnahmslos alle Löschvermerke an, auch solche aus Fristablauf, deren Frist inzwischen verlängert ist oder deren Datensatz längst wieder aufgenommen wurde. Sie entfernt damit Datensätze, die nach Z. 584–587 vorhanden sein müssen, samt Betreiberentscheidungen und Handbelegen; welche Frist gilt, die der Sicherung oder die des ersetzten Datenbestands, steht nirgends. | LH-FA-13, LH-FA-17 | `spec/lastenheft.md` · „wendet das System alle Löschvermerke an, die in der Sicherung oder im noch“, Z. 596; dazu Z. 584–588, 617–619 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-73 | MEDIUM | Ein von Hand erfasster Beleg hält einen Vorfall nicht zurückgezogen, trägt aber weder Organisation noch Land, Branche oder Akteur. Zieht die einzige Vorfallquelle ihre Meldung zurück, zählen deren Werte nicht mehr: Der bestätigte Vorfall ist über Organisation und Land nicht mehr auffindbar und steht in der Statistik unter unbekannt. | LH-FA-13, LH-FA-05, LH-FA-06, LH-FA-08 | `spec/lastenheft.md` · „nicht zurückgezogen ist, zählen die Werte zurückgezogener Datensätze weder“, Z. 565; dazu Z. 179–181, 292–293, 301–304, 310–312 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-74 | LOW | Nur für Entscheidungen, die „mit einem Vorfall“ entfernt wurden, steht fest, dass sie nicht zurückkehren. Kehrt ein abgelaufener Datensatz zurück, dessen zusammengeführter Vorfall dank einer zweiten Quelle fortbesteht, ist offen, ob er diesem wieder zugeordnet wird oder einen zweiten Vorfall bildet, der extra zählt. | LH-FA-13, LH-FA-04 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Betreiberentscheidungen und von Hand erfasste Belege, die mit einem Vorfall entfernt wurden“, Z. 588; dazu Z. 577–578, 590 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-75 | LOW | Ohne Schlüssel kann der Betreiber die betroffenen Löschungen nicht wiederholen: Die Datensätze fehlen in der Sicherung, und das System kennt nur Anzahl und Zeitpunkte. Hebt er die Sperre auf, ohne die Quelle dauerhaft zu deaktivieren, kehren sie zurück, obwohl Z. 583 und Z. 643 das ohne Ausnahme ausschließen. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Währenddessen kann er Löschungen wiederholen und Quellen deaktivieren“, Z. 601; dazu Z. 583, 598–599, 643 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-76 | LOW | Es ist offen, ob die Quelle selbst zu den „Werten“ eines zurückgezogenen Datensatzes gehört. Der Filter nach Quelle CISA KEV darf eine CVE, deren KEV-Eintrag zurückgezogen ist, daher treffen oder auslassen. | LH-FA-13, LH-FA-06, LH-FA-10 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „für Filter und Sortierung noch für Statistik und Widersprüche“, Z. 566; dazu Z. 340, 473 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |
| F-77 | LOW | Die Trennung zusammengeführter Schwachstellen ist nur für die Rücknahme geregelt. Streicht OSV einen falschen Alias per Korrektur oder wird der verbindende Datensatz gelöscht oder läuft ab, steht nicht fest, ob die beiden CVE wieder einzeln zählen. | LH-FA-04, LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „die nur durch ihn zusammengeführt waren, werden wieder getrennt“, Z. 239; dazu Z. 577–578 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-78 | LOW | Übernommene Teilabrufe werden ohne zeitliche Grenze nicht erneut angefordert. Setzt ein Lauf nach zwei Monaten fort, gilt er als vollständig durchlaufen und die Quelle als aktuell, obwohl die erste Hälfte zwei Monate alt ist; bei seitenweisem Abruf können sich Datensätze zwischen den Seiten verschoben haben, die Z. 121–122 nicht überspringen lässt. | LH-FA-02, LH-QA-02 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „erneut angefordert, soweit die Quelle Teilabrufe anbietet“, Z. 98; dazu Z. 120–122, 150–151, 814 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-79 | LOW | Das Root-Makefile sagt weiter, `.NOTPARALLEL` sei bewusst nicht gewählt und `make -j` fahre die Checks parallel; `harness/mk/environment.mk` und der Hilfetext von `make gates` sagen dasselbe. Seit der Änderung in `repo.mk` trifft das nicht mehr zu. | `AGENTS.md` §3.7 | `repo.mk` · „die Reihenfolge auch bei `make -j`; es gilt fuer alle Targets dieses Makefiles“, Z. 34; dazu `Makefile`, Z. 4, 27–28, `harness/mk/environment.mk`, Z. 9–10 | nein — `make gates` prüft Kommentare nicht | Kommentar weicht vom Verhalten ab |
| F-80 | INFO | Mit `make -k gates` laufen nach einem Umgebungsbefund trotzdem alle übrigen Prüfungen; der Lauf bleibt rot und schreibt keinen Gate-Nachweis. LH-QA-13 und die Messmethode nennen diesen Aufruf nicht. | LH-QA-13 | `spec/lastenheft.md` · „bricht der Prüflauf vor allen anderen Prüfungen ab“, Z. 919 | ja — `make -k gates` mit abweichendem Werkzeug | Messmethode deckt Anforderung nicht |
| F-81 | INFO | Eine erstmals gesetzte oder verkürzte Frist entfernt ältere Datensätze sofort, samt Betreiberentscheidungen und Handbelegen, die auch eine spätere Verlängerung nicht zurückbringt. Ein vorheriger Hinweis auf die Zahl betroffener Einträge oder eine Bestätigung ist nicht verlangt, anders als beim Entfernen eines Zugangs (Z. 705). | LH-FA-13 | `spec/lastenheft.md` · „Eine geänderte Frist gilt auch für vorhandene Datensätze, gerechnet ab deren“, Z. 572; dazu Z. 588 | nein — kein vorhandener Gate-Lauf | Betreiberentscheidung ohne Warnung |
| F-82 | INFO | Ob eine Zugangsprüfung nach LH-FA-15 während der Abrufsperre erlaubt ist, steht nicht da. Sie ist dort als „Abruf“ bezeichnet, überträgt aber keine Datensätze; nach einer Wiederherstellung ohne Schlüssel müssen Zugänge ohnehin neu hinterlegt werden. | LH-FA-13, LH-FA-15 | `spec/lastenheft.md` · „erfolgen weder Abrufe noch Dateiimporte, auch nicht“, Z. 600; dazu Z. 685–687, 757–759 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |

### Abläufe zu den MEDIUM-Findings

**F-72, Ablauf 1.** Die Frist von EuRepoC steht auf 365 Tagen. Am Dienstag stellt der Betreiber versehentlich 3 Tage
ein; fast alle Vorfälle werden mit Zusammenführungen, Status und Handbelegen entfernt, je Datensatz bleibt ein
Löschvermerk. Die Sicherung vom Montag enthält noch alles. Spielt er sie ein, entfernt das System nach Z. 596 dieselben
Datensätze sofort wieder, weil ihre Löschvermerke im vorhandenen Datenbestand stehen. Eine Verlängerung der Frist bringt
danach die Datensätze zurück, nicht aber die Entscheidungen, die in der Sicherung standen.

**F-72, Ablauf 2.** Ein Datensatz läuft ab, der Betreiber hebt die Frist auf, der nächste Abruf holt ihn zurück. Danach
entsteht eine Sicherung mit Datensatz und altem Löschvermerk, denn dessen Ende ist nirgends geregelt. Beim Einspielen
wird der gültige Datensatz wieder entfernt. Dasselbe gilt für eine geänderte Fassung, die mit neuer Frist aufgenommen
wurde.

**F-73.** Ransomware.live meldet „Muster GmbH“, Land Deutschland. Der Betreiber erfasst die Mitteilung der Firma
von Hand als Beleg und setzt den Status auf bestätigt wie im Happy Path Z. 310–312. Später zieht Ransomware.live die
Meldung zurück. Der Handbeleg bleibt, also ist der Vorfall nicht zurückgezogen, und die Werte der Meldung zählen nicht
mehr. Der Filter „Deutschland“ und die Suche nach „Muster“ finden den bestätigten Vorfall nicht, das Lagebild zählt ihn
unter unbekanntem Land. Werte von Hand eintragen kann der Betreiber nach Z. 179–181 nur bei Vorfällen, die er aus einer
Nachrichtenmeldung angelegt hat. Mit einer verknüpften Nachrichtenmeldung statt des Handbelegs gilt dasselbe.

### Status der geprüften Findings

„Erledigt“ heißt: Der Text regelt den im Befund beschriebenen Fall. Folgelücken sind eigene Findings.

| ID | Status | Beleg im geprüften Stand |
|---|---|---|
| F-46 | erledigt | Z. 598–602, 623–625: Nicht anwendbare Löschvermerke werden je Quelle gemeldet, bis zur Aufhebung durch den Betreiber wird nichts abgerufen; Folgelücke F-75 |
| F-51 | erledigt | Z. 408–409, 533–534, 546–547: Auch zurückgezogene Indikatoren sind in Recherche und Lagebild ausgeblendet |
| F-56 | erledigt | Z. 922–924 und `repo.mk`, Z. 33–36: Messmethode verlangt `make gates` mit fehlendem und abweichendem Werkzeug; Gegenprobe unten |
| F-57 | erledigt | Z. 94–95, 599–602, 626–628, 641–642: Abrufsperre gilt für Start, Kommandozeile, Dateiimport und Neustart |
| F-58 | erledigt | Z. 571–573, 584–587, 636–640: Wirkung einer geänderten, aufgehobenen und fehlenden Frist geregelt, mit Kriterien. Der im Befund ebenfalls genannte Weg über eine Sicherung bleibt versperrt, F-72 |
| F-59 | erledigt | Z. 610–611 und 851–852 stimmen überein |
| F-60 | erledigt | Z. 565–568, 475, 489–490: Land, Schweregrad und Ausnutzung geregelt, mit Kriterium; Folgelücken F-73, F-76 |
| F-61 | erledigt | Z. 106–107, 157–158: Korrekturen und Rücknahmen vorhandener Daten werden weiter übernommen |
| F-62 | erledigt | Z. 95–98, 148–151: Quoten gelten über Neustarts hinweg, Teilabrufe werden fortgesetzt; Folgelücke F-78 |
| F-63 | erledigt | Z. 174–176, 205–210: Auch ein zurückgezogener Beleg genügt zum Lösen, Handbelege sind jederzeit entfernbar |
| F-64 | erledigt | Z. 533–534, 546–547 |
| F-65 | erledigt | Z. 599, 624: „je Quelle“ in Beschreibung und Kriterium |
| F-66 | erledigt | Z. 117–118, 505–506, 516–518: eigenes Ergebnis „unterbrochen“, Absturz und Stromausfall eingeschlossen |
| F-67 | erledigt | Z. 1031, 1034: Glossar nennt Schwachstellen und beide Regeln |
| F-68 | erledigt | Z. 302–304, 322–323: Aufgehobene Rücknahme beendet die Kennzeichnung, mit Kriterium |
| F-69 | erledigt | Z. 152–158 und 263–264: Kriterien für Beginn, Themenauswahl, Unterdeckung und Zuordnung; die Sperre für den letzten Handbeleg gibt es nicht mehr (Z. 176) |
| F-70 | erledigt | Z. 923–924 und `.NOTPARALLEL` in `repo.mk`, Z. 35; Gegenprobe unten |
| F-71 | erledigt | `SPEC-010`: Typ, Wert, Quelle und Quellenidentität |

### Gegenprobe zu LH-QA-13

Gelaufen in zwei Kopien des Repos außerhalb des Arbeitsbaums, GNU Make 4.3: einmal mit der geänderten, einmal mit der
`repo.mk` aus f307818. Geprüft ist, ob eine andere Prüfung als `make environment-check` und `make pin-check`
eine Ausgabe erzeugt. Jeder Lauf mit Abweichung endete rot und nannte Werkzeug, Soll und Ist.

| Fall | geändert, seriell | geändert, `-j8` | geändert, `-k -j8` | f307818, `-j8` |
|---|---|---|---|---|
| Go fehlt | keine | keine | ja | ja |
| Go weicht ab | keine | keine | ja | ja |
| d-check fehlt | keine | keine | ja | ja |
| d-check weicht ab | keine | keine | ja | ja |

In unveränderter Umgebung ist `make -j8 gates` in beiden Kopien grün; mit der geänderten `repo.mk` laufen die Prüfungen
in fester Reihenfolge, mit der alten durcheinander.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen des Auftraggebers laut Prüfauftrag: kein Widerspruch im Text außer F-72 zur zurückholenden Wirkung einer geänderten Frist | geprüft, ohne weiteren Befund |
| Abrufsperre gegen LH-FA-01, LH-FA-02, LH-FA-14, LH-FA-17 und LH-QA-05 | geprüft, ohne Befund |
| Ergebnis „unterbrochen“ gegen LH-FA-08, LH-FA-11, LH-FA-17, LH-QA-02 und LH-QA-04 | geprüft, ohne Befund außer F-78 |
| Lösen von Verknüpfungen gegen LH-FA-04, LH-FA-05 und LH-FA-13 | geprüft, ohne Befund |
| Trennung nach Rücknahme gegen Zählung, Veröffentlichungsdatum und Kennungssuche | geprüft, ohne Befund außer F-77 |
| LH-FA-07, LH-FA-09, LH-FA-15, LH-FA-16, LH-QA-01 bis LH-QA-12, LH-RB-01 bis LH-RB-04 auf Wechselwirkungen mit den Änderungen | geprüft, ohne weiteren Befund |
| Decken-Regel in den geänderten Stellen; Zeilenlänge in `spec/lastenheft.md` und `repo.mk` | geprüft, ohne Befund |
| `repo.mk`: Reihenfolge seriell und parallel | geprüft, ohne Befund außer F-79 und F-80 |
| Unveränderte Anforderungen für sich allein, Status von F-1 bis F-45, F-47 bis F-50 und F-52 bis F-55 | nicht erneut geprüft |
| Fehlende oder abweichende Werkzeuge außer Go und d-check; andere Fassungen von GNU Make | nicht geprüft |
| Tatsächliche Schnittstellen, Quoten und Nutzungsbedingungen der sieben Quellen | nicht geprüft |
| Übrige Abschnitte von `spec/specification.md`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft, nicht Gegenstand |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 6 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (4) · Randfall nicht festgelegt (2)
· Begriff nicht eindeutig (2) · Kommentar weicht vom Verhalten ab · Messmethode deckt Anforderung nicht ·
Betreiberentscheidung ohne Warnung

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (2 MEDIUM), nein für den Stand als `Draft`. Alle 18 geprüften
Findings sind erledigt.

F-72 und F-73 entstehen aus Regeln, die der Autor selbst gesetzt hat: aus der Wirkung einer geänderten Frist und aus dem
Umgang mit Werten zurückgezogener Datensätze. Beide betreffen je eine eng begrenzte Stelle in LH-FA-13. Sind sie
behoben, steht nach diesem Lauf nichts mehr gegen `Accepted`; LOW und INFO hindern nicht.

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. Der Auftraggeber entscheidet F-73 (was ein Vorfall zeigt,
dessen einzige Vorfallquelle zurückgezogen hat) und bestätigt die vom Autor gesetzten Regeln, am besten zusammen mit
F-81. Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der Report ersetzt keine
Verifikation.

# Review-Report: a1aaae4, `spec/lastenheft.md` — 2026-12-31

**Review-Art:** Spec-Review des ganzen Dokuments — keine der drei Arten aus Modul 10. Geprüft wurde das Lastenheft gegen
Regelwerk, Vorlage und innere Widerspruchsfreiheit. Kategorien sinngemäß übertragen: HIGH = zwei Zusagen schließen
einander aus oder eine Zusage ist in ihrem Hauptfall nicht erfüllbar; MEDIUM = Verhalten fehlt, ist mehrdeutig oder
nicht prüfbar, mit konkretem Szenario; LOW = geringe Auswirkung, mit Konventions-Anker; INFO = Hinweis.

**Gegenstand:** `spec/lastenheft.md`, Version 0.1.0, Status Draft, 775 Zeilen, Commit a1aaae4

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

- `v7.2.0` · `regelwerk/modul-03-spec.md`, `regelwerk/modul-10-review-harness.md`
- `v7.2.0` · `regelwerk/grundlagen-source-precedence.md`, `regelwerk/grundlagen-referenz-richtung.md`,
  `regelwerk/grundlagen-traceability.md`, `regelwerk/grundlagen-harness-dateien.md` §Template-Schichtung
- `v7.2.0` · `templates/spec/lastenheft.template.md`
- `AGENTS.md` (Hard Rules), `harness/conventions.md`, MR-001
- LH-FA-01 bis LH-FA-17, LH-QA-01 bis LH-QA-13, LH-RB-01 bis LH-RB-04
- Feststehende Entscheidungen des Auftraggebers aus dem Auftrag: Zielbild; lokale Go-CLI mit Weboberfläche ohne
  Anmeldung; Verwaltung der Quellenzugänge; Vorfälle automatisch nur aus strukturierten Quellen; Veröffentlichungsdatum
  ist die früheste Meldung; alle sieben Quellen Pflicht; Umgebung nach `AGENTS.md` §3.1 Variante B
- Slice-Plan und ADRs: keine vorhanden
- Der Report `2026-12-31-f12ec8b-lastenheft.md` wurde erst nach Festlegung der eigenen Findings gelesen.

---

## Findings

Jedes Finding folgt dem **§Output-Schema des Reviewer-Skills** — der
verbindlichen Single Source of Truth. Die Spalten unten sind nur
**gespiegelt** (Bequemlichkeit beim Ausfüllen), nicht neu definiert; bei
Abweichung gilt der Skill bzw. dessen Quelle
`v7.2.0` · `regelwerk/modul-10-review-harness.md` §Ziel-Form: Reviewer-Skill.

| ID | Kategorie | Befund | Quelle | Pfad | Verifizierbar | Klasse |
|---|---|---|---|---|---|---|
| F-1 | HIGH | Liefert ein Abruf nur den dauerhaft fehlerhaften Datensatz (alle anderen unverändert oder nicht mitgeliefert), wurde kein gültiger übernommen: Der Lauf ist fehlgeschlagen und die Quelle wird veraltet. LH-FA-11 verlangt für genau diese Quelle „aktuell“, und das Glossar (Z. 766) nennt den Lauf vollständig durchlaufen. | LH-FA-02, LH-FA-11, LH-QA-02 | `spec/lastenheft.md` · „Es wurde kein gültiger Datensatz übernommen“, Z. 88; dazu Z. 86, 90, 377 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-2 | HIGH | Der Betreiber löscht am Dienstag einen Datensatz, am Mittwoch fällt die SSD aus, eingespielt wird die Sicherung vom Montag. Der Löschvermerk ist mit dem Datenbestand verloren, der Datensatz kehrt zurück; die ausnahmslose Zusage ist im Hauptfall einer Wiederherstellung nicht erfüllbar. | LH-FA-13, LH-QA-05 | `spec/lastenheft.md` · „Gelöschte Inhalte dürfen weder durch erneuten Import“, Z. 418; dazu Z. 435 | nein — kein vorhandener Gate-Lauf | Zusage nicht erfüllbar |
| F-3 | HIGH | Sicherungen sind „jederzeit auf Anforderung“ zugesagt, angeboten werden sie aber nur als Befehl (Z. 531) und nicht in der Oberfläche (Z. 447). Läuft die Weboberfläche, muss dieser zweite Befehl abgelehnt werden (Z. 549). | LH-QA-05, LH-FA-17, LH-FA-14 | `spec/lastenheft.md` · „Sicherungen sind zusätzlich jederzeit auf Anforderung“, Z. 606 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-4 | MEDIUM | Eine quellenübergreifende Zusammenführung erfolgt „nur“ durch den Betreiber, ohne Beschränkung auf Vorfälle. Liefern NVD und CISA KEV dieselbe CVE, wäre der in LH-FA-10 verlangte Ausnutzungsnachweis erst nach Handarbeit sichtbar; offen ist auch, ob die CVE in LH-FA-08 einmal oder zweimal zählt. | LH-FA-04, LH-FA-08, LH-FA-10 | `spec/lastenheft.md` · „Eine quellenübergreifende Zusammenführung erfolgt nur“, Z. 158; dazu Z. 283, 349 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-5 | MEDIUM | Ist die letzte Sicherung beim Start 23 Stunden 55 Minuten alt, wird nicht gesichert, und die Grenze fällt, falls die nächste Sicherung länger als fünf Minuten dauert. Ebenso verletzt sie jeder Rechner, der mit laufendem Programm über Nacht im Standby war; wer nur den einmaligen Abruf nutzt, löst nie eine Sicherung aus. | LH-QA-05, LH-FA-17 | `spec/lastenheft.md` · „letzten abgeschlossenen Sicherung zu keinem Zeitpunkt älter“, Z. 605 | nein — kein vorhandener Gate-Lauf | Zusage nicht erfüllbar |
| F-6 | MEDIUM | Legt der Betreiber aus einer Nachrichtenmeldung einen Vorfall an, gibt es keinen Import und damit keine Regel für den Anfangsstatus. Offen ist auch, woher Organisation, Land, Branche und Ereignisdatum kommen; ohne Eingabe bleiben sie dauerhaft unbekannt. Ein Akzeptanzkriterium fehlt. | LH-FA-03, LH-FA-05 | `spec/lastenheft.md` · „ihr einen neuen Vorfall anlegen“, Z. 123; dazu Z. 193 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-7 | MEDIUM | Ein Vorfall vom 10. März wird mit einer Nachrichtenmeldung vom 1. März verknüpft: Zählt sie als „Quellenmeldung“, wechselt er Filterzeitraum und Statistik, sonst nicht. Wird beim Lösen der letzte Beleg entfernt, wäre der Vorfall nach Z. 199 „zurückgezogen“, obwohl keine Quelle etwas zurückzog. | LH-FA-03, LH-FA-05, LH-FA-06 | `spec/lastenheft.md` · „ist das früheste bekannte Veröffentlichungsdatum seiner nicht“, Z. 237; dazu Z. 135, 199, 744 | nein — kein vorhandener Gate-Lauf | Begriff uneinheitlich verwendet |
| F-8 | MEDIUM | Ein nur von einer Ransomware-Gruppe behaupteter Vorfall hat bereits einen Quellenbeleg, daher lässt das Negativkriterium den Wechsel zu „bestätigt“ zu. Umgekehrt lässt sich eine Bestätigung auf der Website der Organisation nicht belegen, wenn keine der sieben Quellen sie liefert. | LH-FA-05 | `spec/lastenheft.md` · „Given ein Statuswechsel zu bestätigt ohne verknüpften“, Z. 216; dazu Z. 185, 207 | nein — kein vorhandener Gate-Lauf | Kriterium greift nicht |
| F-9 | MEDIUM | Vorfälle enthalten die Organisation nur „soweit verfügbar“. Fehlt sie bei zwei Vorfällen, sind die Namen gleich leer; bei nahen Daten markiert das System sie als mögliche Dubletten, ebenso bei zwei fehlenden Veröffentlichungsdaten ganz ohne Datumsprüfung. | LH-FA-04, LH-FA-03 | `spec/lastenheft.md` · „Die Organisationsnamen sind gleich, nachdem“, Z. 153 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-10 | MEDIUM | Der Betreiber stellt fest, dass zwei markierte Vorfälle verschieden sind. Eine Entscheidung „keine Dublette“ ist nicht vorgesehen, die Markierung bleibt und die Statistik weist beide dauerhaft als mögliche Dubletten aus. Auch das Ende der Kennzeichnung „zur erneuten Bewertung“ und ein Filter für beide Kennzeichnungen fehlen. | LH-FA-04, LH-FA-05, LH-FA-06 | `spec/lastenheft.md` · „Übereinstimmungen müssen als mögliche Dubletten“, Z. 150; dazu Z. 198, 229 | nein — kein vorhandener Gate-Lauf | Zustand ohne Ausgang |
| F-11 | MEDIUM | Der Beginn der Aufbewahrungsfrist ist nicht genannt. Bei einem Jahr ab Veröffentlichung verschwindet ein KEV-Eintrag von 2021 sofort nach dem Import, bei Beginn ab Abruf bleibt er ein Jahr; beide Umsetzungen sind konform. | LH-FA-13, LH-FA-01 | `spec/lastenheft.md` · „Given ein Datensatz am Ende seiner Aufbewahrungsfrist“, Z. 432 | nein — kein vorhandener Gate-Lauf | Bezugspunkt nicht festgelegt |
| F-12 | MEDIUM | „Datensatz“ lässt offen, ob die Quellenmeldung oder der Vorfall gelöscht wird. Läuft die Frist von Quelle A ab und Quelle B belegt den Vorfall weiter, sind Feldwerte, Status und Titel aus A ungeregelt; war A der einzige Beleg, konkurrieren „zurückgezogen“ und „entfernt“. | LH-FA-13, LH-FA-05 | `spec/lastenheft.md` · „Given ein vorhandener Datensatz, when ein Betreiber“, Z. 427; dazu Z. 199 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-13 | MEDIUM | Ein Vorfall ist aus Quelle A (Export gesperrt) und B (freigegeben) zusammengeführt. Offen ist, ob er ganz, nur mit Feldern aus B oder mit dem Datum aus A exportiert wird. Welche Folge eine gesperrte Nutzungsart „Anzeige“ in Suche, Detailansicht und Statistik hat, sagt keine LH-FA. | LH-FA-09, LH-RB-03 | `spec/lastenheft.md` · „Nicht freigegebene Nutzungsarten werden verhindert“, Z. 705; dazu Z. 315 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-14 | MEDIUM | Ablageort, Anzahl und Lebensdauer der Sicherungen sind nicht festgelegt. Tägliche Sicherungen füllen die SSD oder liegen auf derselben Platte wie der Bestand, und zu löschende Inhalte bleiben in alten Sicherungen unbegrenzt lesbar. | LH-QA-05, LH-FA-13 | `spec/lastenheft.md` · „Beim Start der Weboberfläche sichert das Programm“, Z. 603 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-15 | MEDIUM | Für die Wiederherstellung gibt es keinen Fehlerpfad: Bei beschädigter Sicherung oder Abbruch ist offen, ob der vorhandene Bestand erhalten bleibt. Auf einem neuen Rechner fehlt zudem der nicht mitgesicherte Schlüssel; Status der Zugänge und Verhalten aktivierter Quellen sind dann ungeregelt. | LH-FA-17, LH-QA-03, LH-QA-05 | `spec/lastenheft.md` · „Datenbestand sichern und aus einer Sicherung“, Z. 531; dazu Z. 589 | nein — kein vorhandener Gate-Lauf | Fehlerpfad fehlt |
| F-16 | MEDIUM | Zugesagt ist nur, dass Daten einen Neustart überstehen. Startet der Anwender eine neuere Programmversion auf dem alten Bestand oder spielt eine ältere Sicherung ein, wäre auch eine Ablehnung oder ein leerer Bestand konform. | LH-RB-01, LH-FA-17 | `spec/lastenheft.md` · „überstehen das Beenden und Neustarten des Programms“, Z. 678 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-17 | MEDIUM | Die Aktualität manueller Quellen hängt am „Datenstand des letzten Imports“, dessen Ermittlung nicht festgelegt ist. Wird ein sechs Monate alter Export heute importiert, ist die Quelle je nach Lesart (Importzeit, Dateidatum, Inhalt, Eingabe) aktuell oder veraltet. | LH-QA-02, LH-FA-11 | `spec/lastenheft.md` · „Für manuelle Quellen gilt die vom Betreiber eingestellte Frist“, Z. 580 | nein — kein vorhandener Gate-Lauf | Bezugspunkt nicht festgelegt |
| F-18 | MEDIUM | Fällt eine Quelle mit 24-Stunden-Intervall beim nächsten Abruf aus, bleibt sie nach LH-QA-02 bis Stunde 48 „aktuell“. LH-FA-08 verlangt bei nicht erreichbarer Quelle dagegen sofort die Anzeige eingeschränkter Aktualität. | LH-FA-08, LH-QA-02 | `spec/lastenheft.md` · „Given eine nicht erreichbare Quelle, when das Lagebild“, Z. 304 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-19 | MEDIUM | Es fehlt, welcher Ausschnitt je Quelle importiert wird. GDELT erfasst Nachrichten aller Themen; ohne Themenauswahl landen beliebige Meldungen im System. Auch der Zeitraum der Erstbefüllung ist offen, sodass „historische Entwicklungen“ erst ab Installation auswertbar sein können. | LH-RB-02, LH-FA-02, §1 | `spec/lastenheft.md` · „Die initiale Version muss Integrationen für alle sieben“, Z. 686; dazu Z. 13 | nein — kein vorhandener Gate-Lauf | Datenumfang nicht festgelegt |
| F-20 | MEDIUM | Die Referenzlast enthält je 500.000 Schwachstellen und Indikatoren, die Abfragearten nur Vorfälle und Nachrichten. Eine CVE-Suche von 30 Sekunden besteht die Abnahme. „Laufender Import“ hat keine Menge, das Ergebnis des Lasttests ist damit nicht vergleichbar. | LH-QA-01, LH-FA-10, LH-FA-12 | `spec/lastenheft.md` · „ohne externe Live-Abfragen. Abfragearten sind“, Z. 569; dazu Z. 562 | nein — kein vorhandener Gate-Lauf | Messmethode deckt Anforderung nicht |
| F-21 | MEDIUM | Offen ist, ob eine Quelle mit ungeprüftem oder abgelehntem Pflichtzugang aktivierbar ist, denn LH-FA-01 sperrt nur fehlende Zugangsdaten. Ebenso offen ist der Status nach einem Timeout der Prüfung und ob ein abgelehnter optionaler Zugang zum Abruf ohne Zugang führt oder die Quelle stilllegt. | LH-FA-15, LH-FA-01 | `spec/lastenheft.md` · „(nicht hinterlegt, ungeprüft, gültig, abgelehnt)“, Z. 481; dazu Z. 66, 497 | nein — kein vorhandener Gate-Lauf | Zustandsübergänge unvollständig |
| F-22 | MEDIUM | „Fällig“ und „überfällig“ sind nicht definiert. Scheitert ein Abruf mit 24-Stunden-Intervall nach einer Minute, wird je nach Bezug (letzter Versuch oder letzter vollständiger Lauf) sofort oder erst am Folgetag erneut abgerufen; ob es automatische Wiederholungen gibt, bleibt offen. | LH-FA-02, LH-FA-17 | `spec/lastenheft.md` · „einmaliger Abruf aller fälligen“, Z. 530; dazu Z. 79, 81 | nein — kein vorhandener Gate-Lauf | Bezugspunkt nicht festgelegt |
| F-23 | MEDIUM | „Bekannte nicht freigegebene Mehrkosten“ sperren den Abruf, eine automatische Ermittlung ist aber nicht gefordert, und die Quellenkonfiguration kennt nur eine Kostenfreigabe. Es fehlt, wodurch dem System Tarif oder Mehrkosten bekannt werden; der Test hat keine Eingangsgröße. | LH-QA-08, LH-FA-01 | `spec/lastenheft.md` · „Tarif bleibt der Abruf bis zur ausdrücklichen“, Z. 632 | nein — kein vorhandener Gate-Lauf | Kriterium nicht messbar |
| F-24 | MEDIUM | Nennt eine Quelle „Healthcare“ und die andere „Gesundheitswesen“, findet der Branchenfilter nur eine Hälfte und die Statistik zeigt zwei Gruppen. Einheitliche Werte für Land, Branche und Angriffstyp sind nicht verlangt, nur „einheitlich recherchierbare“ Felder; der Umgang mit nicht zuordenbaren Werten fehlt. | LH-FA-03, LH-FA-06, LH-FA-08 | `spec/lastenheft.md` · „entsteht ein Vorfall, dessen gelieferte Felder einheitlich“, Z. 133 | nein — kein vorhandener Gate-Lauf | Kriterium nicht messbar |
| F-25 | MEDIUM | Datenklasse und Anfangsstatus folgen aus der Quelle, das Lastenheft ordnet sie den sieben Quellen aber nicht zu, sondern verweist auf eine spätere Quellenmatrix. Ob EuRepoC-Vorfälle als berichtet oder unbekannt starten, entscheidet so der Implementer; unklar ist auch, ob jede Quelle alle drei Abrufarten bieten muss. | LH-RB-02, LH-FA-01, LH-FA-03, LH-FA-05 | `spec/lastenheft.md` · „Quellenmatrix mit Datenklasse, Abrufart“, Z. 694; dazu Z. 45, 120, 193 | nein — kein vorhandener Gate-Lauf | Verbindlichkeit unklar |
| F-26 | MEDIUM | Der Schutz der Zugangsdaten umfasst Speicherung, Anzeige und Ausgabe, nicht die Übertragung. Leitet ein Anbieter auf eine unverschlüsselte Adresse um, darf das System den API-Schlüssel im Klartext senden, ohne eine Anforderung zu verletzen. | LH-QA-03, LH-QA-12 | `spec/lastenheft.md` · „Zugangsdaten der Quellen erscheinen weder“, Z. 588; dazu Z. 661 | nein — kein vorhandener Gate-Lauf | Schutzeigenschaft unvollständig |
| F-27 | LOW | LH-FA-08 blendet zurückgezogene Vorfälle standardmäßig aus, LH-FA-06 nennt für die Recherche keinen Standard. Lagebild und Trefferliste zeigen für denselben Zeitraum dann verschiedene Zahlen. | LH-FA-06, LH-FA-08 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Verifizierungsstatus und Kennzeichnung als zurückgezogen“, Z. 229 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-28 | LOW | Eine zurückgezogene Schwachstelle wird „nicht mehr als aktuell gültig“ angezeigt, LH-FA-10 kennt aber weder Gültigkeit noch Filter dafür. Für zurückgezogene Nachrichtenmeldungen fehlt jede Aussage, obwohl LH-FA-13 alle Datenklassen nennt. | LH-FA-10, LH-FA-13, LH-FA-16 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Given eine zurückgezogene Schwachstelle“, Z. 430 | nein — kein vorhandener Gate-Lauf | Zustand verwendet, aber nicht definiert |
| F-29 | LOW | Nach dem ersten Start ist das System „ohne weitere Einrichtung nutzbar“, die Zeitzone stellt aber der Betreiber ein; ein Ausgangswert fehlt. Ebenso fehlt, wie ein nur auf den Monat genaues Ereignisdatum gefiltert wird. | LH-FA-06, LH-FA-17, LH-RB-04 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Kalendertage beziehen sich auf die vom Betreiber“, Z. 239; dazu Z. 546, 717 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-30 | LOW | Dass jede Fehlermeldung Ursache und Abhilfe nennt, steht nur in der Messmethode, nicht in der Anforderung. Die Sprache der Kommandozeile ist nicht festgelegt, weil LH-QA-07 nur die Funktionen nach LH-FA-14 erfasst. | LH-QA-07, LH-FA-17 · `v7.2.0` · `templates/spec/lastenheft.template.md` §4 | `spec/lastenheft.md` · „CSS-Pixeln; Prüfung auf erreichbare Bedienelemente“, Z. 626 | nein — kein vorhandener Gate-Lauf | Messmethode deckt Anforderung nicht |
| F-31 | LOW | Der Satz zur nichtkommerziellen Nutzung nennt weder Adressat noch Wirkung, der Satz zu den Pflichten des Softwareanbieters keine Vorgabe an das System. Der Nachweis deckt beide nicht ab. | LH-RB-03 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Regeln gegen typische Fehlannahmen | `spec/lastenheft.md` · „Beschränkung auf nichtkommerzielle Nutzung“, Z. 709 | nein — kein vorhandener Gate-Lauf | Aussage ohne prüfbaren Gehalt |
| F-32 | LOW | „Nicht rückrechenbar“ ist kein prüfbares Merkmal: Ein einfacher Hash über einen Organisationsnamen lässt sich durch Ausprobieren auflösen und gälte dennoch als konform. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium | `spec/lastenheft.md` · „rückrechenbarer Form aufbewahrt“, Z. 421 | nein — kein vorhandener Gate-Lauf | Kriterium nicht messbar |
| F-33 | LOW | Der Nachweis läuft auf einem „sauberen Linux-System“ ohne Prozessorarchitektur und Mindeststand. Ein Programm, das nur auf einer aktuellen x86-64-Distribution startet, besteht; ob ARM geschuldet ist, bleibt strittig. | LH-RB-01 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Start der ausführbaren Datei auf einem sauberen“, Z. 679 | nein — kein vorhandener Gate-Lauf | Kriterium nicht messbar |
| F-34 | LOW | Die Schlüssel für Sortier-Gleichstände stehen in vier Anforderungen. Das sind technische Festlegungen, die ab `Accepted` nur per Change Request änderbar wären. | LH-FA-06, LH-FA-10, LH-FA-12, LH-FA-16 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Spezifikation | `spec/lastenheft.md` · „Gleichstände werden stabil nach Vorfall-ID“, Z. 242; dazu Z. 343, 391, 508 | nein — kein vorhandener Gate-Lauf | Technische Festlegung im Lastenheft |
| F-35 | LOW | In §3 und §7 fehlen die Regelwerk-Zeiger der Vorlage („Regeln dieser Sektion“). Sie stehen dort im Rumpf und nicht in einem Kommentar und gehören damit zum fertigen Dokument; ohne sie fehlt in §7 der Hinweis, dass ab `Accepted` jede Änderung einen Change Request braucht. | `v7.2.0` · `regelwerk/grundlagen-harness-dateien.md` §Template-Schichtung | `spec/lastenheft.md` · „## 7. Historie“, Z. 771; dazu Z. 39 | nein — kein vorhandener Gate-Lauf | Abweichung von der Vorlagenform |
| F-36 | INFO | Zu mehreren Zahlen steht keine Herkunft: Referenzlast und fünf gleichzeitige Suchen bei einem Einzelplatz, 30 Tage Dublettenabstand, vier Stunden Wiederherstellung, zehn Sekunden bis zum Programmende. Sie sind prüfbar, werden mit `Accepted` aber verbindlich. | LH-QA-01, LH-QA-05, LH-FA-04, LH-FA-17 | `spec/lastenheft.md` · „Bedrohungsindikatoren, fünf gleichzeitig laufende“, Z. 563; dazu Z. 155, 547, 607 | nein — kein vorhandener Gate-Lauf | Zahl ohne Grundlage |
| F-37 | INFO | LH-QA-13 beschreibt den Entwicklungsprozess, nicht das Produkt; die technische Ausgestaltung steht bereits in `SPEC-008` und `SPEC-009`. Die Anforderung ist zulässig, macht das Verhalten des Prüflaufs aber abnahmebindend. | LH-QA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Ziel-Form: Spezifikation | `spec/lastenheft.md` · „Build und Prüfungen laufen nur in einer Umgebung“, Z. 667 | nein — kein vorhandener Gate-Lauf | Technische Festlegung im Lastenheft |
| F-38 | INFO | Ohne Anmeldung kann auf einem Rechner mit mehreren Betriebssystemkonten jedes lokale Konto die laufende Oberfläche lesen und bedienen. Das folgt aus der getroffenen Entscheidung; als bewusst getragene Grenze steht es nicht im Text. | LH-QA-11, §1 | `spec/lastenheft.md` · „ausschließlich von dem Rechner aus erreichbar“, Z. 651 | nein — kein vorhandener Gate-Lauf | Grenze nicht benannt |

### Vorschläge und Entscheidungsbedarf

Der Auftrag verlangt je Finding einen Vorschlag. Er steht getrennt vom Befund, weil Skill und Vorlage dort keinen
Lösungsvorschlag zulassen. „Ja“ heißt: Der Auftraggeber entscheidet; der Vorschlag ist dann eine Empfehlung.

| ID | Entscheidung nötig | Vorschlag |
|---|---|---|
| F-1 | nein | Laufergebnis und Vollständigkeit trennen: Vollständig durchlaufen ist jeder Lauf, dessen Antwort lesbar war und dessen Datensätze alle verarbeitet wurden, auch wenn alle fehlerhaft waren. Unveränderte gültige Datensätze zählen als verarbeitet und gültig. Kriterium „nur ein fehlerhafter Datensatz“ ergänzen, Glossar angleichen. |
| F-2 | ja | Löschvermerke zusätzlich außerhalb des Datenbestands und seiner Sicherungen führen und bei der Wiederherstellung anwenden. Alternativ die Zusage auf Fälle begrenzen, in denen die Löschvermerke noch vorliegen, und den Betreiber bei der Wiederherstellung auf die Lücke hinweisen. |
| F-3 | ja | Sicherung auch in der Oberfläche anbieten (LH-FA-14 und LH-FA-17 ergänzen); die Wiederherstellung bleibt der Kommandozeile vorbehalten. Alternativ „jederzeit“ streichen. |
| F-4 | nein | Die Betreiberentscheidung ausdrücklich auf Vorfälle beschränken. Schwachstellen mit gleicher Kennung führt das System automatisch zusammen, erhält alle Belege und zählt sie einmal; Zählweise bei Aliassen festlegen. |
| F-5 | nein | Beim Start sichern, wenn die letzte Sicherung die Grenze vor Abschluss der nächsten überschreiten würde; Zeiten im Ruhezustand ausnehmen und die Sicherung nach dem Aufwachen sofort nachholen; dieselbe Regel für den einmaligen Abruf vorsehen. |
| F-6 | ja | Betreiber erfasst die Felder beim Anlegen und wählt den Anfangsstatus mit Begründung; Vorgabe ist unbekannt. Titel, Link und Veröffentlichungsdatum kommen aus der Meldung. Happy Path und Negative ergänzen. |
| F-7 | ja | Verknüpfte Nachrichtenmeldungen zählen als Quellenmeldung und damit für das früheste Datum; so entspricht es der Entscheidung „früheste Meldung“ am ehesten. Das Lösen des letzten Belegs wird abgelehnt oder führt zu einer eigenen Entscheidung, nicht zu „zurückgezogen“. |
| F-8 | ja | Der Betreiber benennt beim Wechsel zu „bestätigt“ den Beleg, der die Bestätigung enthält; Belege, die nur die Behauptung wiedergeben, genügen nicht. Zu entscheiden ist, ob er einen Beleg als Link mit Titel, Herausgeber und Datum von Hand erfassen darf (empfohlen). |
| F-9 | nein | Fehlende oder nach der Bereinigung leere Organisationsnamen gelten nie als gleich. Boundary dafür und für zwei fehlende Veröffentlichungsdaten ergänzen. |
| F-10 | ja | Entscheidung „keine Dublette“ und „Bewertung abgeschlossen“ vorsehen, beide protokolliert und umkehrbar; beide Kennzeichnungen in LH-FA-06 filterbar machen. |
| F-11 | ja | Frist beginnt mit der letzten Übernahme oder Änderung aus der Quelle. Alternativ ab Veröffentlichung, dann mit Regel für fehlendes Datum. |
| F-12 | ja | Fristen wirken auf die Quellenmeldung: Ihre Werte entfallen, der Vorfall bleibt mit den übrigen Belegen und wird zur erneuten Bewertung gekennzeichnet. Entfällt der letzte Beleg durch Löschung oder Frist, wird der Vorfall entfernt, nicht zurückgezogen. Die Löschung durch den Betreiber nennt ihr Ziel. |
| F-13 | ja | Nutzungsarten wirken je Quellenmeldung: Gesperrte Beiträge fehlen in der jeweiligen Ausgabe, der Vorfall erscheint mit den übrigen, und die Einschränkung wird angezeigt. Folge für eine gesperrte Anzeige und je ein Kriterium für zusammengeführte Vorfälle ergänzen. |
| F-14 | ja | Ablageort einstellbar; eine einstellbare Zahl von Sicherungen bleibt erhalten, ältere werden erst nach einer erfolgreichen neuen gelöscht. Höchstdauer festlegen, nach der gelöschte Inhalte auch aus Sicherungen verschwunden sind. |
| F-15 | nein | Negative ergänzen: Eine beschädigte Sicherung oder ein Abbruch lässt den vorhandenen Bestand unverändert. Ohne Schlüssel wird der Bestand wiederhergestellt, betroffene Zugänge gelten als nicht hinterlegt, und Quellen mit Pflichtzugang werden deaktiviert. |
| F-16 | ja | Zusagen, dass eine neuere Version Bestände und Sicherungen älterer Versionen übernimmt, vorher sichert und bei Fehlern den alten Stand erhält. Eine ältere Version lehnt neuere Bestände ohne Änderung ab. |
| F-17 | nein | Datenstand ist das in der Datei enthaltene Standdatum; fehlt es, gibt der Betreiber es beim Import an; ohne Angabe ist die Aktualität unbekannt. |
| F-18 | nein | Im Lagebild Abrufstatus und Aktualität getrennt nennen: Bei fehlgeschlagenem letztem Abruf erscheinen Hinweis und Datenstand der Quelle, auch wenn sie noch als aktuell gilt. |
| F-19 | ja | Je Quelle fachlichen Ausschnitt und Zeitraum der Erstbefüllung festlegen, bei GDELT eine einstellbare Themenauswahl. Danach die Mengen der Referenzlast prüfen. |
| F-20 | ja | Abfragen über Schwachstellen und Indikatoren mit demselben Ziel aufnehmen oder bewusst ausnehmen. Den laufenden Import mit einer Datensatzmenge beschreiben. |
| F-21 | nein | Aktivierung mit ungeprüftem Zugang zulassen, mit abgelehntem sperren. Eine Prüfung ohne Antwort des Anbieters lässt den Status unverändert und zeigt den Fehler. Ein abgelehnter optionaler Zugang stoppt die Abrufe, bis der Betreiber ihn ersetzt oder entfernt. |
| F-22 | nein | Fällig ist eine Quelle, wenn seit dem Beginn des letzten Versuchs das Intervall abgelaufen ist oder noch keiner stattfand. Automatische Wiederholungen vor Ablauf des Intervalls ausschließen oder ausdrücklich zulassen. |
| F-23 | nein | Kostenangabe je Quelle als Eingabe des Betreibers aufnehmen: kostenfrei, kostenpflichtig oder unbekannt, dazu die Freigabe. Abruf nur bei kostenfrei oder mit Freigabe. |
| F-24 | nein | Verlangen, dass Länder, Branchen und Angriffstypen auf gemeinsame Wertelisten abgebildet werden, der Originalwert erhalten bleibt und nicht zuordenbare Werte als solche erscheinen. Die Listen gehören in die Spezifikation. |
| F-25 | ja | Kurze Tabelle in LH-RB-02 mit Datenklasse, Abrufart und Anfangsstatus je Quelle. Naheliegend: Ransomware.live und EuRepoC Vorfälle, GDELT Nachrichten, CISA KEV, NVD und OSV Schwachstellen, ThreatFox Indikatoren; Ransomware.live startet als behauptet, für EuRepoC ist zu entscheiden. |
| F-26 | nein | In LH-QA-03 ergänzen: Zugangsdaten werden nur verschlüsselt und nur an das freigegebene Quellenziel übertragen, auch bei Weiterleitungen. Messmethode um einen Test mit unverschlüsselter Weiterleitung erweitern. |
| F-27 | nein | Denselben Standard wie in LH-FA-08 festlegen: ausgeblendet und zuschaltbar. |
| F-28 | nein | Kennzeichnung „zurückgezogen“ für alle Datenklassen definieren, in den Detailansichten zeigen und in LH-FA-10 und LH-FA-16 filterbar machen. |
| F-29 | nein | Ausgangswert ist die Zeitzone des Rechners. Ein ungenaues Datum trifft einen Zeitraum, wenn es sich mit ihm überschneidet, und wird ungenau angezeigt. |
| F-30 | nein | Die Aussage zu Ursache und Abhilfe in die Anforderung verschieben und die Kommandozeile in LH-QA-07 einbeziehen. |
| F-31 | nein | Beide Sätze streichen oder als prüfbare Vorgabe fassen, etwa: Das System sperrt keine Nutzung allein wegen kommerziellen Zwecks. |
| F-32 | nein | Prüfbar fassen: Aus Datenbestand und Löschvermerk allein lässt sich die Quellenidentität auch durch Ausprobieren bekannter Werte nicht bestimmen. Das Verfahren steht in der Spezifikation. |
| F-33 | ja | Architektur und Prüfumgebung nennen, zum Beispiel x86-64 und eine benannte Distribution. |
| F-34 | nein | Im Lastenheft nur eine eindeutige, wiederholbare Reihenfolge verlangen; die Schlüssel in die Spezifikation verschieben. |
| F-35 | nein | Die Zeiger auf das Regelwerk in §3 und §7 aus der Vorlage übernehmen. |
| F-36 | ja | Zahlen bestätigen oder ändern; keine Begründung im Lastenheft nötig. |
| F-37 | nein | Keine Aktion nötig. Bei Bedarf auf den ersten Satz kürzen, der Rest steht in der Spezifikation. |
| F-38 | nein | Keine Aktion nötig. Ein Satz in §1 würde die Grenze sichtbar machen. |

### Abgleich mit dem Report zu f12ec8b

Geprüft am Text von a1aaae4, nicht an der Einschätzung des früheren Reports. Die Kennungen in der ersten Spalte sind die
des früheren Reports.

| Früheres Finding | Stand im jetzigen Text |
|---|---|
| F-1 Anmeldung und Rollen | erledigt: Z. 24, 729 |
| F-2 Bildung und Einstufung von Vorfällen | erledigt für den Import (Z. 120–123, 190–195); offen für Vorfälle aus Nachrichtenmeldungen, siehe F-6 |
| F-3 Veröffentlichungsdatum je Vorfall | erledigt: Z. 237, 249; offen bleibt, ob verknüpfte Nachrichten zählen, siehe F-7 |
| F-4 Dauerhaft fehlerhafter Datensatz | nicht vollständig erledigt, siehe F-1 |
| F-5 Zurückgezogen und unbekannt | erledigt: Z. 199, 302 |
| F-6 Löschung ohne Kriterium | Kriterien vorhanden (Z. 427, 435, 437); die Zusage bei Wiederherstellung ist nicht erfüllbar, siehe F-2 |
| F-7 Recherche für alle Datenklassen | erledigt: Z. 340, 390, 505 |
| F-8 Freigaben und Fristen in der Quellenverwaltung | erledigt: Z. 44–48, 703; Wirkung bei zusammengeführten Vorfällen offen, siehe F-13 |
| F-9 Manueller Abruf bei deaktivierter Quelle | erledigt: Z. 50, 69 |
| F-10 Kriterium für mögliche Dubletten | erledigt bei vorhandener Organisation (Z. 150–156); offen bei fehlender, siehe F-9 |
| F-11 Freitext, Zeitzone, letzte Tage | erledigt: Z. 232–240; Ausgangswert der Zeitzone offen, siehe F-29 |
| F-12 Widersprüchliche Länder in der Statistik | erledigt: Z. 287–289, 300 |
| F-13 Referenzlast und p95 | erledigt: Z. 562, 568–573; neue Lücke bei Schwachstellen und Indikatoren, siehe F-20 |
| F-14 Speicherung und Anzeige von Zugangsdaten | erledigt: Z. 588–591; Übertragung und fehlender Schlüssel offen, siehe F-26 und F-15 |
| F-15 Verbindlichkeit der sieben Quellen | erledigt: Z. 686 |
| F-16 Nachweis zu Leak-Inhalten | erledigt: Z. 706, 711 |
| F-17 Vorschläge neben dem Dokumentstatus | erledigt: Formulierungen entfernt |
| F-18 Standardabrufintervall | erledigt: steht als `SPEC-007` in der Spezifikation |
| F-19 Mehrere Szenarien in einem Pfad | erledigt: Z. 39, je Szenario ein Punkt; LH-QA-03 in LH-QA-03, LH-QA-11 und LH-QA-12 geteilt |
| F-20 Aussagen ohne prüfbaren Gehalt | nicht vollständig erledigt: Satz zur nichtkommerziellen Nutzung steht in Z. 708, siehe F-31 |
| F-21 Uneinheitliche Begriffe | erledigt für die genannten Begriffe: Z. 742–761; „vollständig durchlaufen“ weicht neu ab, siehe F-1 |
| F-22 360 gegen 320 CSS-Pixel | erledigt: Z. 623 |
| F-23 Datenverlust über 24 Stunden | nicht vollständig erledigt: Die neue Regel hat eigene Lücken, siehe F-5 |
| F-24 Trennlinien | erledigt |
| F-25 Verfügbarkeit | erledigt: Z. 731 |
| F-26 Präfix und Versions-Bump | erledigt: `harness/conventions.md`, MR-000 |
| F-27 Muster für Anforderungs-IDs | erledigt: `.d-check.yml`, `ids` |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Aufbau: sieben Vorlagen-Abschnitte in Reihenfolge, keine Platzhalter oder Kommentare | geprüft, ohne Befund |
| IDs: Schema, Eindeutigkeit, lückenlose Zählung, alle Querverweise auf vorhandene IDs | geprüft, ohne Befund |
| Je LH-FA Happy Path, Boundary, Negative und Out-of-Scope | geprüft, ohne Befund |
| Je LH-QA Messmethode, je LH-RB Art und Nachweis (Vorhandensein) | geprüft, ohne Befund |
| Decken-Regel: kein Verweis auf ADR, Slice, Spezifikation oder Architektur | geprüft, ohne Befund |
| Feststehende Entscheidungen: Zielbild, lokale CLI, keine Anmeldung, sieben Quellen, Quellenzugänge | geprüft, ohne Befund |
| §2 Stakeholder, §5 globale Out-of-Scope-Punkte | geprüft, ohne Befund |
| LH-FA-07, LH-QA-04, LH-QA-06, LH-QA-09, LH-QA-10 | geprüft, ohne Befund |
| Zeilenlänge des Fließtexts (höchstens 120 Zeichen) | geprüft, ohne Befund |
| `spec/specification.md`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft, nicht Gegenstand; aus der Spezifikation nur `SPEC-007` bis `SPEC-009` gelesen |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 3 |
| MEDIUM | 23 |
| LOW | 9 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (7) · Randfall nicht festgelegt (5)
· Kriterium nicht messbar (4) · Bezugspunkt nicht festgelegt (3) · Zusage nicht erfüllbar (2) · Messmethode deckt
Anforderung nicht (2) · Technische Festlegung im Lastenheft (2) · Begriff uneinheitlich verwendet · Kriterium greift
nicht · Zustand ohne Ausgang · Fehlerpfad fehlt · Datenumfang nicht festgelegt · Zustandsübergänge unvollständig ·
Verbindlichkeit unklar · Schutzeigenschaft unvollständig · Zustand verwendet, aber nicht definiert · Aussage ohne
prüfbaren Gehalt · Abweichung von der Vorlagenform · Zahl ohne Grundlage · Grenze nicht benannt

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (3 HIGH, 23 MEDIUM). Für den Stand als `Draft` nein: Vor
`Accepted` ist das Lastenheft frei änderbar (`v7.2.0` · `regelwerk/grundlagen-source-precedence.md`
§Spec-Stratifizierung).

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. Eine Entscheidung des Auftraggebers brauchen F-2, F-3,
F-6, F-7, F-8, F-10, F-11, F-12, F-13, F-14, F-16, F-19, F-20, F-25, F-33 und F-36; alle übrigen lassen sich ohne sie
beheben. Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der Report ersetzt keine
Verifikation.

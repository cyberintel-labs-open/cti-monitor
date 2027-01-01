# Review-Report: Nachprüfung zu 84599e4, Korrekturen zu F-85 und F-91 bis F-99 — 2027-01-01

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob der Commit die
Findings F-91 bis F-99 und den Rest von F-85 erledigt und ob er neue Widersprüche, Lücken oder nicht prüfbare Kriterien
erzeugt. Kategorien: HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht
erfüllbar; MEDIUM = führt bei Umsetzung oder Abnahme zu falschem oder strittigem Ergebnis, mit realistischem Ablauf;
LOW = geringe Auswirkung oder seltene Verkettung, mit Konventions-Anker; INFO = Hinweis.

**Gegenstand:** `git diff 01ba761 84599e4 -- spec`. `spec/lastenheft.md` wurde vollständig gelesen; alle Zeilenangaben
gelten für 84599e4.

| Datei | SHA-256 des geprüften Stands |
|---|---|
| `spec/lastenheft.md` | `34d8b882e2340a8e319044764f9a1275469da60be7e0d93a2cca4ceb42872978` |

**Skill:** `.harness/skills/reviewer.md` @ 84599e4 (Platzhalter für repo-spezifische HIGH-Regeln nicht ausgefüllt)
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
- `v7.2.0` · `templates/docs/reviews/review-report.template.md`
- `AGENTS.md` (Hard Rules)
- Vorgängerreport `2027-01-01-01ba761-lastenheft-nachpruefung.md` (Wortlaut von F-91 bis F-99, Status von F-85)
- Entscheidungen des Auftraggebers laut Prüfauftrag; als Entscheidung nicht Gegenstand von Findings, Widersprüche des
  Textes dazu schon. Drei vom Autor selbst gesetzte Regeln wurden voll geprüft
- Berührte IDs: LH-FA-02, LH-FA-06, LH-FA-13, LH-FA-17; gelesen wurden alle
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
| F-100 | LOW | Verschwindet ein Vorfall, weil der Betreiber seinen einzigen Quellendatensatz statt des ganzen Vorfalls löscht, entsteht kein Vermerk mit der Vorfall-ID. Ist er in der Sicherung noch zusammengeführt, wird er nicht herausgelöst; seine Handbelege und Betreiberangaben stehen danach beim anderen Vorfall. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Löscht der Betreiber einen ganzen Vorfall, entsteht“, Z. 609; dazu Z. 594–596, 617–620 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-101 | LOW | Ein nach der Zusammenführung erfasster Handbeleg, den der Betreiber beim Trennen dem später gelöschten Vorfall zugeordnet hatte, kehrt beim verbleibenden Vorfall zurück. Der Text legt das fest, nennt dem Betreiber aber nicht, dass ein gelöschter Beleg wieder da ist; die Kennzeichnung zur erneuten Bewertung sagt den Grund nicht. | LH-FA-13, LH-FA-04 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „nach der Zusammenführung hinzugekommene Belege bleiben beim verbleibenden Vorfall“, Z. 619; dazu Z. 233–234, 589–590, 634–635, 670–671 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-102 | LOW | Entsteht eine Sicherung während einer Freigabesperre und wird sie anderswo eingespielt, nennt das System nur ihren eigenen Zeitpunkt und weist auf „spätere“ Löschungen hin. Die Lücke aus der ersten, noch nicht freigegebenen Wiederherstellung liegt davor und wird nicht mehr genannt. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „den Zeitpunkt der Sicherung und den Hinweis, dass spätere Löschungen“, Z. 634; dazu Z. 678–680 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-103 | LOW | Vermerke zu Vorfällen wirken allein über die Vorfall-ID. Ob „nicht neu vergeben“ auch IDs umfasst, die nur der ersetzte Datenbestand oder eine andere Sicherung kennt, steht nicht ausdrücklich da; wer es nur auf den aktuellen Bestand bezieht, löscht beim nächsten Einspielen einen fremden Vorfall. Kein Kriterium prüft das. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Vorfall-IDs werden nicht neu vergeben“, Z. 611; dazu Z. 615–617 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-104 | INFO | Wonach der „früheste“ Beleg bestimmt wird (Veröffentlichung oder Erfassung), was bei fehlendem Datum gilt und ob ein zurückgezogener Beleg zählt, steht nicht da. Alle Titel bleiben an ihren Belegen sichtbar; eine Festlegung in der Spezifikation genügt. | LH-FA-13 | `spec/lastenheft.md` · „gilt der Titel seines frühesten Belegs“, Z. 579 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |
| F-105 | INFO | Zwischen Anzeige und Aufheben können weitere Datensätze ablaufen, etwa wenn die Seite über das Wochenende offen bleibt. Bestätigt werden „diese Angaben“; entfernt wird dann mehr, als genannt war. | LH-FA-13 | `spec/lastenheft.md` · „Mit dem Aufheben bestätigt der Betreiber diese Angaben“, Z. 641; dazu Z. 632–633 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-106 | INFO | Die Zusage zum Alter der Sicherung knüpft mit „Danach“ an die Zeit vor dem ersten Abruf an. Während der Freigabesperre gibt es keinen Abruf; ob die 24 Stunden dann gelten, ist Auslegung. Derselbe Fall bestand schon ohne aktivierte Quelle. | LH-QA-05, LH-FA-13 | `spec/lastenheft.md` · „Danach ist dieser Datenstand bei laufender Weboberfläche“, Z. 911; dazu Z. 909 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |

### Abläufe zu den LOW-Findings

**F-100.** A (EuRepoC) und B (Ransomware.live, mit Organisation und Handbeleg des Betreibers) sind irrtümlich
zusammengeführt; am Montag entsteht die Sicherung. Am Dienstag trennt der Betreiber beide und löscht die einzige
Quellenmeldung von B. B entfällt nach Z. 594–596 samt Handbeleg. Am Mittwoch spielt er die Sicherung ein. Der Vermerk
entfernt die Quellenmeldung, B hat aber keinen Vermerk; Organisation und Handbeleg von B stehen bei A. LOW statt
MEDIUM, weil der Text das Ergebnis eindeutig festlegt, A nach Z. 593 zur erneuten Bewertung gekennzeichnet wird und der
in F-93 beschriebene Weg über das Löschen des Vorfalls geregelt ist.

**F-101.** A und B sind zusammengeführt. Der Betreiber erfasst einen Handbeleg, danach entsteht die Sicherung. Er
trennt beide, ordnet den Beleg B zu und löscht B. Beim Einspielen bleibt der Beleg nach Z. 619 bei A. Der Hinweis in
Z. 634–635 greift nicht, denn der Vermerk zu B wurde übernommen. Ein Prüfer, der Z. 670–671 („samt seinen Angaben“)
auf den Stand bei der Löschung bezieht, erwartet den Beleg nicht; die Beschreibung entscheidet den Fall gegen ihn.
Belege lassen sich auch sonst ohne Vermerk entfernen und kehren mit einer Sicherung zurück. Deshalb LOW.

**F-102.** Sicherung am Montag, Löschung am Dienstag, Ausfall des Datenträgers am Mittwoch. Am Donnerstag wird die
Sicherung auf einem Leihgerät eingespielt, die Sperre bleibt bestehen; dort entsteht eine neue Sicherung. Am Freitag
wird diese auf dem endgültigen Rechner eingespielt. Genannt wird Donnerstag als Zeitpunkt. Die fehlende Löschung vom
Dienstag liegt davor, der gelöschte Datensatz ist vorhanden. LOW, weil zwei Wiederherstellungen ohne Freigabe
dazwischen nötig sind und der richtige Hinweis auf dem Leihgerät sichtbar war.

**F-103.** Sicherung S1 enthält Vorfälle bis ID 100. Am Dienstag entsteht Vorfall X mit ID 101, danach Sicherung S2.
Der Betreiber spielt versehentlich S1 ein. Während der Sperre legt er aus einer Nachrichtenmeldung einen Vorfall an;
ein einfacher Zähler vergibt wieder 101. Er löscht ihn und spielt S2 ein. Der Vermerk 101 aus dem ersetzten Bestand
entfernt X, ohne Hinweis. LOW, weil der Satz wörtlich genommen die erneute Vergabe verbietet; die Umsetzung verstieße
gegen ihn.

### Status der geprüften Findings

„Erledigt“ heißt: Der Text regelt den im Befund beschriebenen Fall. Folgelücken sind eigene Findings.

| ID | Status | Beleg in 84599e4 |
|---|---|---|
| F-85 | erledigt | Z. 600, 622–624, 698–699: Die Sperre gegen Wiederaufnahme gilt nur bei anwendbarem Vermerk; Beschreibung und Kriterium stimmen überein |
| F-91 | erledigt | Z. 626–633, 662–666: Die Sperre besteht nach jeder Wiederherstellung, der Vergleich mit der zuletzt eingestellten Frist ist entfallen. Alle drei Wege des Befunds sind geregelt, das erneute Einspielen steht im Kriterium |
| F-92 | erledigt | Z. 627, 667–668: Während der Sperre läuft nichts ab; eigenes Kriterium |
| F-93 | erledigt | Z. 617–620, 669–674: Herauslösen nach LH-FA-04, nur der gelöschte Vorfall entfällt; auch der umgekehrte Fall hat ein Kriterium. Folgelücken F-100, F-101 |
| F-94 | erledigt | Z. 627, 632–633: Auch bei gleicher oder längerer Frist bleibt der Datensatz bis zur Freigabe und wird mitgezählt |
| F-95 | erledigt | wie F-85 |
| F-96 | erledigt | Z. 578–579: Ohne anderen Titel gilt der eines Belegs. Der übernommene Titel ist ein Wert der Meldung und entfällt mit ihr nach Z. 592. Rest: F-104 |
| F-97 | erledigt | Z. 629–633: Die Zahl bezieht sich auf die eingestellte Frist, auch nach einer Änderung während der Sperre; das Aufheben ist die Bestätigung |
| F-98 | erledigt | Z. 622–624: Die Rückkehr ist auf Vermerke beschränkt, die nur im ersetzten Bestand standen oder nicht anwendbar sind |
| F-99 | erledigt | Z. 356–357: Kennzeichnung vorhanden, Z. 577 verweist darauf |

### Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Einspielen auf neuem Rechner, mit und ohne Schlüssel, mit zuvor angelegtem leerem Bestand | eindeutig; Sperre, Zeitpunkt, nicht anwendbare Vermerke |
| Dieselbe Sicherung zweimal einspielen, dazwischen Frist geändert, Datensatz gelöscht oder Quelle deaktiviert | eindeutig; Frist und Quelle wieder wie in der Sicherung, die Löschung bleibt, Sperre besteht erneut |
| Ältere, dann neuere Sicherung einspielen | eindeutig, wenn IDs nie neu vergeben werden; F-103 |
| Sicherung während der Sperre, auf demselben Rechner wieder eingespielt | eindeutig; Löschungen des Betreibers aus dem ersetzten Bestand bleiben wirksam |
| Sicherung während der Sperre, auf anderem Rechner eingespielt | F-102 |
| Automatische Sicherung während der Sperre | F-106 |
| Fristablauf während der Sperre, dann Frist verlängert, unverändert oder aufgehoben | eindeutig; Anzeige bei lange offener Seite F-105 |
| Fristablauf während der Sperre, Neustart, Kommandozeile | eindeutig; kein Ablauf, Abruf abgelehnt |
| Kürzere Frist während der Sperre eingestellt | eindeutig; Zahl vor dem Aufheben statt gesonderter Bestätigung, Z. 629 geht Z. 586–588 als Sonderregel vor |
| Zwei Vorfälle zusammengeführt, A oder B gelöscht | eindeutig; auch wenn die zusammengeführte ID die des gelöschten ist |
| Drei zusammengeführt (A mit B, dann C), einer gelöscht | eindeutig; die zwei übrigen bleiben zusammengeführt und werden gekennzeichnet |
| Drei zusammengeführt, zwei einzeln gelöscht | eindeutig; der dritte bleibt |
| Drei zusammengeführt, alle einzeln gelöscht | eindeutig; es gibt keinen verbleibenden, alles außer Nachrichtenmeldungen entfällt |
| B nach der Trennung mit C zusammengeführt und gelöscht | eindeutig; der Vermerk nennt B und C, A bleibt |
| B mit verknüpfter Nachrichtenmeldung von vor der Zusammenführung | eindeutig; die Meldung bleibt ohne Verknüpfung |
| Vorfall durch Löschen seines einzigen Datensatzes entfallen | F-100 |
| Titelquelle läuft ab, Nachrichtenmeldung bleibt | eindeutig bei einem Beleg; bei mehreren F-104 |

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| LH-FA-02, Fälligkeit und Freigabesperre | geprüft, ohne Befund |
| LH-FA-06, Kennzeichnung des Veröffentlichungsdatums gegen LH-FA-08, LH-FA-10, LH-FA-13 | geprüft, ohne Befund |
| LH-FA-13, neue Absätze gegen LH-FA-03, LH-FA-04, LH-FA-05 und LH-FA-15 | geprüft, Befunde F-100, F-101, F-103, F-104 |
| LH-FA-13, Freigabesperre gegen LH-FA-14, LH-FA-17 und LH-QA-05 | geprüft, Befunde F-102, F-105, F-106 |
| Geänderte und neue Kriterien auf Prüfbarkeit | geprüft, ohne Befund |
| Entscheidungen des Auftraggebers gegen den Text | geprüft, kein Widerspruch |
| Vom Autor gesetzte Regeln: spätere Belege, Fristen während der Sperre, Titel | geprüft, Befunde F-101 und F-104; zu Fristen ohne Befund |
| Alter Begriff „Abrufsperre“ in `spec/`; Decken-Regel; Zeilenlänge | geprüft, ohne Befund |
| Unveränderte Anforderungen für sich allein, Status von F-1 bis F-84 und F-86 bis F-90 | nicht erneut geprüft |
| Der mit dem Commit abgelegte Vorgängerreport | nur als Quelle der Befunde gelesen, nicht geprüft |
| Quellenschnittstellen, `spec/specification.md`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 0 |
| LOW | 4 |
| INFO | 3 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (3) · Randfall nicht festgelegt (3)
· Begriff nicht eindeutig

## Verdikt

**Merge-blockierend:** nein, auch nicht für den Übergang nach `Accepted`. Alle zehn geprüften Findings sind erledigt;
HIGH und MEDIUM gibt es nicht.

Die Freigabesperre nach jeder Wiederherstellung ersetzt die Fallunterscheidungen, aus denen F-91, F-92, F-94 und F-97
entstanden. Die vier LOW setzen jeweils mehrere seltene Schritte hintereinander voraus. Ab `Accepted` braucht jede
Änderung daran einen Change Request. F-104 und F-105 lassen sich in der Spezifikation festlegen.

**Übergabe:** Die Findings gehen an den Lastenheft-Autor. Der Auftraggeber entscheidet, ob er F-100 bis F-103 vor dem
Statuswechsel beheben lässt oder annimmt. Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch
nicht. Der Report ersetzt keine Verifikation.

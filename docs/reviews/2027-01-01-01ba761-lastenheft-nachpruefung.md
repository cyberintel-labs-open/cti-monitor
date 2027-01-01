# Review-Report: Nachprüfung zu 01ba761, Korrekturen zu F-83 bis F-90 — 2027-01-01

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob der Commit die
Findings F-83 bis F-90 erledigt und ob er neue Widersprüche, Lücken oder nicht prüfbare Kriterien erzeugt. Kategorien:
HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht erfüllbar; MEDIUM = führt bei
Umsetzung oder Abnahme zu falschem oder strittigem Ergebnis, mit konkretem Ablauf; LOW = geringe Auswirkung, mit
Konventions-Anker; INFO = Hinweis.

**Gegenstand:** `git diff bb09a39 01ba761 -- spec repo.mk`. `spec/lastenheft.md` wurde vollständig gelesen; alle
Zeilenangaben gelten für 01ba761.

| Datei | SHA-256 des geprüften Stands |
|---|---|
| `spec/lastenheft.md` | `62e5b455743f79525c17861554a2ce19b03ac0ea282b957151d65ac1343c10f3` |
| `repo.mk` | `25a8f15d7fbc5b49c13383588bb3125d2c8a66f5ca658cd674b7e1a2445cf644` |

**Skill:** `.harness/skills/reviewer.md` @ 01ba761 (Platzhalter für repo-spezifische HIGH-Regeln nicht ausgefüllt)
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
- Vorgängerreport `2027-01-01-bb09a39-lastenheft-nachpruefung.md` (Wortlaut von F-83 bis F-90)
- Entscheidungen des Auftraggebers laut Prüfauftrag; als Entscheidung nicht Gegenstand von Findings, Widersprüche des
  Textes dazu schon
- Berührte IDs: LH-FA-02, LH-FA-06, LH-FA-13, LH-QA-13; gelesen wurden alle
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
| F-91 | MEDIUM | Die Rückfrage hängt am Vergleich mit der „zuletzt eingestellten“ Frist. Was gilt, wenn zuletzt keine Frist bestand (aufgehoben oder leerer neuer Datenbestand) oder wenn die geltende Frist selbst aus einer noch nicht bestätigten Sicherung stammt, steht nicht da; nach wörtlicher Lesart wird dann ohne Rückfrage gelöscht. | LH-FA-13 | `spec/lastenheft.md` · „Ist die Frist einer Quelle in der Sicherung kürzer als die zuletzt eingestellte“, Z. 629; dazu Z. 585, 600, 618–619, 819–820 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |
| F-92 | MEDIUM | Zurückgestellt werden nur Datensätze, die beim Einspielen „sofort“ entfielen. Was während der Wartezeit auf die Bestätigung unter der unbestätigten Frist abläuft, wird nach dem Wortlaut samt Betreiberentscheidungen entfernt; die Entscheidung des Auftraggebers verlangt, dass bis zur Bestätigung nicht gelöscht wird. | LH-FA-13, Entscheidung des Auftraggebers | `spec/lastenheft.md` · „vorhandene Datensätze sofort entfernen, werden diese zunächst nicht entfernt“, Z. 630; dazu Z. 644–646 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-93 | MEDIUM | Der Vermerk hält die Zusammenführung zum Zeitpunkt der Löschung fest. Enthält die Sicherung zwei Vorfälle noch zusammengeführt, von denen nach der Trennung nur einer gelöscht wurde, ist nicht festgelegt, was entfernt wird: Entweder geht der nicht gelöschte mit verloren, oder Angaben des gelöschten kehren zurück. | LH-FA-13, LH-FA-04 | `spec/lastenheft.md` · „einen gelöschten Vorfall entfernt es dabei auch dann“, Z. 615; dazu Z. 231–234, 608–610 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-94 | LOW | Bei gleicher oder längerer Frist der Sicherung läuft ohne Rückfrage ab, was nach dem Fristbeginn der Sicherung abgelaufen ist. Ein seitdem geänderter Datensatz wäre im ersetzten Bestand noch gültig; seine Entscheidungen und Handbelege gehen ohne Hinweis verloren. Die Entscheidung des Auftraggebers kennt diese Einschränkung nicht. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Ist die Frist einer Quelle in der Sicherung kürzer als die zuletzt eingestellte“, Z. 629; dazu Z. 582–585, 616–617 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-95 | LOW | Rest von F-85: Ein Vermerk aus Fristablauf kann bestehen und trotzdem nicht anwendbar sein. Z. 599 und das Kriterium schließen die Wiederaufnahme dann weiter aus, obwohl das System den Datensatz nicht erkennen kann; die Ausnahme in Z. 598 gilt nur für Löschungen des Betreibers. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „Datensätze werden, solange ihr Löschvermerk besteht, nicht wieder aufgenommen“, Z. 599; dazu Z. 620–622, 680, 691 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-96 | LOW | Wird der Datensatz entfernt, von dem der Titel stammt, entfällt der Titel, und der einer verbleibenden Nachrichtenmeldung darf ihn nicht ersetzen. Der Vorfall bleibt ohne Titel stehen; ob der beim Anlegen übernommene Titel zur Meldung oder zum Vorfall gehört, steht nicht da. | LH-FA-13, LH-FA-03 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „ersetzen den Titel des Vorfalls nicht“, Z. 577; dazu Z. 181–183, 591–592 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-97 | LOW | Stellt der Betreiber statt der Frist der Sicherung eine längere ein, die trotzdem Datensätze entfernt, ist das weder eine erstmals gesetzte noch eine verkürzte Frist. Zahl und Bestätigung nach Z. 585–587 greifen nicht; genannt war nur die Zahl zur Frist der Sicherung. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „je betroffener Quelle die Frist der Sicherung bestätigt oder eine andere eingestellt hat“, Z. 632; dazu Z. 585–587 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-98 | INFO | Der Satz trifft nur auf Datensätze zu, die erst nach der Sicherung übernommen wurden oder sich geändert haben. In der Sicherung enthaltene behalten ihren Fristbeginn, laufen ab und bekommen einen Vermerk; nach dem Wortlaut könnten auch sie mit neuer Frist zurückkehren. | LH-FA-13 | `spec/lastenheft.md` · „Seit der Sicherung abgelaufene Datensätze können daher mit neuer Frist“, Z. 617 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |
| F-99 | INFO | Andere Werte aus einer zurückgezogenen Meldung werden als solche gekennzeichnet. Für das Veröffentlichungsdatum verweist der Text nur auf LH-FA-06, und dort steht keine Kennzeichnung. | LH-FA-06, LH-FA-13 | `spec/lastenheft.md` · „bekannt oder der Vorfall zurückgezogen, gilt das früheste aller Quellenbelege“, Z. 356; dazu Z. 575–576 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |

### Abläufe zu den MEDIUM-Findings

**F-91.** Drei Wege zum selben Ergebnis:

1. Die Sicherung trägt 30 Tage, danach hebt der Betreiber die Frist auf. 50 Tage später spielt er die Sicherung ein.
   Die zuletzt eingestellte Zahl war 30; keine Frist ist auch nicht unbekannt. Z. 585 und 600 trennen „erstmals
   gesetzt“ von „verkürzt“ und „hebt auf“ von „verlängert“, Z. 629 nennt den Fall nicht. Alle Vorfälle laufen normal ab.
2. Auf einem neuen Rechner startet der Betreiber zuerst die Weboberfläche. Nach Z. 819–820 entsteht ein leerer
   Datenbestand ohne Fristen. Dann spielt er die Sicherung ein. Der ersetzte Bestand ist lesbar und enthält keine Frist;
   ob das „unbekannt“ ist, entscheidet der Entwickler.
3. Sicherung 30 Tage, eingestellt waren 365. Das System fragt nach 2000 Vorfällen. Vor der Antwort spielt der Betreiber
   dieselbe Sicherung noch einmal ein. Im ersetzten Bestand gelten jetzt 30 Tage; vergleicht das System damit, ist die
   Frist gleich, und die 2000 Vorfälle werden entfernt.

Ein Prüfer kann in allen drei Fällen die Rückfrage erwarten. Entfällt sie, sind Zusammenführungen, Status und Handbelege
verloren, wie in F-83.

**F-92.** Sicherung 30 Tage, eingestellt waren 365. Freitagabend spielt der Betreiber ein; 200 Vorfälle wären sofort
entfallen und bleiben, zwölf weitere sind 29 Tage alt. Er lässt die Weboberfläche laufen und antwortet am Montag. Die
zwölf erreichen am Samstag die geltende Frist von 30 Tagen und werden nach Z. 644–646 entfernt. Am Montag stellt er 365
Tage ein: Die 200 bleiben, die zwölf kommen höchstens als neue Datensätze ohne Entscheidungen und Handbelege zurück. Ein
Entwickler kann die Frist bis zur Bestätigung ganz aussetzen; verlangt ist es nicht.

**F-93.** Der Betreiber führt Vorfall A (EuRepoC) und Vorfall B, den er aus einer GDELT-Meldung angelegt und mit
Organisation und Handbeleg versehen hat, irrtümlich unter der ID A zusammen. Am Montag sichert er. Am Dienstag macht er
die Zusammenführung rückgängig und löscht dann einen der beiden. Am Mittwoch spielt er die Sicherung ein; sie enthält A
mit dem darin zusammengeführten B.

- **Gelöscht wurde B:** Der Vermerk trägt nur die ID B. Ein Vermerk zu einem Quellendatensatz fehlt, denn B hatte keine
  Quellenmeldung. Entfernt es nur Vorfälle, deren eigene ID im Vermerk steht, sind Organisation und Handbeleg von
  B als Teil von A wieder da, ohne Hinweis und ohne Abrufsperre.
- **Gelöscht wurde A:** Der Vermerk trägt nur die ID A. Entfernt das System den Vorfall A der Sicherung, wie Z. 615–616
  es sagt, verschwinden auch Angaben und Handbeleg von B, den niemand gelöscht hat.

Der umgekehrte Fall ist geregelt: In der Sicherung getrennt, danach zusammengeführt und als Ganzes gelöscht; der Vermerk
nennt beide IDs. Ein Kriterium dafür gibt es nicht.

### Abläufe zu den LOW-Findings

- **F-94:** Frist durchgehend 30 Tage, Sicherung vom 2. Mai, Datensatz vom 1. Mai. Am 25. Mai ändert ihn die Quelle; er
  gilt nun bis 24. Juni. Am 10. Juni wird die Sicherung eingespielt. Dort begann die Frist am 1. Mai, der Datensatz
  entfällt sofort und ohne Nennung. Der nächste Abruf bringt die geänderte Fassung als neuen Datensatz ohne
  Entscheidungen. Für nicht geänderte Datensätze trägt die Einschränkung des Autors: Sie wären auch ohne Einspielen
  abgelaufen.
- **F-95:** Neuer Rechner ohne Schlüssel; die Sicherung enthält den Vermerk eines zuvor abgelaufenen Datensatzes. Der
  Betreiber hebt die Abrufsperre auf, die Quelle liefert unverändert. Der Datensatz kehrt zurück; nach Z. 599 und 680
  dürfte er es nicht.
- **F-96:** Ransomware.live hat 30 Tage Frist, GDELT keine. Nach 30 Tagen bleibt der Vorfall wegen der verknüpften
  Nachrichtenmeldung bestehen, hat aber keinen Titel mehr. Löscht der Betreiber die Nachrichtenmeldung, aus der er einen
  Vorfall angelegt hat, und bleibt eine zweite verknüpft, kann der Entwickler den übernommenen Titel als Angabe des
  Vorfalls behalten; die Freitextsuche findet dann weiter den gelöschten Titel.
- **F-97:** Sicherung 30 Tage, zuletzt 365, Datensätze sind 50 Tage alt. Der Betreiber setzt 40 Tage. Das ist länger
  als 30, also keine Verkürzung; die Datensätze werden ohne weitere Nennung entfernt. Gemildert ist das, weil die zur
  Frist der Sicherung genannte Zahl sie schon enthielt.

### Status der geprüften Findings

„Erledigt“ heißt: Der Text regelt den im Befund beschriebenen Fall. Folgelücken sind eigene Findings.

| ID | Status | Beleg in 01ba761 |
|---|---|---|
| F-83 | erledigt | Z. 629–632, 653–656: Bei kürzerer Frist werden Zahl der Datensätze und Vorfälle genannt, bis zur Bestätigung bleiben sie, Abrufsperre besteht; Kriterium mit beiden Ausgängen. Folgelücken F-91, F-92, F-94, F-97 |
| F-84 | erledigt | Z. 608–610, 614–616, 657–659: Vermerk mit Vorfall-IDs, Entfernen auch bei verbliebener Nachrichtenmeldung, Kriterium; beide Abläufe des Befunds sind geregelt. Folgelücke F-93 |
| F-85 | teilweise | Z. 599, 617–618, 680: Nur im ersetzten Bestand stehende Vermerke sind geregelt. Der zweite Teil, nicht anwendbare Vermerke aus Fristablauf, ist offen: F-95 |
| F-86 | erledigt | Z. 151–153: Das Kriterium setzt jetzt eine Abfrage nach Änderungen voraus und passt zu Z. 97–99 |
| F-87 | erledigt | Z. 354–356, 377–378: Ohne Datum aus gültigen Belegen gilt das früheste aller Belege; Kriterium vorhanden |
| F-88 | erledigt | `repo.mk`, Z. 38–39: Grenze benannt; die genannte Kante wirkt, Gegenprobe unten |
| F-89 | erledigt | Z. 576–577: Titel von Handbelegen und Nachrichtenmeldungen verdrängen den Vorfalltitel nicht. Folgelücke F-96 |
| F-90 | erledigt | Z. 619: Ist die zuletzt eingestellte Frist unbekannt, wird nur die der Sicherung genannt. Wann sie unbekannt ist, ist Teil von F-91 |

### Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Kürzere Frist einspielen, dann bestätigen | eindeutig, Z. 653–656; Wartezeit F-92 |
| Kürzere Frist einspielen, dann andere Frist einstellen | bis zur zuletzt eingestellten eindeutig; dazwischen F-97; noch kürzere Frist verlangt nach Z. 585–587 erneut eine Bestätigung |
| Kürzere Frist, Neustart vor der Bestätigung | eindeutig, die Abrufsperre überdauert den Neustart |
| Kürzere Frist, zweites Einspielen vor der Bestätigung; zuletzt aufgehobene Frist | F-91 |
| Gleiche Frist einspielen | eindeutig, Folge in F-94 |
| Längere Frist einspielen | eindeutig, Z. 650–652; F-94 gilt auch hier |
| Unbekannte Frist, Datenbestand nicht lesbar | eindeutig; Abrufsperre aus beiden Gründen, Aufheben erst nach Bestätigung |
| Unbekannte Frist, leerer neuer Datenbestand | F-91 |
| Vorfall aus Nachrichtenmeldung oder mit Quellenmeldung und Nachrichtenmeldung gelöscht, ältere Sicherung | eindeutig |
| Vorfälle nach der Sicherung zusammengeführt, dann gelöscht | eindeutig |
| Vorfälle in der Sicherung zusammengeführt, danach getrennt, einer gelöscht | F-93 |
| Aus der verbliebenen Nachrichtenmeldung neuen Vorfall anlegen, dann ältere Sicherung | eindeutig, neue ID |
| Veröffentlichungsdatum nur aus zurückgezogener Meldung, mit undatierter Nachricht | eindeutig, 10. März |
| Dasselbe mit datiertem Handbeleg; ganz ohne Datum; gesperrte Quelle nach LH-RB-03 | eindeutig |

### Gegenprobe zu F-88

Gelaufen in einer Kopie des Repos außerhalb des Arbeitsbaums, GNU Make 4.3, falsches Soll für Go im Inventar,
zusätzliches Gate mit einer Vorbedingung. Die Tabelle sagt, ob die Vorbedingung trotz Umgebungsbefund lief.

| Kante aus dem Kommentar | `gates` | `-j8 gates` | `-k gates` | `-k -j8 gates` | Gate einzeln |
|---|---|---|---|---|---|
| fehlt | nein | ja | ja | ja | ja |
| gesetzt | nein | nein | nein | nein | nein |

Alle zehn Läufe endeten rot und nannten Soll und Ist. Das zusätzliche Gate selbst lief in keinem.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| LH-FA-02, geändertes Kriterium gegen Beschreibung und Quoten | geprüft, ohne Befund |
| LH-FA-06, Veröffentlichungsdatum gegen LH-FA-04, LH-FA-08, LH-FA-10 und LH-RB-03 | geprüft, ohne Befund außer F-99 |
| LH-FA-13, geänderte Absätze gegen LH-FA-03, LH-FA-04, LH-FA-05, LH-FA-14, LH-FA-17 und LH-QA-05 | geprüft, Befunde F-91 bis F-98 |
| Entscheidungen des Auftraggebers gegen den Text | geprüft, ohne Befund außer F-91 bis F-94 |
| Glossareintrag „Löschvermerk“; Decken-Regel in den geänderten Stellen | geprüft, ohne Befund |
| `repo.mk`, neuer Kommentar gegen Verhalten und `AGENTS.md` §3.7 | geprüft, ohne Befund |
| Unveränderte Anforderungen für sich allein, Status von F-1 bis F-82 | nicht erneut geprüft |
| Der mit dem Commit abgelegte Vorgängerreport | nur als Quelle der Befunde gelesen, nicht geprüft |
| Quellenschnittstellen, `spec/specification.md`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 3 |
| LOW | 4 |
| INFO | 2 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (6) · Randfall nicht festgelegt (2)
· Begriff nicht eindeutig

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (3 MEDIUM), nein für den Stand als `Draft`. Sieben der acht
geprüften Findings sind erledigt, F-85 ist es teilweise; der Rest ist LOW.

Alle drei MEDIUM betreffen das Einspielen einer Sicherung in LH-FA-13 und führen dort zu stillem Verlust oder stiller
Rückkehr von Daten. F-91 und F-92 sind Lücken der neuen Rückfrage, F-93 eine Lücke des neuen Vermerks für Vorfälle. LOW
und INFO hindern nicht.

**Übergabe:** Die Findings gehen an den Lastenheft-Autor. Der Auftraggeber entscheidet zu F-93, was bei einer in der
Sicherung noch bestehenden Zusammenführung gilt, und zu F-94, ob er die vom Autor gesetzte Einschränkung auf kürzere und
unbekannte Fristen so will. Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der
Report ersetzt keine Verifikation.

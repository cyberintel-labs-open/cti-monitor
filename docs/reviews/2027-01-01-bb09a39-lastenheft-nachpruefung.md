# Review-Report: Nachprüfung zu bb09a39, letzte Korrekturrunde am Lastenheft — 2027-01-01

**Review-Art:** Spec-Review als Nachprüfung — keine der drei Arten aus Modul 10. Geprüft wurde, ob die letzte Runde die
Findings F-72 bis F-82 erledigt und ob sie neue Widersprüche, Lücken oder nicht prüfbare Kriterien erzeugt. Kategorien:
HIGH = zwei Zusagen schließen einander aus oder eine Zusage ist in ihrem Hauptfall nicht erfüllbar; MEDIUM = führt bei
Umsetzung oder Abnahme zu falschem oder strittigem Ergebnis, mit konkretem Ablauf; LOW = geringe Auswirkung, mit
Konventions-Anker; INFO = Hinweis.

**Gegenstand:** Diff von `spec/lastenheft.md` und `repo.mk` zwischen dem Stand des zweiten Reports (Lastenheft
SHA-256 `ad66ee7f…`) und Commit bb09a39. Der Commit enthält zusätzlich die Runde davor; sie ist nicht Gegenstand.
`spec/lastenheft.md` wurde vollständig gelesen, 1094 Zeilen; alle Zeilenangaben gelten für bb09a39.

| Datei | SHA-256 des geprüften Stands |
|---|---|
| `spec/lastenheft.md` | `ba884170748fb2f5e7b409306aa894c81aa3c61d4560fdf978f9f93a464c48f5` |
| `repo.mk` | `759d3f776204f073881b3d3ec8a30fe17528d8bf5eea7b3aaf7f14700e6ba68d` |

**Skill:** `.harness/skills/reviewer.md` @ bb09a39 (Platzhalter für repo-spezifische HIGH-Regeln nicht ausgefüllt)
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
- Vorgängerreport `2027-01-01-f307818-lastenheft-nachpruefung-2.md` (Wortlaut von F-72 bis F-82)
- Für LH-QA-13: `repo.mk`, `Makefile`, `harness/mk/`, Skripte und Sensor-Dokumente von `make environment-check` und
  `make pin-check`
- Entscheidungen des Auftraggebers laut Prüfauftrag; als Entscheidung nicht Gegenstand von Findings, Widersprüche des
  Textes dazu schon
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
| F-83 | MEDIUM | Ist die Frist der Sicherung kürzer als die zuletzt eingestellte, entfernt das Einspielen alle danach abgelaufenen Datensätze samt Betreiberentscheidungen und Handbelegen, bevor der Betreiber etwas ändern kann. Genannt werden nur die beiden Fristwerte; Zahl und Bestätigung, die Z. 581–583 für eine löschende Frist verlangt, sind für diesen Weg weder gefordert noch ausgeschlossen. | LH-FA-13 | `spec/lastenheft.md` · „der Sicherung, nicht die des ersetzten Datenbestands. Weicht eine Frist von der zuletzt“, Z. 610; dazu Z. 581–583, 599–600, 630–632 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-84 | MEDIUM | Löschvermerke gelten je Datensatz einer Quelle. Wurde ein ganzer Vorfall gelöscht, an dem eine Nachrichtenmeldung hängt, entsteht für Vorfall, Betreiberangaben und Handbelege kein beschriebener Vermerk; nach dem Einspielen einer älteren Sicherung steht er ohne Hinweis und ohne Abrufsperre wieder da. Die Lücke bestand schon vor dieser Runde; der geänderte Satz und das geänderte Kriterium (Z. 633) lassen sie offen. | LH-FA-13, LH-FA-03 | `spec/lastenheft.md` · „Bei der Wiederherstellung einer Sicherung wendet das System alle Löschvermerke aus Löschungen“, Z. 608; dazu Z. 583–585, 587–591, 602–604, 633–635 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-85 | LOW | Löschvermerke aus Fristablauf, die nur im ersetzten Datenbestand stehen, werden verworfen; nicht anwendbare wirken ebenso wenig. Der nächste Abruf nimmt den unverändert gelieferten Datensatz dann mit neuem Fristbeginn auf, obwohl Z. 594–595 und Z. 659 das ausschließen; die Ausnahme in Z. 594 gilt nur für vom Betreiber gelöschte Datensätze. | LH-FA-13 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „ausgenommen ist der unten geregelte Fall fehlender oder nicht anwendbarer Löschvermerke“, Z. 594; dazu Z. 609–610, 659–660 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-86 | LOW | Die Beschreibung lässt den Abruf von vorn beginnen, wenn sich zwischenzeitliche Änderungen nicht übernehmen lassen. Das Kriterium verlangt dagegen für jede Quelle mit Teilabrufen, dass aus übernommenen Teilabrufen nur Hinzugekommenes oder Geändertes angefordert wird; für eine Quelle mit Monatsabrufen ohne Änderungsabfrage ist es nicht erfüllbar. | LH-FA-02 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „hinzugekommene oder geänderte Datensätze angefordert, und danach fehlt keiner“, Z. 153; dazu Z. 97–99 | nein — kein vorhandener Gate-Lauf | Kriterium weicht von Beschreibung ab |
| F-87 | LOW | Das Veröffentlichungsdatum ist von der Regel ausgenommen, nach der Angaben einer zurückgezogenen Meldung weiter zählen. Hat der verbleibende gültige Beleg kein Datum, wird das Veröffentlichungsdatum des gültigen Vorfalls unbekannt, und er fällt aus Zeitfilter und Zeitreihe, obwohl kein gültiger Beleg etwas anderes sagt. | LH-FA-13, LH-FA-06 · `v7.2.0` · `regelwerk/modul-03-spec.md` §Kernidee | `spec/lastenheft.md` · „weiter und wird als solcher gekennzeichnet. Für das Veröffentlichungsdatum gelten“, Z. 574; dazu Z. 354–356, 362, 760 | nein — kein vorhandener Gate-Lauf | Wechselwirkung zweier Anforderungen nicht geregelt |
| F-88 | LOW | Die Kanten ordnen nur das Gate selbst, nicht dessen Vorbedingungen. Ein künftiges Gate mit Vorbedingung, etwa einem Bau-Target, lässt diese mit `-j` oder `-k` trotz Umgebungsbefund laufen, beim Einzelaufruf sogar vor der Umgebungsprüfung; der Kommentar nennt als Grenze nur die Stellung in der Datei. Heute hat kein Gate eine solche Vorbedingung. | LH-QA-13, `AGENTS.md` §3.7 | `repo.mk` · „Grenze: Ein Gate, das nach dieser Stelle“, Z. 36 | ja — `make -k gates` mit fehlendem Werkzeug und einem Gate mit Vorbedingung | Grenze im Kommentar unvollständig |
| F-89 | INFO | Ein Handbeleg und eine Nachrichtenmeldung haben immer bzw. meist einen Titel. Nach wörtlicher Lesart verdrängt er den Titel der zurückgezogenen Meldung, und die Freitextsuche findet Wörter daraus nicht mehr; welche Felder ein solcher Beleg dem Vorfall liefert, steht nicht da. Organisation, Land, Branche und Akteur sind nicht betroffen. | LH-FA-13, LH-FA-06 | `spec/lastenheft.md` · „zurückgezogener Beleg oder der Betreiber einen Wert dafür liefert“, Z. 573; dazu Z. 298, 349 | nein — kein vorhandener Gate-Lauf | Begriff nicht eindeutig |
| F-90 | INFO | Auf einem neuen Rechner oder nach einem Ausfall des Datenträgers ist die zuletzt eingestellte Frist nicht bekannt. Die Abweichung kann dann nicht genannt werden; ob das System darauf hinweist, steht nicht da. | LH-FA-13 | `spec/lastenheft.md` · „System je Quelle beide Werte“, Z. 611 | nein — kein vorhandener Gate-Lauf | Randfall nicht festgelegt |

### Abläufe zu den MEDIUM-Findings

**F-83.** Die Frist von EuRepoC steht auf 30 Tagen. Am 1. Juni sichert der Betreiber auf Anforderung; die Sicherung
enthält 2000 Vorfälle mit Zusammenführungen, Status und Handbelegen. Am 2. Juni stellt er 365 Tage ein. Am 20. Juli ist
der Datenbestand beschädigt, und er spielt die Sicherung ein. Es gelten 30 Tage; alle 2000 Vorfälle sind nach Z. 630–632
abgelaufen und werden entfernt, bevor die Weboberfläche etwas anzeigt. Das System nennt „30 statt 365 Tage“, nicht aber
die 2000 Vorfälle. Stellt er wieder 365 Tage ein, kommen nach Z. 598–600 die Datensätze zurück, die Entscheidungen und
Handbelege nicht. Erneutes Einspielen führt zum selben Ergebnis, denn die Frist lässt sich erst danach in der
Weboberfläche ändern.

Das ist der umgekehrte Fall zum neuen Kriterium Z. 636–638. Zwei Entscheidungen des Auftraggebers treffen aufeinander:
Beim Einspielen gelten die Fristen der Sicherung, und eine löschende Frist verlangt vorher Zahl und Bestätigung. Ein
Prüfer kann die Rückfrage nach Z. 581–583 erwarten, der Entwickler sie mit Z. 609–610 ablehnen.

**F-84.** Der Betreiber legt aus einer GDELT-Meldung einen Vorfall an, trägt Organisation und Land ein und erfasst einen
Handbeleg. Am Dienstag löscht er den Vorfall auf berechtigtes Verlangen; die Nachrichtenmeldung bleibt nach Z. 585
bestehen. Am Mittwoch spielt er die Sicherung vom Montag ein, der alte Datenbestand ist lesbar. Ein Vermerk aus Quelle
und Quellenidentität fehlt, weil kein Datensatz einer Quelle gelöscht wurde. Der Vorfall ist mit Organisation, Land und
Handbeleg wieder sichtbar. Weder Hinweis noch Abrufsperre greifen, denn kein Vermerk fehlt und keiner ist unanwendbar.

Dasselbe gilt für einen gelöschten Vorfall mit Quellenmeldung und verknüpfter Nachrichtenmeldung: Der Vermerk entfernt
beim Einspielen nur die Quellenmeldung, und nach Z. 587–591 bleibt der Vorfall wegen der Nachrichtenmeldung bestehen.
Ein Entwickler kann auch für Vorfälle Vermerke anlegen; verlangt ist es nicht, und Z. 602–604 nennt nur die Angaben
eines Quellendatensatzes als zulässig.

### Abläufe zu den LOW-Findings

- **F-85:** Frist 30 Tage, Sicherung vom 1. Mai. Ein am 2. Mai übernommener Datensatz läuft am 1. Juni ab. Am 3. Juni
  wird die Sicherung eingespielt; sein Vermerk steht nur im ersetzten Datenbestand und gilt nicht. Der nächste Abruf
  liefert ihn unverändert, er beginnt eine neue Frist und bleibt bis zum 3. Juli statt bis zum 1. Juni.
- **F-86:** Eine Quelle bietet Abrufe je Monat, aber keine Abfrage nach Änderungen. Nach sechs von zwölf Monaten endet
  das Programm. Nach Z. 99 beginnt der Abruf von vorn; nach Z. 152–153 dürfte er die sechs Monate nicht neu laden.
- **F-87:** Die Meldung von Ransomware.live trägt den 10. März, die verknüpfte Nachrichtenmeldung kein Datum. Die Quelle
  zieht ihre Meldung zurück. Land und Organisation zählen weiter, das Veröffentlichungsdatum ist unbekannt; der Filter
  „März“ findet den bestätigten Vorfall nicht mehr.
- **F-88:** siehe Gegenprobe unten.

### Status der geprüften Findings

„Erledigt“ heißt: Der Text regelt den im Befund beschriebenen Fall. Folgelücken sind eigene Findings.

| ID | Status | Beleg in bb09a39 |
|---|---|---|
| F-72 | erledigt | Z. 608–611, 636–638: Für den Fristablauf gelten Fristen und Vermerke der Sicherung (Ablauf 1); Z. 598: Der Vermerk endet mit der Wiederaufnahme (Ablauf 2). Folgelücken F-83, F-85 |
| F-73 | erledigt | Z. 572–574, 650–655: Ohne anderen gültigen Wert zählt der zurückgezogene weiter und ist gekennzeichnet; zwei Kriterien. Folgelücke F-87 |
| F-74 | erledigt | Z. 598–600: Der Datensatz wird wie ein neuer behandelt, die frühere Zusammenführung kehrt nicht zurück; er bildet also einen eigenen Vorfall |
| F-75 | erledigt | Z. 593–594, 615–618, 670: Ausnahme benannt, Wiederholen auf vorhandene Datensätze begrenzt, Hinweis beim Aufheben, Kriterium auf anwendbare Vermerke beschränkt |
| F-76 | erledigt | Z. 574–575: Der Quellenfilter findet Einträge auch über zurückgezogene Datensätze |
| F-77 | erledigt | Z. 240–242, 270–271: Trennung bei Rücknahme, Korrektur, Löschung und Fristablauf; Kriterium für die Korrektur |
| F-78 | erledigt | Z. 97–99: Fortsetzung nur, wenn auch Änderungen seit Beginn des unterbrochenen Laufs übernommen werden. Folgelücke F-86 |
| F-79 | erledigt | `repo.mk` ohne `.NOTPARALLEL`: `Makefile`, Z. 4, 26–28 trifft wieder zu. `harness/mk/environment.mk`, Z. 8–11 beschreibt nur die eigene Zeile und bleibt dafür richtig |
| F-80 | erledigt | `repo.mk`, Z. 40–41: Auch `make -k gates` endet vor allen anderen Prüfungen, Gegenprobe unten. Die Messmethode nennt `-k` weiterhin nicht |
| F-81 | erledigt | Z. 581–583, 666–667: Zahl der Datensätze und Vorfälle, Bestätigung, Kriterium für die Ablehnung. Der Weg über eine Sicherung ist F-83 |
| F-82 | erledigt | Z. 616–617: Zugangsprüfung bleibt möglich und übernimmt keine Daten |

### Durchgespielte Abläufe

| Ablauf | Ergebnis |
|---|---|
| Sicherung mit längerer Frist einspielen | eindeutig, Z. 636–638 |
| Sicherung mit kürzerer Frist einspielen | F-83 |
| Frist verkürzen, bestätigen oder ablehnen | eindeutig |
| Frist verlängern oder aufheben, Wiederaufnahme, erneute Sicherung | eindeutig |
| Geänderte Fassung nach Fristablauf | eindeutig |
| Abrufsperre: Neustart, Zugangsprüfung, Deaktivieren, Aufheben, Rückkehr eines gelöschten Datensatzes | eindeutig |
| Einzelnen Datensatz löschen, dann ältere Sicherung einspielen | eindeutig |
| Ganzen Vorfall löschen, dann ältere Sicherung einspielen | F-84 |
| Zurückgezogene Meldung bei bestätigtem Vorfall, mit und ohne abweichenden gültigen Wert | eindeutig außer F-87 und F-89 |
| Alias-Trennung bei Rücknahme, Korrektur, Löschung, Fristablauf und aufgehobener Rücknahme | eindeutig |
| Fortsetzung eines unterbrochenen Laufs, mit und ohne Quote | eindeutig außer F-86 |

### Gegenprobe zu LH-QA-13

Gelaufen in Kopien des Repos außerhalb des Arbeitsbaums, GNU Make 4.3. Die Tabelle sagt, ob nach dem Umgebungsbefund
eine andere Prüfung als `make environment-check` und `make pin-check` eine Ausgabe erzeugte.

| Fall | `gates` | `-j8 gates` | `-k gates` | `-k -j8 gates` |
|---|---|---|---|---|
| Go fehlt | keine | keine | keine | keine |
| Go weicht ab | keine | keine | keine | keine |
| d-check fehlt | keine | keine | keine | keine |
| d-check weicht ab | keine | keine | keine | keine |
| Go fehlt, zusätzliches Gate mit Vorbedingung (F-88) | keine | Vorbedingung läuft | Vorbedingung läuft | Vorbedingung läuft |

Jeder Lauf mit Abweichung endete rot und nannte Werkzeug, Soll und Ist. In unveränderter Umgebung sind alle vier
Aufrufe grün.

**Einzeln aufgerufene Targets:** `make baseline-verify` und `make docs-check-host` prüfen jetzt zuerst die Umgebung und
enden bei einem Befund rot; `make pin-check` zieht `make environment-check` nach. Der Kommentar in `repo.mk` sagt das.
Folge: In einem frischen Klon ohne d-check ist `make baseline-verify` rot, mit `repo.mk` aus f307818 war es grün.
`make help` und `make docs-check` sind unverändert, `make docs-check` prüft die Umgebung nicht.
`make selbstpruefung` mit `make baseline-verify` als Gate-Kommando ist grün.

## Negativbefunde

| Bereich | Ergebnis |
|---|---|
| Entscheidungen des Auftraggebers gegen den Text | geprüft, ohne Befund außer F-83 und F-87 |
| Vom Autor gesetzte Regeln: Rückkehr als neuer Datensatz, Hinweis beim Aufheben, Quellenfilter, Alias-Trennung, Zugangsprüfung | geprüft, ohne Befund |
| Vom Autor gesetzte Regel: Bedingung für die Fortsetzung eines Abrufs | geprüft, ohne Befund außer F-86 |
| Geänderte Stellen gegen LH-FA-01, LH-FA-05, LH-FA-07 bis LH-FA-12, LH-FA-14 bis LH-FA-17, LH-QA-02, LH-QA-04, LH-QA-05, LH-QA-08, LH-RB-02 und LH-RB-03 | geprüft, ohne weiteren Befund |
| Glossar gegen die geänderten Regeln; Decken-Regel in den geänderten Stellen | geprüft, ohne Befund |
| `repo.mk`: Reihenfolge, Abbruch und einzeln aufgerufene Targets | geprüft, ohne Befund außer F-88 |
| `make environment-check` und `make pin-check` gegen ihre Sensor-Dokumente | geprüft, soweit die Gegenprobe sie berührt, ohne Befund |
| Unveränderte Anforderungen für sich allein, Status von F-1 bis F-71 | nicht erneut geprüft |
| Fehlende oder abweichende Werkzeuge außer Go und d-check; andere Fassungen von GNU Make | nicht geprüft |
| Tatsächliche Schnittstellen, Quoten und Nutzungsbedingungen der sieben Quellen | nicht geprüft |
| `spec/specification.md` außer `SPEC-008` und `SPEC-009`, `spec/architecture.md`, `docs/ui/prototyp.html` | nicht geprüft, nicht Gegenstand |

## Summary

| Kategorie | Anzahl |
|---|---|
| HIGH | 0 |
| MEDIUM | 2 |
| LOW | 4 |
| INFO | 2 |

**Finding-Klassen dieses Laufs:** Wechselwirkung zweier Anforderungen nicht geregelt (4) · Kriterium weicht von
Beschreibung ab · Grenze im Kommentar unvollständig · Begriff nicht eindeutig · Randfall nicht festgelegt

## Verdikt

**Merge-blockierend:** ja für den Übergang nach `Accepted` (2 MEDIUM), nein für den Stand als `Draft`. Alle elf
geprüften Findings sind erledigt.

F-83 und F-84 betreffen denselben Absatz in LH-FA-13 zur Wiederherstellung. F-83 ist eine Folge dieser Runde, F-84
bestand vorher. Beide führen zu stillem, im ersten Fall nicht umkehrbarem Ergebnis. Entscheidet der Auftraggeber, dass
der Verlust in F-83 beim Einspielen ohne Rückfrage gewollt ist, und steht das im Text, entfällt dieses Hindernis. LOW
und INFO hindern nicht.

**Übergabe:** Die Findings gehen an den Autor des Lastenhefts. Der Auftraggeber entscheidet zu F-83, ob Zahl und
Bestätigung auch beim Einspielen gelten, und zu F-84, ob ein gelöschter Vorfall nach dem Einspielen gelöscht bleibt.
Eine Slice-Closure, in die die Finding-Klassen eingehen könnten, gibt es noch nicht. Der Report ersetzt keine
Verifikation.

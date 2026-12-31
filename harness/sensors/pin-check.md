# `make pin-check` — hält die Sollwerte der Umgebung gegen ihre Pins

## Vertrag

Rot heißt: Das Soll im Inventar, der Pin an seiner Stelle und die Version des
installierten Werkzeugs stimmen nicht überein, oder ein Pin ist nicht lesbar.
Das ist ein **Umgebungs-Befund**, kein Befund über Dokumente oder Code.

Festlegung: `SPEC-009` in der [Spezifikation](../../spec/specification.md#7-festlegungen-der-harness-werkzeuge).
Gebundene Anforderung: [LH-QA-13](../../spec/lastenheft.md#lh-qa-13--entwicklungsumgebung).

## Eingaben

- `tools/harness/environment-inventory.txt` — das Inventar von
  [`make environment-check`](environment-check.md).
- `tools/harness/pin-sources.txt` — je Zeile Werkzeug, Datei und Ausdruck, der
  den Pin liest. Sie nennt d-check mit `d-check.mk` und Go mit `go.mod`.

Soll-Herkunft und Ausführungsort: [MR-001](../conventions.md#mr-001). Wert statt
Pin-Stelle im Inventar: [MR-002](../conventions.md#mr-002).

## Grenze — was das Grün nicht abdeckt

1. **Werkzeuge ohne Pin-Stelle.** Sie stehen nur im Protokoll, mit dem Zusatz
   `Urteil: environment-check`. Ob sie ihr Soll tragen, entscheidet dieser Check.
2. **Gleiche Version, anderer Inhalt.** Verglichen wird die gemeldete Version.
   Den Digest von d-check prüft `make dcheck-fetch` beim Holen.
3. **Pins, die niemand einträgt.** Ein Werkzeug mit Pin, dessen Soll im Inventar
   nicht `abgeleitet:` lautet, fällt ohne Zeile in der Liste nicht auf.
4. **Überschriebener Pin.** Der Pin wird in der Datei gelesen, die die Liste
   nennt. Eine Überschreibung von `DCHECK_IMAGE` in `repo.mk` oder beim Aufruf
   sieht das Gate nicht. Der Pin von d-check wird deshalb in `d-check.mk` geändert.
5. **Versionsform.** Gelesen wird die erste Zahl mit mindestens einem Punkt. Eine
   Version ohne Punkt ist unlesbar und damit bei einer Pin-Stelle ein Befund.
6. **Texte im Command-Guard.** Setzt ein Lauf von `ai-harness-init` sie zurück, meldet das kein Gate.

## Ausgabe und Ausgänge

Jeder Lauf gibt je Werkzeug des Inventars eine Zeile mit Werkzeug, Soll und Ist aus.

| Exit | Bedeutung |
|---|---|
| 0 | Alle Pin-Stellen stimmen mit Inventar und Ist überein |
| 1 | Befund, je Fall eine Zeile mit Werkzeug und Ursache |
| 2 | Inventar oder Liste unlesbar, leer oder fehlerhaft, oder Bash unter 4.0 |

`make` meldet jeden Ausgang ungleich null als eigenen Fehler.

## Bindung

`SPEC-009` · [LH-QA-13](../../spec/lastenheft.md#lh-qa-13--entwicklungsumgebung) · [MR-001](../conventions.md#mr-001) ·
[MR-002](../conventions.md#mr-002)

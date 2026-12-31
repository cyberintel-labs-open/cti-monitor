# `make environment-check` — prüft, ob die Umgebung die deklarierte ist

## Vertrag

Rot heißt: Die Umgebung trägt die Umgebungs-Zusage nicht — ein Werkzeug des
Inventars fehlt, weicht vom Soll ab oder hat die Fähigkeit nicht, die ein Skript
braucht. Ein **Umgebungs-Befund**, kein Befund über den Code. Der Check läuft als
**erster** in `make gates`.

Festlegung: `SPEC-008` in der [Spezifikation](../../spec/specification.md#7-festlegungen-der-harness-werkzeuge) —
welche Prüfformen, wie verglichen wird, was rot ist und was Warnung. Bindung der Anforderung:
[LH-QA-13](../../spec/lastenheft.md#lh-qa-13--entwicklungsumgebung) (die Umgebungs-Zusage des Projekts; dieser Check ist
ihre Messmethode).

## Inventar und Soll

**Inventar:** `tools/harness/environment-inventory.txt` — je Eintrag Werkzeug · Prüfform · Pflichtgrad · Soll ·
Kontext · Grund.

**Woher das Soll kommt:** [MR-001](../conventions.md#mr-001) — Mischform: Go ist aus `go.mod` abgeleitet und exakt
gepinnt, für die übrigen Werkzeuge trägt das Inventar das Soll selbst. Stehen Inventar und Pin auseinander, meldet das
[`make pin-check`](pin-check.md).

**Ausführungsort:** ein Kontext ohne Docker, der Host — deklariert in derselben [MR-001](../conventions.md#mr-001).

**Go-Pin ändern:** die `go`-Direktive in `go.mod` und die Zeile `go` des Inventars ändern, Go auf diesen Stand bringen,
dann `make environment-check pin-check`.

## Grenze — was das Grün nicht abdeckt

1. **Drift zwischen zwei Läufen.** Der Check stellt die Umgebung zum Zeitpunkt
   des Laufs fest — permanent.
2. **Werkzeuge außerhalb des Inventars.** Was nicht im Inventar steht, prüft der Check nicht. Handgepflegt und
   unbelegt; ungeprüft sind unter anderem `awk`, `sed` und `grep`.
3. **Kontexte, in denen er nicht läuft** — jeder andere Rechner und ein CI-Runner.
4. **Zusätzlich Vorhandenes.** Der Check prüft, was das Soll nennt; globale
   Pakete und weitere Werkzeuge am Host bleiben unbemerkt. Er isoliert nicht.
5. **Fassung von `d-check`.** Dieser Check prüft nur die Anwesenheit, die Version prüft `make pin-check`, den Digest
   `make dcheck-fetch` beim Holen.
6. **Go außerhalb von `make`.** `repo.mk` setzt `GOTOOLCHAIN=local`, damit Go in jedem Target bei der installierten
   Fassung bleibt. Ein direkter Aufruf, etwa aus einer Entwicklungsumgebung, trägt diese Einstellung nicht.
7. **Neuer Lauf von `ai-harness-init`.** Er schreibt das Inventar neu und entfernt dabei die Zeile `go`. Dieser Check
   bleibt dann grün, `make pin-check` wird rot.

## Ausgabe und Ausgänge

| Exit | Bedeutung |
|---|---|
| 0 | jedes Werkzeug trägt sein Soll — kein Befund; fehlt ein `optional`-Eintrag, steht eine Warnzeile, die sagt, was ausfällt (eine Warnung ist kein Rot) |
| 1 | Umgebungs-Befund: je Werkzeug eine Zeile mit Werkzeug, Soll, Ist |
| 2 | Inventar unlesbar oder falsch geformt, oder Bash unter der Mindestversion |

`make` meldet jeden Fehler des Skripts selbst mit Exit 2; der Unterschied steht in der Ausgabe.

## Sperren

- **Bash zu alt** — der Guard steht als erster Top-Level-Befehl, vor jeder
  Funktionsdefinition und außerhalb jeder Funktion, nur mit Builtins
  (`BASH_VERSINFO`): Unterhalb der Mindestversion endet der Lauf mit einer
  Diagnose statt mit einem Syntaxfehler → eine neuere Bash in den `PATH` stellen.
- **`d-check` fehlt** → `make dcheck-fetch`.

## Bindung

`SPEC-008` · [LH-QA-13](../../spec/lastenheft.md#lh-qa-13--entwicklungsumgebung) · Inventar:
`tools/harness/environment-inventory.txt` · Soll-Quelle und Ausführungsort: [MR-001](../conventions.md#mr-001).

# MR-001 — Umgebungs-Zusage über Tool-Pin und Check, Soll als Mischform

- **Datum:** 2026-12-31
- **Geltungsbereich:** `AGENTS.md` §3.1, `tools/harness/environment-inventory.txt`, `tools/harness/pin-sources.txt`,
  `make environment-check` und `make pin-check`
- **Ersetzt-Baseline-Regel:** `modul-14-docker-harness.md`
  [§Woher das Soll kommt](../../.harness/baseline/v7.2.0/regelwerk/modul-14-docker-harness.md#woher-das-soll-kommt)
- **Adaption:** Die Baseline lässt die Wahl offen. Träger der Umgebungs-Zusage ist hier der Prüf-Weg, nicht ein
  Docker-Image, und das Soll folgt der Mischform. Wo eine Pin-Stelle besteht, gilt ihr Wert, und `make pin-check`
  vergleicht das Inventar und die installierte Version damit: Go mit `go.mod`, d-check mit `d-check.mk`. Für die übrigen
  Werkzeuge trägt das Inventar das Soll selbst. Ausführungsort ist ein Kontext ohne Docker, der Host; aufgerufen wird
  ausschließlich über `make`.
- **Begründung:** Das Produkt ist ein lokales Kommandozeilenprogramm in Go ohne Container zur Laufzeit. Go und d-check
  legt das Repo fest; bash, git, make und sha256sum bringt der Host mit, ihre Version kann das Repo nur fordern.
- **Auflösungs-Trigger:** Ein zweiter Ausführungsort kommt hinzu, zum Beispiel ein CI-Runner, oder Build und Gates
  laufen in einem gepinnten Image.

# Spezifikation — <Projektname>

**Bezug zum Lastenheft:** Diese Spezifikation präzisiert die in
`spec/lastenheft.md` formulierten Anforderungen (`LH-*`-IDs). Bei
Konflikt gewinnt das Lastenheft — präzisieren ja, erweitern nie.

**Rolle:** Technik-Stratum — fortschreibbar ohne Change Request; eine ADR darf
sie schärfen, das Lastenheft nicht. Regeln: Baseline-Regelwerk
`modul-03-spec.md` §Ziel-Form: Spezifikation.

---

## 1. Algorithmen und Datenflüsse

Regeln dieser Sektion: Tatsächlicher Code gehört in `src/`, nicht hierher.
ID-Schema `<PREFIX>-FA-<NN>.<Buchstabe>` für Verfeinerungen einzelner
Lastenheft-IDs (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Was **keine** einzelne Lastenheft-ID verfeinert,
trägt eine `SPEC-<NNN>` — siehe §2 bis §7.



### LH-FA-01.a — Algorithmus für <…>

**Eingabe:** <…>. **Ausgabe:** <…>. **Schritte:**

1. <…>
2. <…>

**Komplexität:** <O(n log n)>, **Fehlermodi:** <…>.

### LH-FA-13.a — Vergabe der Vorfall-IDs

Vorfall-IDs werden zufällig mit mindestens 122 Bit Zufall erzeugt (UUID Version 4). Ein Zähler im Datenbestand ist
nicht zulässig: Nach der Wiederherstellung einer älteren Sicherung vergäbe er IDs erneut, und ein Löschvermerk träfe
einen anderen Vorfall.

### LH-FA-13.b — Frühester Beleg für den Titel

Der früheste Beleg ist der mit dem frühesten Veröffentlichungsdatum. Belege ohne dieses Datum folgen nach allen
datierten. Bei Gleichstand entscheidet der frühere Zeitpunkt der Übernahme oder Erfassung, danach die Beleg-ID.

### LH-FA-13.c — Aufheben der Freigabesperre

Beim Aufheben berechnet das System die Zahlen der zu entfernenden Datensätze und Vorfälle neu. Weicht eine davon von
der angezeigten ab, bleibt die Sperre bestehen, und das System zeigt die neuen Zahlen zur erneuten Bestätigung an.

---

## 2. Datenstrukturen und Schemas

Regeln dieser Sektion: Jede Struktur trägt eine `SPEC-<NNN>` — eine Adresse,
keine Anforderung (Baseline-Regelwerk `grundlagen-source-precedence.md`
§ID-Schema als Klammer). Gezählt wird fortlaufend je Datei, nicht je Sektion
(Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe).



### SPEC-001 — <Datenstruktur 1>

```json
{
  "field": "type"
}
```

## 3. Defaults und Konstanten

Regeln dieser Sektion: Die ADR, die einen Wert festlegt, deklariert das
aufwärts in ihrem `Schärft:`-Feld — kein ADR-Rückzeiger hier
(Baseline-Regelwerk `grundlagen-referenz-richtung.md` §Referenz-Richtung (SDP)).
Die `SPEC-<NNN>` ist das, was ihr `Schärft:`-Feld **benennt**; ohne sie kann
eine ADR nur den ganzen Abschnitt nennen. Der Link zeigt weiter auf die
Sektion — Kennungen in Tabellenzellen haben keinen eigenen Anker, und kein
Sensor bemerkt, wenn eine umbenannt wird.



| ID | Name | Wert | Begründung |
|---|---|---|---|
| `SPEC-002` | `MAX_BATCH_SIZE` | 100 | <…> |
| `SPEC-007` | Standardabrufintervall | 60 Minuten | Vorbelegung für regelmäßig abgefragte Quellen, je Quelle änderbar; präzisiert [LH-FA-01](lastenheft.md#lh-fa-01--quellenverwaltung) und [LH-QA-02](lastenheft.md#lh-qa-02--aktualität) |
| `SPEC-010` | Sortierschlüssel bei gleichen Sortierwerten | Vorfall-ID, Meldungs-ID, Kennung; bei Bedrohungsindikatoren Typ, Wert, Quelle und Quellenidentität | Eindeutige Reihenfolge nach [LH-FA-06](lastenheft.md#lh-fa-06--recherche-und-filterung) |
| `SPEC-011` | Automatische Sicherung während der Freigabesperre | aktiv | Die 24-Stunden-Grenze gilt ab dem Start der Weboberfläche auch ohne Abruf; präzisiert [LH-QA-05](lastenheft.md#lh-qa-05--wiederherstellbarkeit) und [LH-FA-13](lastenheft.md#lh-fa-13--korrekturen-und-datenaufbewahrung) |

## 4. Fehler-Codes und Logging-Felder

Regeln dieser Sektion: Der Fehler-Code ist ein Laufzeit-Symbol, die
`SPEC-<NNN>` benennt die *Festlegung* darüber — beide stehen nebeneinander,
sonst hätte eine ADR, die die Fehlerbehandlung schärft, kein Ziel
(Baseline-Regelwerk `grundlagen-source-precedence.md` §ID-Schema als Klammer).



| ID | Code | Bedingung | Aktion |
|---|---|---|---|
| `SPEC-003` | E001 | <…> | <…> |

## 5. Metriken und Tracing-Felder

Regeln dieser Sektion: verbindliche OTel-Felder pro Span
(Baseline-Regelwerk `modul-15-observability.md`).

| ID | Span | Pflicht-Attribute | Quelle |
|---|---|---|---|
| `SPEC-004` | `<service>.<operation>` | `<feldname>`, `<feldname>` | <…> |

## 6. Externe Verträge



| ID | System | Version | Vertrag-Datei |
|---|---|---|---|
| `SPEC-005` | <…> | <…> | <Pfad> |

## 7. Festlegungen der Harness-Werkzeuge

Regeln dieser Sektion: was ein Gate, ein Prüfer, ein Hook prüft und wie er an
seinen Randformen entscheidet. Setzt das Werkzeug genau eine Anforderung durch,
steht die Festlegung als deren Verfeinerung in §1, nicht hier. Eine Randform, die nach `Accepted` der Gate-ADR
auftaucht, wird dort fortgeschrieben, wo die Festlegung des Werkzeugs steht; womit das Werkzeug selbst gedeckt ist,
steht nicht hier, sondern bei ihm (Baseline-Regelwerk
`grundlagen-referenz-richtung.md` §Spec-Straten).

| ID | Werkzeug | Festlegung |
|---|---|---|
| `SPEC-006` | `make <target>` | <was als Treffer gilt / wie eine Randform entschieden ist> |
| `SPEC-008` | `make environment-check` | Setzt [LH-QA-13](lastenheft.md#lh-qa-13--entwicklungsumgebung) durch. Vier Prüfformen je Werkzeug: *exakt* (ganze Versionsnummer gleich), *Mindestversion* (segmentweise numerisch verglichen), *Fähigkeit* (Probe des Skripts), *Anwesenheit*. Fehlt ein Pflicht-Werkzeug oder weicht es ab, ist der Lauf rot; bei einem optionalen ist es eine Warnung. Ein unlesbares oder falsch geformtes Inventar ist rot. |
| `SPEC-009` | `make pin-check` | Setzt [LH-QA-13](lastenheft.md#lh-qa-13--entwicklungsumgebung) durch. Je Werkzeug mit Pin-Stelle müssen Pin, Soll im Inventar und installierte Version genau übereinstimmen. Rot ist auch: Pin-Stelle fehlt oder trifft nicht genau einmal, Werkzeug mit Pin-Stelle steht nicht im Inventar, abgeleitetes Soll ohne Pin-Stelle. Der Lauf gibt je Werkzeug Soll und Ist aus. |

## 8. Historie

Regeln dieser Sektion: **kein ADR- und kein Slice-Verweis.** Die Decken-Regel
gilt für alle drei Spec-Straten, auch hier — welche ADR eine Festlegung
schärft, deklariert die ADR aufwärts in ihrem `Schärft:`-Feld
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Spezifikation).

| Datum | Änderung |
|---|---|
| YYYY-MM-DD | Initial |

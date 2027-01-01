# Lastenheft — Cyber Threat Intelligence Monitoring

**Version:** 0.1.0  
**Status:** Accepted  
**Autor:** ChatGPT (Entwurf für den Auftraggeber), **Datum:** 2026-12-31.

---

## 1. Zweck und Geltungsbereich

Das System sammelt öffentlich verfügbare oder rechtmäßig zugängliche Informationen über Cyberangriffe, Ransomware,
Sicherheitslücken und Bedrohungsindikatoren aus maschinell abfragbaren Quellen. Es stellt diese zentral, recherchierbar
und nachvollziehbar bereit, damit Anwender aktuelle Bedrohungen erkennen und historische Entwicklungen auswerten können.
Der geografische Fokus ist weltweit mit besonderer Filtermöglichkeit für Deutschland.

Zum System gehören Quellenabfrage, Datenaufbereitung, dauerhafte Speicherung, Recherche, Auswertung, Export, Verwaltung
der Quellenzugänge und Überwachung der Datenaktualität sowie eine browserbasierte Benutzeroberfläche für die
interaktiven Funktionen. Der Betreiber entscheidet unabhängig je verfügbarer Quelle, ob sie verwendet wird; keine
einzelne Quelle ist für den Grundbetrieb zwingend. Die Anwendung dient der defensiven Informationsgewinnung; sie
garantiert weder vollständige Erfassung aller Angriffe noch deren unabhängige Bestätigung.

Das System ist eine lokale Anwendung für einen Einzelplatz: ein Kommandozeilenprogramm, das bei Bedarf eine
Weboberfläche auf demselben Rechner bereitstellt. Es ist kein Dienst: Der Anwender startet und beendet es, und nur
solange es läuft, ruft es Quellen ab und ist die Weboberfläche erreichbar. Es gibt weder Anmeldung noch Rollentrennung;
wer das Programm auf dem Rechner bedient, kann alle Funktionen nutzen. „Anwender“ und „Betreiber“ bezeichnen Aufgaben,
keine unterschiedlichen Rechte. Hat der Rechner mehrere Betriebssystemkonten, kann jedes davon die laufende Oberfläche
bedienen; das folgt aus dem Verzicht auf eine Anmeldung.

## 2. Stakeholder

| Stakeholder | Rolle | Erwartung |
|---|---|---|
| Auftraggeber | Fachlicher Entscheider | Nachvollziehbares, aktuelles Lagebild |
| Sicherheitsinteressierte / Analysten | Anwender | Gezielte Recherche und statistische Auswertung |
| Softwareentwickler | Integrator | Maschinenlesbarer Zugriff und reproduzierbare Ergebnisse |
| Betreiber | Betrieb | Kontrollierbare Kosten, sichere Konfiguration und Fehlerdiagnose |

## 3. Funktionale Anforderungen

Regeln dieser Sektion: ID-Schema `LH-FA-<NN>` — mit Bereichssegment `LH-FA-<BEREICH>-<NNN>`, wenn dein Repo den Zählraum
je Sub-Area führt (Baseline-Regelwerk `grundlagen-source-precedence.md` §Vergabe). Das Präfix ist im ganzen Repo
dasselbe und taucht in Make-Target-Kommentaren, ADRs und Commits wieder auf (Baseline-Regelwerk
`grundlagen-source-precedence.md` §ID-Schema als Klammer). Jede Anforderung trägt drei Pfade — Happy · Boundary ·
Negative — plus Out-of-Scope (Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium). Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird **nicht gelöscht**, sondern trägt den Vermerk *zurückgezogen* im Titel; die Nummer
bleibt vergeben (Baseline-Regelwerk `grundlagen-source-precedence.md` §Spec-Stratifizierung).

Ein Pfad kann mehrere Szenarien enthalten; jedes Szenario steht in einem eigenen Punkt.

### LH-FA-01 — Quellenverwaltung

**Beschreibung:** Das System muss Datenquellen einzeln aktivieren, deaktivieren und konfigurieren können. Je Quelle sind
konfigurierbar: Abrufart (API, automatisierter Export oder manueller Dateiimport), soweit LH-RB-02 mehrere für die
Quelle vorsieht, Beginn des Datenausschnitts nach LH-FA-02, bei GDELT die Themenauswahl nach LH-RB-02, Abrufintervall
bei regelmäßig abgefragten Quellen, erforderliche Zugangsdaten nach LH-FA-15, freigegebene Nutzungsarten nach LH-RB-03,
Kostenangabe und Kostenfreigabe nach LH-QA-08, Aufbewahrungsfrist nach LH-FA-13 und bei manuellen Quellen eine
Aktualitätsfrist nach LH-QA-02. Der Betreiber wählt die Quellen selbst und bestätigt vor Nutzung die erforderlichen
Berechtigungen und gegebenenfalls Kostenfreigaben. Neue Installationen beginnen ohne aktivierte externe Quellen. Eine
deaktivierte Quelle nimmt keine neuen Daten auf, weder durch geplanten oder manuellen Abruf noch durch Dateiimport.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine gültig konfigurierte Quelle, when sie aktiviert wird, then wird sie für den nächsten Abruf
  berücksichtigt.
- **Happy Path:** Given eine aktivierte Quelle, when ein manueller Abruf angefordert wird, then wird er unabhängig vom
  Zeitplan unter Einhaltung der Quoten eingeplant und protokolliert.
- **Boundary:** Given eine deaktivierte Quelle mit historischen Daten, when ein Abrufzyklus startet, then bleiben
  zulässig gespeicherte historische Daten erhalten, die Quelle wird nicht abgefragt und andere aktivierte Quellen
  arbeiten unabhängig weiter.
- **Boundary:** Given alle Quellen sind deaktiviert, when ein Anwender das System nutzt, then bleiben Recherche,
  Konfiguration und Betriebsübersicht nutzbar und die fehlende Abdeckung wird angezeigt.
- **Boundary:** Given ein unvollständiger Quellenentwurf, when er gespeichert wird, then wird er deaktiviert
  gespeichert.
- **Negative:** Given ein ungültiges Intervall, fehlende erforderliche Zugangsdaten, einen abgelehnten Zugang oder
  fehlende Betreiberbestätigung, when die Aktivierung oder ein manueller Abruf angefordert wird, then wird die Aktion
  mit verständlicher Fehlermeldung abgelehnt.
- **Negative:** Given eine deaktivierte Quelle, when ein manueller Abruf oder Dateiimport angefordert wird, then wird er
  mit Hinweis auf die Deaktivierung abgelehnt.

**Out-of-Scope:** Automatische Entdeckung beliebiger neuer Quellen.

---

### LH-FA-02 — Automatisierter Datenimport

**Beschreibung:** Das System muss strukturierte Daten regelmäßig und auf Anforderung importieren. Regelmäßige Abrufe
erfolgen nur, solange die Weboberfläche nach LH-FA-17 gestartet ist. Für die Quellen, bei denen LH-RB-02 den manuellen
Dateiimport vorsieht, müssen auch zulässige strukturierte Dateien importierbar sein. Neue oder geänderte Datensätze
müssen übernommen werden; unveränderte Datensätze dürfen nicht vervielfacht werden und zählen als gültig verarbeitet.

**Fälligkeit:** Eine aktivierte, regelmäßig abgefragte Quelle ist fällig, wenn seit dem Beginn ihres letzten Versuchs
das Abrufintervall abgelaufen ist oder noch kein Versuch stattfand. Als Versuch zählt jeder geplante, manuelle oder
einmalige Abruf; ein unterbrochener Lauf zählt nicht, die Quelle bleibt fällig. Beim Start der Weboberfläche wird jede
fällige Quelle genau einmal abgerufen, sobald ihre Quoten und Wartefristen es zulassen und keine Freigabesperre nach
LH-FA-13 besteht. Nach einem gescheiterten Lauf folgt der nächste automatische Lauf erst bei erneuter Fälligkeit. Quoten
und Wartefristen der Quelle gelten für jede Anfrage, auch bei Wiederholungen innerhalb eines Laufs und über einen
Neustart des Programms hinweg. Nach einem unterbrochenen Lauf werden bereits vollständig übernommene Teilabrufe nicht
erneut angefordert, soweit die Quelle Teilabrufe anbietet und danach auch alle seit Beginn des unterbrochenen Laufs
hinzugekommenen oder geänderten Datensätze übernommen sind; andernfalls beginnt der Abruf von vorn.

**Datenausschnitt:** Vorfälle und Nachrichtenmeldungen werden ab einem je Quelle einstellbaren Beginn übernommen;
Vorgabe sind zwölf Monate vor der ersten Aktivierung der Quelle. Maßgeblich ist das Veröffentlichungsdatum des
Datensatzes; Datensätze ohne dieses Datum werden übernommen. Das gilt auch für Dateiimporte; ausgelassene Datensätze
werden gezählt. Verlegt der Betreiber den Beginn zurück oder erweitert er die Themenauswahl, lädt der nächste Abruf die
fehlenden Datensätze nach, soweit die Quelle sie bereitstellt; reicht ihr Angebot nicht bis zum Beginn zurück, wird das
angezeigt. Bei manuellen Quellen wirkt die Änderung beim nächsten Dateiimport. Ein später gelegter Beginn oder eine
engere Themenauswahl löscht keine vorhandenen Daten; deren Korrekturen und Rücknahmen werden weiterhin übernommen,
soweit die Quelle sie bereitstellt. Schwachstellen und Bedrohungsindikatoren werden ohne zeitliche Grenze übernommen,
soweit die Quelle sie bereitstellt.

Ein Lauf endet mit genau einem Ergebnis:

- **erfolgreich:** Alle gelieferten Datensätze wurden verarbeitet und waren gültig, oder die gültige Antwort war leer.
- **teilweise erfolgreich:** Mindestens ein gelieferter Datensatz war gültig, aber andere waren fehlerhaft oder der Lauf
  brach bei laufendem Programm vorzeitig ab. Gültige Datensätze bleiben erhalten, fehlerhafte werden gezählt.
- **fehlgeschlagen:** Die Antwort blieb aus oder war als Ganzes nicht lesbar, oder kein gelieferter Datensatz war
  gültig.
- **unterbrochen:** Das Programm endete während des Laufs, gleich ob durch Beenden, Absturz oder Stromausfall. Dieses
  Ergebnis hat Vorrang vor den übrigen. Bereits übernommene gültige Datensätze bleiben erhalten.

Ein Lauf ist **vollständig durchlaufen**, wenn die Antwort lesbar war und alle gelieferten Datensätze verarbeitet
wurden, unabhängig davon, ob sie gültig waren. Nach einem nicht vollständig durchlaufenen Lauf darf ein erneuter Abruf
keine Daten überspringen.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine erreichbare Quelle mit neuen Datensätzen, when ein Abruf erfolgreich endet, then sind diese
  recherchierbar und der Abrufstatus ist gespeichert.
- **Boundary:** Given eine leere gültige Antwort oder eine gültige Exportdatei ohne neue Datensätze, when der Import
  endet, then gilt er als erfolgreich ohne neue Datensätze.
- **Boundary:** Given eine Antwort oder Datei mit einem gültigen und einem ungültigen Datensatz, when sie verarbeitet
  wird, then wird der gültige übernommen, der ungültige gezählt und der Lauf als teilweise erfolgreich und vollständig
  durchlaufen ausgewiesen.
- **Boundary:** Given eine lesbare Antwort, die nur einen fehlerhaften Datensatz enthält, when sie verarbeitet wird,
  then ist der Lauf fehlgeschlagen, aber vollständig durchlaufen, und der fehlerhafte Datensatz wird gezählt.
- **Boundary:** Given ein nach der Hälfte der Datensätze abgebrochener Lauf, auch durch Beenden des Programms, when die
  Quelle erneut abgerufen wird, then sind danach alle gelieferten gültigen Datensätze genau einmal vorhanden.
- **Boundary:** Given eine aktivierte Quelle mit einem Intervall von 60 Minuten und ein seit drei Tagen beendetes
  Programm, when die Weboberfläche gestartet wird, then wird die Quelle einmal abgerufen, nicht für jedes versäumte
  Intervall.
- **Boundary:** Given eine Vorfallquelle mit dem vorgegebenen Beginn, when sie einen vor 13 Monaten und einen vor elf
  Monaten veröffentlichten Vorfall am Tag der ersten Aktivierung liefert, then wird nur der jüngere übernommen und der
  ältere als ausgelassen gezählt.
- **Boundary:** Given eine Quelle mit einem Intervall von 24 Stunden, when ihr Abruf nach einer Minute scheitert, then
  beginnt der nächste automatische Abruf 24 Stunden nach dem Beginn des gescheiterten.
- **Boundary:** Given eine Quelle mit einem Intervall von 24 Stunden und ein durch Beenden des Programms unterbrochener
  Abruf, when die Weboberfläche fünf Minuten später gestartet wird, then wird die Quelle erneut abgerufen, soweit ihre
  Quote es zulässt.
- **Boundary:** Given eine Quelle, die einen Abruf je Tag erlaubt, und ein unterbrochener Abruf, when die Weboberfläche
  am selben Tag erneut gestartet wird, then erfolgt keine weitere Anfrage, bis die Quote es zulässt.
- **Boundary:** Given eine Quelle, die Teilabrufe und eine Abfrage nach Änderungen anbietet, und eine nach der Hälfte
  der Teilabrufe unterbrochene Erstübernahme, when sie fortgesetzt wird, then werden von den bereits vollständig
  übernommenen Teilabrufen nur inzwischen hinzugekommene oder geänderte Datensätze angefordert, und danach fehlt keiner.
- **Boundary:** Given eine Vorfallquelle, deren Beginn um zwölf Monate zurückverlegt wird und deren Angebot nur sechs
  dieser Monate abdeckt, when der nächste Abruf endet, then sind die Vorfälle dieser sechs Monate nachgeladen und die
  fehlende Abdeckung bis zum Beginn wird angezeigt.
- **Boundary:** Given eine GDELT-Themenauswahl, when der Betreiber sie erweitert, then lädt der nächste Abruf die
  dadurch hinzukommenden Meldungen ab dem eingestellten Beginn nach, soweit die Quelle sie bereitstellt.
- **Boundary:** Given ein vorhandener Vorfall vor einem später gelegten Beginn, when die Quelle ihn zurückzieht, then
  wird die Rücknahme übernommen und der Vorfall nicht als ausgelassen gezählt.
- **Negative:** Given Timeout, Rate-Limit oder ungültiges Antwortformat, when ein Abruf scheitert, then bleiben
  vorhandene Daten erhalten, der Fehler wird erfasst und andere Quellen werden weiter verarbeitet.
- **Negative:** Given eine Datei, die als Ganzes nicht lesbar ist oder nicht dem erwarteten Format entspricht, when sie
  importiert wird, then wird sie ohne Änderung vorhandener Daten abgelehnt.

**Out-of-Scope:** Umgehung von Zugriffsbeschränkungen oder Rate-Limits.

---

### LH-FA-03 — Einheitliche Datenaufbereitung

**Beschreibung:** Das System muss Nachrichtenmeldungen, Vorfälle, Schwachstellen und Bedrohungsindikatoren getrennt
klassifizieren. Die Datenklasse folgt aus der Quelle: Strukturierte Vorfallquellen erzeugen Vorfälle automatisch,
Nachrichtenquellen erzeugen ausschließlich Nachrichtenmeldungen. Aus einer Nachrichtenmeldung entsteht kein Vorfall ohne
Entscheidung eines Betreibers. Betreiber müssen eine Nachrichtenmeldung mit einem bestehenden Vorfall verknüpfen, aus
ihr einen neuen Vorfall anlegen und eine Verknüpfung wieder lösen können. Eine Verknüpfung lässt sich nur lösen, wenn
dem Vorfall danach mindestens eine Quellenmeldung oder verknüpfte Nachrichtenmeldung bleibt, auch eine zurückgezogene;
ein irrtümlich angelegter Vorfall wird nach LH-FA-13 gelöscht. Von Hand erfasste Belege lassen sich jederzeit entfernen.
Nachrichtenmeldungen werden nicht als Vorfälle gezählt.

Beim Anlegen eines Vorfalls aus einer Nachrichtenmeldung übernimmt das System Titel, Quellenlink und
Veröffentlichungsdatum. Die übrigen Felder kann der Betreiber beim Anlegen oder später eintragen; seine Angaben sind als
solche erkennbar, nicht ausgefüllte Felder bleiben unbekannt. Den Anfangsstatus regelt LH-FA-05.

Vorfälle enthalten, soweit verfügbar, Titel, Organisation, Länder, Branchen, Angriffstypen, mutmaßliche Akteure,
Ereignisdatum, Veröffentlichungsdatum und Quellenreferenz. Länder, Branchen und Angriffstypen werden auf gemeinsame,
dokumentierte Wertelisten abgebildet, nach denen gefiltert und gruppiert wird. Der Originalwert der Quelle bleibt
sichtbar; ein nicht zuordenbarer Wert wird als nicht zugeordnet ausgewiesen. Ursprüngliche Datenherkunft und
erforderliche Quellenhinweise bleiben auch bei normalisierten Daten nachvollziehbar. Abrufzeit und fehlende Werte müssen
eindeutig erkennbar sein.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein vollständiger Datensatz einer strukturierten Vorfallquelle, when er importiert wird, then
  entsteht ein Vorfall, dessen gelieferte Felder recherchierbar sind.
- **Happy Path:** Given eine Nachrichtenmeldung und ein bestehender Vorfall, when ein Betreiber beide verknüpft, then
  erscheint die Meldung als Quellenbeleg des Vorfalls und die Entscheidung wird mit Zeitpunkt protokolliert.
- **Happy Path:** Given eine Nachrichtenmeldung ohne passenden Vorfall, when ein Betreiber daraus einen Vorfall anlegt
  und Organisation und Land einträgt, then enthält der Vorfall diese Angaben sowie Titel, Link und
  Veröffentlichungsdatum der Meldung, und die Meldung ist sein Quellenbeleg.
- **Boundary:** Given zwei Quellen, die dieselbe Branche als „Healthcare“ und „Gesundheitswesen“ bezeichnen, when nach
  dieser Branche gefiltert wird, then erscheinen die Vorfälle beider Quellen und die Originalwerte bleiben sichtbar.
- **Boundary:** Given ein Vorfall ohne bekanntes Ereignisdatum oder Land, when er importiert wird, then werden diese
  Werte als unbekannt dargestellt, nicht geschätzt.
- **Boundary:** Given eine importierte Nachrichtenmeldung, die einen Angriff beschreibt, when kein Betreiber sie
  zuordnet, then bleibt sie ausschließlich eine Nachrichtenmeldung.
- **Boundary:** Given ein zurückgezogener Vorfall, mit dem irrtümlich eine nicht zurückgezogene Nachrichtenmeldung
  verknüpft wurde, when ein Betreiber die Verknüpfung löst, then gilt der Vorfall wieder als zurückgezogen und die
  Meldung bleibt als Nachrichtenmeldung bestehen.
- **Negative:** Given ein Vorfall, dessen Quellenbelege eine verknüpfte Nachrichtenmeldung und ein von Hand erfasster
  Beleg sind, when ein Betreiber die Verknüpfung lösen will, then wird das mit Hinweis auf die Löschung nach LH-FA-13
  abgelehnt.
- **Negative:** Given ein Datensatz ohne verwertbare Identität oder Quellenbezug, when er verarbeitet wird, then wird er
  als fehlerhaft protokolliert und nicht als gültiger Vorfall veröffentlicht.

**Out-of-Scope:** Automatische Erfindung fehlender Fakten; automatische Ableitung von Vorfällen aus Nachrichtentexten.

---

### LH-FA-04 — Dubletten und Quellenbelege

**Beschreibung:** Wiederholte Meldungen derselben Quelle müssen zusammengeführt werden. Quellenübergreifende
Übereinstimmungen müssen als mögliche Dubletten erkennbar sein. Zwei Vorfälle verschiedener Quellen sind mögliche
Dubletten, wenn beide folgenden Bedingungen erfüllt sind:

- Die Organisationsnamen sind gleich, nachdem Groß- und Kleinschreibung, Satzzeichen, mehrfache Leerzeichen und
  Rechtsformzusätze entfernt wurden. Fehlende oder danach leere Namen gelten nie als gleich.
- Die Ereignisdaten liegen höchstens 30 Kalendertage auseinander. Fehlt eines davon, gelten für beide die
  Veröffentlichungsdaten; fehlt auch davon eines, gilt die Bedingung als erfüllt.

Vorfälle verschiedener Quellen werden nur durch dokumentierte Entscheidung eines Betreibers zusammengeführt. Die
Zusammenführung ist umkehrbar und erhält alle Quellenbelege. Wird sie rückgängig gemacht, erhält jeder Vorfall Status
und Belege von vor der Zusammenführung zurück, soweit sie noch vorhanden sind. Später hinzugekommene Belege ordnet der
Betreiber dabei einem der Vorfälle zu, und beide werden zur erneuten Bewertung gekennzeichnet. Der Betreiber kann
stattdessen festhalten, dass zwei Vorfälle keine Dubletten sind. Die Markierung dieses Paares entfällt dann und entsteht
erst wieder, wenn er die Entscheidung widerruft. Beide Entscheidungen werden mit Zeitpunkt protokolliert.

Schwachstellen mit derselben Kennung aus verschiedenen Quellen führt das System automatisch zusammen. Dasselbe gilt für
Kennungen, die eine Quelle ausdrücklich als CVE-/OSV-Aliasse dokumentiert; bloße Namensähnlichkeit reicht nicht aus.
Über einen Alias bleiben Schwachstellen nur zusammengeführt, solange ein vorhandener, nicht zurückgezogener Datensatz
ihn dokumentiert. Entfällt das durch Rücknahme, Korrektur, Löschung oder Fristablauf, werden sie wieder getrennt. Ein
zurückgezogener Datensatz bleibt allen Schwachstellen zugeordnet, die er verband, und über seine Kennungen auffindbar.
Alle Kennungen, Quellenbelege und abweichenden Angaben bleiben sichtbar, und die Schwachstelle zählt einmal.

**Akzeptanzkriterien:**

- **Happy Path:** Given zwei Meldungen mit derselben stabilen Quellenidentität, when beide importiert werden, then
  existiert nur ein aktueller Quelldatensatz.
- **Happy Path:** Given ein dokumentierter CVE-/OSV-Alias, when nach einer der beiden Kennungen gesucht wird, then ist
  die Schwachstelle unter beiden Kennungen auffindbar.
- **Happy Path:** Given dieselbe CVE aus NVD und CISA KEV, when beide importiert sind, then gibt es ohne Zutun des
  Betreibers eine Schwachstelle mit beiden Quellenbelegen, die einmal zählt.
- **Boundary:** Given zwei Vorfälle verschiedener Quellen zu „Muster GmbH“ und „MUSTER“ mit Ereignisdaten im Abstand von
  30 Tagen, when sie verarbeitet werden, then bleiben sie getrennt und werden als mögliche Dubletten markiert.
- **Boundary:** Given dieselben Vorfälle mit Ereignisdaten im Abstand von 31 Tagen, when sie verarbeitet werden, then
  werden sie nicht als mögliche Dubletten markiert.
- **Boundary:** Given zwei Vorfälle verschiedener Quellen ohne Organisationsnamen mit gleichem Ereignisdatum, when sie
  verarbeitet werden, then werden sie nicht als mögliche Dubletten markiert.
- **Boundary:** Given zwei Vorfälle verschiedener Quellen mit gleichem Organisationsnamen ohne Ereignis- und
  Veröffentlichungsdaten, when sie verarbeitet werden, then werden sie als mögliche Dubletten markiert.
- **Boundary:** Given zwei als mögliche Dubletten markierte Vorfälle, when ein Betreiber sie als „keine Dublette“
  einstuft und beide Quellen ihre Meldungen erneut liefern, then bleiben sie ohne Markierung getrennt.
- **Boundary:** Given eine irrtümliche Zusammenführung, when ein Betreiber sie rückgängig macht, then bestehen beide
  Vorfälle wieder getrennt mit ihren früheren Status und allen Quellenbelegen und sind zur erneuten Bewertung
  gekennzeichnet.
- **Boundary:** Given eine Zusammenführung, nach der ein weiterer Beleg hinzukam, when ein Betreiber sie rückgängig
  macht, then muss er diesen Beleg einem der beiden Vorfälle zuordnen und der Beleg erscheint danach nur dort.
- **Boundary:** Given zwei CVE aus NVD, die nur ein OSV-Datensatz als Aliasse verbindet, when OSV ihn zurückzieht, then
  bestehen zwei Schwachstellen, die einzeln zählen und den zurückgezogenen Datensatz jeweils gekennzeichnet zeigen.
- **Boundary:** Given dieselben zwei CVE, when OSV stattdessen den Alias auf eine davon per Korrektur streicht, then
  bestehen zwei Schwachstellen und der OSV-Datensatz gehört nur noch zu der weiterhin genannten.
- **Negative:** Given widersprüchliche Angaben zweier Quellen, when sie einem Vorfall zugeordnet werden, then bleiben
  beide Aussagen nachvollziehbar und der Konflikt wird sichtbar.

**Out-of-Scope:** Garantiert fehlerfreie automatische Identitätsauflösung.

---

### LH-FA-05 — Evidenz und Verifizierungsstatus

**Beschreibung:** Jeder Vorfall trägt genau einen Verifizierungsstatus mit Begründung und Quellenbeleg:

- **bestätigt:** Eine betroffene Organisation oder zuständige Behörde bestätigt den konkreten Vorfall ausdrücklich.
- **berichtet:** Es liegt unabhängige Berichterstattung vor, aber keine Bestätigung.
- **behauptet:** Es liegt ausschließlich die Behauptung eines Akteurs vor, auch wenn andere sie wiederholen.
- **unbekannt:** Es liegt keine klassifizierbare Evidenz vor.

Berichterstattung ist unabhängig, wenn sie nicht vom Akteur stammt und den Vorfall auf mindestens einen Beleg stützt,
der nicht auf die Behauptung des Akteurs zurückgeht.

Den Anfangsstatus vergibt das System beim Import nach einer festen, dokumentierten und einsehbaren Regel je Quelle
(LH-RB-02). Legt ein Betreiber einen Vorfall aus einer Nachrichtenmeldung an, ist der Anfangsstatus unbekannt, sofern er
nicht mit Begründung einen anderen wählt. Jede spätere Statusänderung entscheidet ein Betreiber; ausgenommen ist die
automatische Kennzeichnung zurückgezogener Vorfälle. Beim Zusammenführen von Vorfällen legt der Betreiber den Status
fest. Frühere Status bleiben nachvollziehbar, Widersprüche werden zusätzlich ausgewiesen.

Quellenbelege eines Vorfalls sind seine Quellenmeldungen, verknüpfte Nachrichtenmeldungen und Belege, die der Betreiber
von Hand erfasst. Ein von Hand erfasster Beleg besteht aus Link, Titel, Herausgeber und Veröffentlichungsdatum, ist als
solcher gekennzeichnet und kann geändert und entfernt werden; das System ruft den Link nicht ab. Beim Wechsel zu
bestätigt benennt der Betreiber den Beleg, der die ausdrückliche Bestätigung enthält. Das System prüft, dass ein Beleg
benannt ist, nicht dessen Inhalt.

Zieht eine Quelle ihre Meldung zurück oder entfällt ein Beleg und verbleiben andere nicht zurückgezogene Quellenbelege,
wird der Vorfall zur erneuten Bewertung durch einen Betreiber gekennzeichnet und behält bis dahin seinen Status. Die
Kennzeichnung endet, wenn der Betreiber die Bewertung abschließt und den Status dabei bestätigt oder ändert; der
Abschluss wird protokolliert und lässt sich widerrufen. Sind alle vorhandenen Quellenbelege zurückgezogen, kennzeichnet
das System den Vorfall als **zurückgezogen**, gleich wodurch dieser Zustand entstand. Diese Kennzeichnung besteht
zusätzlich zum letzten Verifizierungsstatus und entfällt, sobald wieder ein nicht zurückgezogener Quellenbeleg vorhanden
ist, sei es durch einen neuen Beleg oder weil die Quelle ihre Rücknahme aufhebt.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine Behauptung einer Ransomware-Gruppe aus einer Quelle mit der Regel „behauptet“, when sie
  importiert wird, then erscheint der Vorfall als behauptet mit Quellenbezug.
- **Happy Path:** Given ein Vorfall und eine Bestätigung auf der Website der betroffenen Organisation, when ein
  Betreiber sie von Hand als Beleg erfasst, benennt und den Status auf bestätigt setzt, then wird er mit Beleg,
  Begründung und Zeitpunkt gespeichert.
- **Boundary:** Given ein behaupteter Vorfall, when ein Betreiber unabhängige Berichterstattung ohne Bestätigung
  verknüpft und den Status auf berichtet setzt, then gilt der Vorfall als berichtet und der frühere Status bleibt
  einsehbar.
- **Boundary:** Given ein Vorfall mit einem einzigen Quellenbeleg, when die Quelle ihn zurückzieht, then wird der
  Vorfall als zurückgezogen gekennzeichnet.
- **Boundary:** Given ein Vorfall mit zwei Quellenbelegen, when eine Quelle ihren zurückzieht, then behält der Vorfall
  seinen Status und wird zur erneuten Bewertung gekennzeichnet.
- **Boundary:** Given ein Vorfall mit einem zurückgezogenen und einem gültigen Quellenbeleg, when für den gültigen die
  Aufbewahrungsfrist abläuft, then wird der Vorfall als zurückgezogen gekennzeichnet.
- **Boundary:** Given ein zurückgezogener Vorfall, when die Quelle ihre Meldung wieder als gültig liefert, then entfällt
  die Kennzeichnung als zurückgezogen und der Verifizierungsstatus bleibt unverändert.
- **Boundary:** Given ein zur erneuten Bewertung gekennzeichneter Vorfall, when ein Betreiber die Bewertung ohne
  Statusänderung abschließt, then entfällt die Kennzeichnung und der Abschluss ist mit Zeitpunkt protokolliert.
- **Boundary:** Given eine Nachrichtenmeldung, when ein Betreiber daraus ohne Statuswahl einen Vorfall anlegt, then ist
  dessen Status unbekannt.
- **Negative:** Given ein behaupteter Vorfall mit der Meldung einer Ransomware-Quelle, when ein Betreiber den Status auf
  bestätigt setzt, ohne den Beleg mit der Bestätigung zu benennen, then wird der Wechsel abgelehnt.
- **Negative:** Given ein behaupteter Vorfall, when eine weitere Meldung importiert oder verknüpft wird, then ändert
  sich der Status dadurch nicht automatisch.

**Out-of-Scope:** Forensische Untersuchung der betroffenen Systeme; automatische inhaltliche Bewertung der
Unabhängigkeit.

---

### LH-FA-06 — Recherche und Filterung

**Beschreibung:** Anwender müssen Vorfälle nach Freitext, Zeitraum, Land, Branche, Angriffstyp, Akteur, Quelle,
Verifizierungsstatus und Kennzeichnung (mögliche Dublette, zur erneuten Bewertung, zurückgezogen) filtern und sortieren
können. Für die Filterung gelten folgende Regeln:

- **Freitext** durchsucht Titel, Organisation und Akteur ohne Unterscheidung von Groß- und Kleinschreibung und findet
  auch Wortteile.
- **Kombination:** Filter unterschiedlicher Felder werden mit UND kombiniert, mehrere Werte desselben Feldes mit ODER.
- **Zeitraum:** Ereignis- und Veröffentlichungszeitraum sind getrennt auswählbar. Datumsgrenzen sind einschließlich des
  gewählten Kalendertags. „Letzte n Tage“ umfasst den heutigen und die n − 1 vorhergehenden Kalendertage.
- **Veröffentlichungsdatum eines Vorfalls** ist das früheste bekannte Veröffentlichungsdatum seiner nicht
  zurückgezogenen Quellenbelege nach LH-FA-05, also auch verknüpfter Nachrichtenmeldungen. Ist von diesen kein Datum
  bekannt oder der Vorfall zurückgezogen, gilt das früheste aller Quellenbelege; stammt es bei einem nicht
  zurückgezogenen Vorfall aus einem zurückgezogenen Beleg, wird es so gekennzeichnet.
- **Zeitzone:** Kalendertage beziehen sich auf die vom Betreiber systemweit eingestellte und in der Oberfläche
  angezeigte Zeitzone; Ausgangswert ist die Zeitzone des Rechners. Reine Datumsangaben gelten ohne Umrechnung für den
  genannten Kalendertag.
- **Ungenaue Daten:** Ein nur auf Monat oder Jahr genaues Datum erfüllt einen Zeitfilter, wenn es sich mit dem Zeitraum
  überschneidet, und wird ungenau angezeigt. Für Reihenfolge und Abstände zählt sein erster Tag.
- **Unbekannte Daten** werden bei Zeitfiltern ausgeschlossen und sind separat auswählbar.
- **Zurückgezogene** Einträge sind standardmäßig ausgeblendet und zuschaltbar; die Zahl dadurch ausgeblendeter Treffer
  wird genannt.
- **Sortierung:** Auch bei gleichen Sortierwerten ist die Reihenfolge eindeutig und bei unverändertem Datenbestand immer
  dieselbe.

**Akzeptanzkriterien:**

- **Happy Path:** Given Vorfälle aus mehreren Ländern, when Deutschland und die letzten sieben Veröffentlichungstage
  gewählt werden, then erscheinen nur Vorfälle mit Land Deutschland, deren Veröffentlichungsdatum auf heute oder einen
  der sechs vorhergehenden Kalendertage fällt, in der gewählten Sortierung.
- **Boundary:** Given ein Vorfall mit Quellenmeldungen vom 1. und 10. März, when nach dem Veröffentlichungszeitraum 5.
  bis 15. März gefiltert wird, then erscheint er nicht; beim Zeitraum 1. bis 5. März erscheint er.
- **Boundary:** Given ein Vorfall mit einer Quellenmeldung vom 10. März und einer verknüpften Nachrichtenmeldung vom 1.
  März, when er angezeigt wird, then ist sein Veröffentlichungsdatum der 1. März.
- **Boundary:** Given ein Vorfall mit einer zurückgezogenen Quellenmeldung vom 10. März und einer gültigen
  Nachrichtenmeldung ohne Datum, when er angezeigt wird, then ist sein Veröffentlichungsdatum der 10. März.
- **Boundary:** Given ein Vorfall mit dem Ereignisdatum „März 2026“, when nach dem Ereigniszeitraum 20. März bis 5.
  April 2026 gefiltert wird, then erscheint er mit der Angabe „März 2026“.
- **Boundary:** Given ein passender zurückgezogener Vorfall, when ohne Zuschaltung gesucht wird, then erscheint er nicht
  und ein ausgeblendeter Treffer wird genannt.
- **Boundary:** Given keine passenden Vorfälle, when gesucht wird, then erscheint eine leere Ergebnisliste mit
  entsprechendem Hinweis.
- **Negative:** Given ein Enddatum vor dem Startdatum, when gesucht wird, then wird die Abfrage mit verständlichem
  Fehler abgelehnt.

**Out-of-Scope:** Suche in nicht importierten privaten Datenbeständen.

---

### LH-FA-07 — Detailansicht

**Beschreibung:** Jeder Vorfall muss mit verfügbaren Metadaten, Status, Statusverlauf, Kennzeichnungen, Zeitangaben,
Quellenlinks, erforderlichen Anbieterhinweisen und gegebenenfalls widersprüchlichen Angaben angezeigt werden. Die
Veröffentlichungsdaten der einzelnen Quellenbelege bleiben sichtbar.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein vorhandener Vorfall, when er geöffnet wird, then sind seine Daten und Belege sichtbar.
- **Boundary:** Given eine nicht mehr erreichbare Originalquelle, when der Vorfall geöffnet wird, then bleiben
  gespeicherte zulässige Metadaten und Quellenreferenz sichtbar.
- **Negative:** Given eine unbekannte Vorfall-ID, when sie aufgerufen wird, then wird ein Nicht-gefunden-Fehler
  ausgegeben.

**Out-of-Scope:** Archivierung vollständiger fremder Presseartikel.

---

### LH-FA-08 — Lagebild und Statistik

**Beschreibung:** Das System muss zeitliche Entwicklungen und Verteilungen nach Land, Angriffstyp, Branche und Akteur
darstellen. Zählgrundlage, Zeitraum, Statusfilter und Datenstand müssen sichtbar sein. Gezählt werden eindeutige
Vorfall-IDs, nicht Quellenmeldungen; mögliche Dubletten bleiben bis zur bestätigten Zusammenführung getrennt und werden
als solche ausgewiesen. Nachrichtenmeldungen, Schwachstellen und Bedrohungsindikatoren werden separat gezählt. Als
zurückgezogen gekennzeichnete Einträge aller Datenklassen werden standardmäßig ausgeschlossen und sind zuschaltbar.
Zeitreihen verwenden die ausdrücklich gewählte Datumsart; für das Veröffentlichungsdatum gilt die Regel aus LH-FA-06.
Ist ein Datum ungenauer als die Zeitstufe der Zeitreihe, wird der Eintrag nicht einem Tag oder Monat zugerechnet,
sondern getrennt als ungenau datiert ausgewiesen.

Hat ein Vorfall mehrere Werte in einer Kategorie, zählt er je Wert einmal und in der Gesamtzahl einmal. Das gilt auch,
wenn die Werte aus widersprüchlichen Angaben verschiedener Quellen stammen; solche Vorfälle werden zusätzlich als
widersprüchlich ausgewiesen. Die Summe der Kategorien kann die Gesamtzahl übersteigen; darauf wird hingewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Given zehn eindeutige, nicht zurückgezogene Vorfälle in einem Zeitraum, when das Lagebild ohne weitere
  Filter angezeigt wird, then beträgt die Vorfallzahl zehn; zusätzliche Quellenmeldungen derselben Vorfälle erhöhen sie
  nicht.
- **Boundary:** Given Vorfälle mit unbekanntem Land, when nach Land gruppiert wird, then werden diese separat als
  unbekannt ausgewiesen.
- **Boundary:** Given eine Nachrichtenmeldung, eine CVE und ein Bedrohungsindikator, when sie importiert werden, then
  erhöht sich die Vorfallzahl nicht.
- **Boundary:** Given ein Vorfall, für den eine Quelle Deutschland und eine andere Österreich nennt, when nach Land
  gruppiert wird, then zählt er insgesamt einmal, je Land einmal und wird als widersprüchlich ausgewiesen.
- **Boundary:** Given ein als zurückgezogen gekennzeichneter und ein Vorfall mit Status unbekannt, when das Lagebild
  ohne weitere Filter angezeigt wird, then zählt nur der Vorfall mit Status unbekannt.
- **Boundary:** Given ein Vorfall mit dem Ereignisdatum „2026“, when eine monatliche Zeitreihe nach Ereignisdatum
  angezeigt wird, then zählt er nicht im Januar, sondern als ungenau datiert.
- **Negative:** Given eine Quelle, deren letzter Abruf fehlgeschlagen ist oder unterbrochen wurde, when das Lagebild
  geöffnet wird, then erscheinen ein Hinweis darauf und der Datenstand der Quelle, auch wenn sie nach LH-QA-02 noch als
  aktuell gilt; fehlende Daten werden nicht als null Angriffe dargestellt.

**Out-of-Scope:** Prognose zukünftiger Angriffe und Hochrechnung auf alle weltweiten Angriffe.

---

### LH-FA-09 — Maschinenlesbarer Zugriff und Export

**Beschreibung:** Importierte normalisierte Daten aller Datenklassen müssen über eine dokumentierte lesende
Schnittstelle sowie als JSON und CSV exportierbar sein. Filter und stabile Seitennavigation müssen unterstützt werden.
Die Schnittstelle ist nur im Rahmen von LH-QA-11 erreichbar. Hat der Betreiber den Export für eine Quelle nicht
freigegeben, werden deren Daten weder exportiert noch über die lesende Schnittstelle ausgegeben; für Einträge mit
Belegen mehrerer Quellen gilt LH-RB-03. Lizenzbedingt nicht exportierbare Felder werden ausgelassen und die
Einschränkung wird angezeigt; zulässige Quellenreferenzen bleiben erhalten.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine gültige gefilterte Abfrage, when Daten exportiert werden, then entsprechen sie, soweit
  freigegeben, der Recherche einschließlich zulässiger Quellenbelege und erforderlicher Quellenhinweise.
- **Boundary:** Given mehr Treffer als eine Ergebnisseite umfasst, when alle Seiten eines unveränderten Datenbestands
  abgerufen werden, then fehlen keine Treffer und keine erscheinen doppelt.
- **Boundary:** Given eine Quelle mit einzelnen gesperrten Feldern, when ihre Daten exportiert werden, then fehlen diese
  Felder und die Einschränkung ist ausgewiesen.
- **Boundary:** Given ein Vorfall mit Belegen aus Quelle A ohne und Quelle B mit Exportfreigabe, when er exportiert
  wird, then enthält der Export nur Werte und Belege aus B und weist die Einschränkung aus.
- **Negative:** Given eine Quelle ohne Exportfreigabe, when ihre Daten exportiert oder über die Schnittstelle abgerufen
  werden, then werden sie nicht ausgegeben und die Einschränkung ist ausgewiesen.
- **Negative:** Given ungültige Filter, when die Schnittstelle aufgerufen wird, then liefert sie einen dokumentierten
  Fehler und keine Daten.

**Out-of-Scope:** Öffentliche Schreibschnittstelle und unbeschränkte Weiterverteilung lizenzierter Rohdaten.

---

### LH-FA-10 — Schwachstellenrecherche

**Beschreibung:** Das System muss CVE- und Open-Source-Schwachstellen recherchierbar machen, einschließlich betroffener
Produkte, verfügbarer Schweregrade und Kennzeichnung nachweislich ausgenutzter Schwachstellen. Filterbar sind Kennung,
Freitext über Kennung, Beschreibung und Produkt, Produkt, Schweregrad, bekannte Ausnutzung, Quelle,
Veröffentlichungszeitraum und Kennzeichnung als zurückgezogen; im Übrigen gelten die Regeln aus LH-FA-06. Nennen Quellen
verschiedene Schweregrade, erfüllt jeder davon den Filter; für zurückgezogene Datensätze gilt LH-FA-13.
Veröffentlichungsdatum einer Schwachstelle ist das früheste bekannte Datum ihrer nicht zurückgezogenen
Quellendatensätze, bei zurückgezogenen das früheste aller; die einzelnen Daten bleiben sichtbar. Jede Schwachstelle muss
mit ihren verfügbaren Angaben, Aliassen, Kennzeichnung und Quellenbelegen in einer Detailansicht anzeigbar sein.
CVE-Einträge dürfen nicht als einzelne Cyberangriffe gezählt werden.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine CVE mit CISA-KEV-Eintrag, when sie angezeigt wird, then ist der Nachweis bekannter
  Ausnutzung mit Quelle sichtbar.
- **Happy Path:** Given Schwachstellen mehrerer Produkte, when nach einem Produkt und bekannter Ausnutzung gefiltert
  wird, then erscheinen nur Schwachstellen, die beide Bedingungen erfüllen.
- **Boundary:** Given eine CVE mit Veröffentlichungsdatum 1. März bei NVD und 10. März bei CISA KEV, when nach dem
  Zeitraum 5. bis 15. März gefiltert wird, then erscheint sie nicht; beim Zeitraum 1. bis 5. März erscheint sie.
- **Boundary:** Given eine CVE aus NVD und CISA KEV, when CISA den KEV-Eintrag zurückzieht, then trifft der Filter nach
  bekannter Ausnutzung sie nicht mehr und die Detailansicht zeigt den KEV-Eintrag als zurückgezogen.
- **Boundary:** Given eine Schwachstelle ohne CVSS-Wert, when sie angezeigt wird, then steht der Schweregrad auf
  unbekannt.
- **Negative:** Given eine ungültige CVE-ID als exakter CVE-Filter, when gesucht wird, then wird ein Validierungsfehler
  ausgegeben.

**Out-of-Scope:** Aktive Schwachstellenscans, Exploit-Ausführung und automatisches Patchen.

---

### LH-FA-11 — Betriebsübersicht

**Beschreibung:** Betreiber müssen je Quelle letzten Versuch, letzten vollständig durchlaufenen Lauf, letzten
erfolgreichen Lauf, importierte und fehlerhafte Datensätze, Fehler, Abrufstatus und Aktualität einsehen können. Die
Laufergebnisse sind in LH-FA-02 definiert, die Aktualität in LH-QA-02. Abrufstatus und Aktualität werden getrennt
angezeigt. Deaktivierte Quellen werden als deaktiviert angezeigt, unabhängig vom letzten Erfolg. Ein unterbrochener Lauf
wird als Abrufstatus „unterbrochen“ mit seinem Beginn angezeigt und ändert den Zeitpunkt des letzten Versuchs nicht. Ein
teilweise erfolgreicher Lauf ändert den Zeitpunkt des letzten erfolgreichen Laufs nicht. Bei manuellen Quellen wird der
letzte Dateiimport samt Datenstand angezeigt; ohne eingestellte Aktualitätsfrist wird keine Aktualität zugesichert.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein erfolgreicher Import, when die Betriebsübersicht geöffnet wird, then zeigt sie den letzten
  Versuch, den letzten erfolgreichen Lauf und die Importzahlen.
- **Boundary:** Given eine aktivierte, noch nie abgefragte Quelle, when sie angezeigt wird, then ist ihr Abrufstatus
  „noch nicht abgefragt“ und ihre Aktualität unbekannt.
- **Boundary:** Given eine Quelle, deren erster Abruf durch einen Absturz endete, when die Übersicht danach vor dem
  nächsten Abruf geöffnet wird, then ist ihr Abrufstatus „unterbrochen“, ihre Aktualität unbekannt und die Zahl bereits
  übernommener Datensätze sichtbar.
- **Boundary:** Given eine Quelle, die bei jedem Abruf denselben fehlerhaften Datensatz liefert, when ein Lauf alle
  Datensätze verarbeitet hat, then ist die Quelle aktuell und die Zahl fehlerhafter Datensätze bleibt sichtbar.
- **Negative:** Given ein fehlgeschlagener Abruf, when die Übersicht geöffnet wird, then erscheint der Fehler ohne
  Zugangsdaten oder andere Geheimnisse; Authentifizierungsfehler und ausgeschöpfte Quoten sind unterscheidbar.

**Out-of-Scope:** Externe Bereitschaftsdienste und garantierte Wiederherstellung fremder APIs.

---

### LH-FA-12 — Bedrohungsindikatoren

**Beschreibung:** Das System muss verfügbare technische Bedrohungsindikatoren (IP-Adressen, Domains, URLs und
Datei-Hashes) getrennt von Vorfällen recherchierbar machen, einschließlich Typ, Quelle und Beobachtungszeit soweit
vorhanden. Filterbar sind Typ, Wert, Quelle, Beobachtungszeitraum und Gültigkeit (gültig, abgelaufen, zurückgezogen,
unbekannt); für Kombination, Datumsgrenzen, Zeitzone, ungenaue und unbekannte Daten, das Ausblenden zurückgezogener
Einträge und Sortierung gelten die Regeln aus LH-FA-06. Jeder Indikator muss mit seinen verfügbaren Angaben und
Quellenbelegen in einer Detailansicht anzeigbar sein. Quellenseitig bekannte Gültigkeitsfristen und Rücknahmen müssen
berücksichtigt werden. Abgelaufene oder zurückgezogene Indikatoren werden nicht als aktuell gültig dargestellt; fehlende
Gültigkeitsangaben bleiben unbekannt. URLs müssen als nicht automatisch aufgerufene Daten behandelt werden.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein gültiger Indikator, when er importiert wird, then ist er nach Typ und Wert recherchierbar.
- **Boundary:** Given ein Indikator ohne bekannte Beobachtungszeit, when er angezeigt wird, then bleibt diese unbekannt.
- **Boundary:** Given ein Indikator mit bekanntem Ablaufzeitpunkt, when dieser erreicht ist, then wird der Indikator als
  abgelaufen angezeigt.
- **Boundary:** Given ein Indikator ohne Gültigkeitsfrist, when er angezeigt wird, then ist seine Gültigkeit unbekannt.
- **Boundary:** Given ein zurückgezogener und ein abgelaufener Indikator, when ohne Zuschaltung gesucht wird, then
  erscheint nur der abgelaufene und ein ausgeblendeter Treffer wird genannt.
- **Negative:** Given ein fehlerhafter Hash oder eine nicht dem angegebenen Typ entsprechende Eingabe, when sie
  importiert wird, then wird der Datensatz abgelehnt und der Fehler protokolliert.

**Out-of-Scope:** Abruf schädlicher URLs, Download oder Ausführung von Malware, automatische Sperrmaßnahmen.

---

### LH-FA-13 — Korrekturen und Datenaufbewahrung

**Beschreibung:** Betreiber müssen Quellenkorrekturen und Rücknahmen aller Datenklassen nachvollziehen sowie zulässige
Aufbewahrungsfristen je Quelle festlegen und Daten bei Fristablauf oder berechtigtem Löschbedarf entfernen können.
Gesetzliche und vertragliche Vorgaben haben Vorrang. Das bloße Fehlen eines Datensatzes in einem zeitlich begrenzten
Feed gilt nicht als Rücknahme.

Nimmt eine Quelle einen Datensatz zurück, wird er als zurückgezogen gekennzeichnet und bleibt nachvollziehbar; für
Vorfälle gilt LH-FA-05, für Bedrohungsindikatoren LH-FA-12. Eine Schwachstelle mit Datensätzen mehrerer Quellen gilt
erst als zurückgezogen, wenn alle vorhandenen zurückgezogen sind; vorher ist nur der einzelne Datensatz gekennzeichnet.
Solange eine Schwachstelle nicht zurückgezogen ist, zählen die Werte ihrer zurückgezogenen Datensätze, auch Schweregrad
und bekannte Ausnutzung, weder für Filter und Sortierung noch für Statistik und Widersprüche; ihre Kennungen bleiben
nach LH-FA-04 suchbar. Bei einem nicht zurückgezogenen Vorfall gilt dasselbe je Feld, sobald ein anderer, nicht
zurückgezogener Beleg oder der Betreiber einen Wert dafür liefert; sonst zählt der Wert des zurückgezogenen Datensatzes
weiter und wird als solcher gekennzeichnet. Für das Veröffentlichungsdatum gelten LH-FA-06 und LH-FA-10. Die Titel von
Handbelegen und verknüpften Nachrichtenmeldungen gehören zum Beleg und ersetzen den Titel des Vorfalls nicht; nur wenn
er sonst keinen hat, gilt der Titel seines frühesten Belegs. Der Filter nach Quelle findet einen Eintrag auch über
zurückgezogene Datensätze. In der Detailansicht bleiben alle Werte zurückgezogener Datensätze gekennzeichnet sichtbar.
Ist der Eintrag selbst zurückgezogen, zählen die Werte aller Datensätze.

Die Aufbewahrungsfrist wirkt je Datensatz einer Quelle. Sie beginnt mit seiner letzten Übernahme oder Änderung aus der
Quelle; liefert die Quelle ihn unverändert erneut, verlängert das die Frist nicht. Ohne eingestellte Frist werden
Datensätze nicht automatisch entfernt. Eine geänderte Frist gilt auch für vorhandene Datensätze, gerechnet ab deren
ursprünglichem Fristbeginn. Würde eine erstmals gesetzte oder verkürzte Frist vorhandene Datensätze sofort entfernen,
nennt das System vorher deren Zahl und die Zahl der dadurch entfallenden Vorfälle und übernimmt die Frist erst nach
Bestätigung. Von Hand erfasste Belege haben keine eigene Frist. Beim Löschen wählt der Betreiber einen einzelnen
Datensatz einer Quelle oder einen ganzen Vorfall. Mit einem Vorfall werden seine Quellenmeldungen und von Hand erfassten
Belege gelöscht; verknüpfte Nachrichtenmeldungen bleiben als Nachrichtenmeldungen bestehen.

Wird ein Datensatz durch Frist oder Löschung entfernt, entfallen seine Werte. Ein Vorfall oder eine Schwachstelle mit
weiteren Belegen bleibt mit deren Werten bestehen; ein Vorfall wird dabei nach LH-FA-05 zur erneuten Bewertung
gekennzeichnet. Ist kein Datensatz einer Quelle mehr vorhanden, wird der Eintrag entfernt und nicht als zurückgezogen
gekennzeichnet; bei einem Vorfall zählen dafür Quellenmeldungen und verknüpfte Nachrichtenmeldungen, und seine von Hand
erfassten Belege werden mit entfernt.

Vom Betreiber gelöschte Datensätze dürfen durch erneuten Import nicht zurückkehren, auch nicht in geänderter Fassung;
ausgenommen ist der unten geregelte Fall fehlender oder nicht anwendbarer Löschvermerke. Nach Fristablauf entfernte
Datensätze werden, solange ein anwendbarer Löschvermerk besteht, nicht wieder aufgenommen, wenn die Quelle sie
unverändert liefert; eine geänderte Fassung wird mit neuer Frist übernommen. Verlängert der Betreiber die Frist oder
hebt er sie auf, lädt der nächste Abruf, bei manuellen Quellen der nächste Dateiimport, die entfernten Datensätze nach,
deren Frist dadurch noch nicht abgelaufen ist, soweit die Quelle sie bereitstellt; ihr ursprünglicher Fristbeginn gilt
weiter. Mit der Wiederaufnahme endet der Löschvermerk, und der Datensatz wird im Übrigen wie ein neuer behandelt: Eine
frühere Zusammenführung, andere Betreiberentscheidungen und mit entfernte Handbelege kehren nicht zurück.

Um diese Regeln anzuwenden, dürfen ausschließlich Löschvermerke erhalten bleiben; gelöschte Inhalte enthalten sie nicht.
Der Vermerk zu einem Datensatz besteht aus Quelle, Quellenidentität, Löschzeitpunkt, Löschgrund und, bei Fristablauf,
Fristbeginn und einem Merkmal zum Erkennen von Änderungen. Löscht der Betreiber einen ganzen Vorfall, entsteht
zusätzlich ein Vermerk aus den IDs des Vorfalls und der darin zusammengeführten Vorfälle, Löschzeitpunkt und Löschgrund;
Vorfall-IDs werden nicht neu vergeben. Das Merkmal zum Erkennen von Änderungen und eine Quellenidentität, die selbst zu
löschende Angaben enthält, werden nur in einer Form aufbewahrt, aus der sich die Angaben allein mit Datenbestand und
Löschvermerk nicht bestimmen lassen, auch nicht durch Ausprobieren bekannter Werte.

Bei der Wiederherstellung einer Sicherung übernimmt das System alle Löschvermerke aus Löschungen des Betreibers, die in
der Sicherung oder im noch vorhandenen Datenbestand stehen, und wendet sie an, bevor Daten angezeigt oder ausgegeben
werden. Einen gelöschten Vorfall entfernt es dabei auch dann, wenn ihm verknüpfte Nachrichtenmeldungen blieben. Ist er
in der Sicherung mit nicht gelöschten Vorfällen zusammengeführt, löst das System ihn nach den Regeln aus LH-FA-04 heraus
und entfernt nur ihn; nach der Zusammenführung hinzugekommene Belege bleiben beim verbleibenden Vorfall, der zur
erneuten Bewertung gekennzeichnet wird.

Für den Fristablauf gelten Fristen und Löschvermerke der Sicherung, nicht die des ersetzten Datenbestands. Abgelaufene
Datensätze können daher mit neuer Frist zurückkehren, wenn die Quelle sie noch liefert und ihr Löschvermerk nur im
ersetzten Datenbestand stand oder nicht anwendbar ist.

Nach jeder Wiederherstellung besteht eine **Freigabesperre**, bis der Betreiber sie in der Weboberfläche aufhebt; ein
Neustart beendet sie nicht. Solange sie besteht, wird kein Datensatz durch Fristablauf entfernt, und es erfolgen weder
Abrufe noch Dateiimporte, auch nicht über die Kommandozeile. Alle übrigen Funktionen bleiben nutzbar; insbesondere kann
der Betreiber Löschungen wiederholen, Quellen deaktivieren, Zugänge prüfen und Fristen ohne gesonderte Bestätigung
ändern. Vor dem Aufheben zeigt das System:

- je Quelle die eingestellte Frist sowie die Zahl der Datensätze und der dadurch entfallenden Vorfälle, die nach dem
  Aufheben sofort entfernt werden,
- den Zeitpunkt der Sicherung und den Hinweis, dass spätere Löschungen fehlen können, soweit ihre Löschvermerke nicht
  aus dem ersetzten Datenbestand übernommen wurden,
- je Quelle Anzahl und Löschzeitpunkte der Löschvermerke, die sich nicht anwenden lassen, etwa weil ein dafür nötiger
  Schlüssel fehlt,
- den Hinweis, dass davon betroffene Datensätze aus aktivierten Quellen zurückkehren können und dann erneut zu löschen
  sind.

Mit dem Aufheben bestätigt der Betreiber diese Angaben; danach gelten die eingestellten Fristen wieder.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine korrigierte Meldung, when sie erneut importiert wird, then wird der aktuelle Stand
  angezeigt und die Änderung mit zulässigen Metadaten nachvollziehbar dokumentiert.
- **Happy Path:** Given ein vorhandener Datensatz, when ein Betreiber ihn mit Begründung löscht, then ist er aus
  Recherche, Statistik, Export und Schnittstelle entfernt, die Löschung ist ohne die gelöschten Inhalte protokolliert
  und der Betreiber wird darauf hingewiesen, dass vorhandene Sicherungen die Inhalte noch enthalten können: automatische
  bis zu ihrer Ablösung, Sicherungen auf Anforderung und vor einer Umstellung, bis er sie selbst löscht.
- **Boundary:** Given eine zurückgezogene Schwachstelle, when die Rücknahme importiert wird, then ist sie als
  zurückgezogen gekennzeichnet und standardmäßig ausgeblendet.
- **Boundary:** Given ein Datensatz am Ende seiner Aufbewahrungsfrist und keine Freigabesperre, when die Frist erreicht
  wird, then wird er aus Recherche, Statistik, Export und Schnittstelle entfernt; läuft die Frist bei beendetem Programm
  ab, geschieht das beim nächsten Start, bevor Daten angezeigt oder ausgegeben werden.
- **Boundary:** Given eine Sicherung, die einen später vom Betreiber gelöschten Datensatz enthält, und ein noch lesbarer
  Datenbestand mit dem Löschvermerk, when sie wiederhergestellt wird, then ist der Datensatz entfernt, bevor Daten
  angezeigt oder ausgegeben werden.
- **Boundary:** Given eine Sicherung mit einer Frist von 365 Tagen und eine danach versehentlich auf drei Tage verkürzte
  Frist, when die Sicherung wiederhergestellt wird, then sind die nur durch die Verkürzung entfernten Datensätze samt
  Betreiberentscheidungen und Handbelegen wieder vorhanden und es gelten 365 Tage.
- **Boundary:** Given eine Sicherung mit einer Frist von 30 Tagen, eine danach auf 365 Tage verlängerte Frist und 50
  Tage alte Vorfälle, when die Sicherung wiederhergestellt wird, then bleiben sie samt Betreiberentscheidungen und
  Handbelegen vorhanden, auch nach einem Neustart und nach erneutem Einspielen derselben Sicherung, und ihre Zahl wird
  vor dem Aufheben der Sperre genannt; hebt der Betreiber sie bei 30 Tagen auf, werden sie entfernt, stellt er vorher
  365 Tage ein, bleiben sie.
- **Boundary:** Given eine Freigabesperre und ein Datensatz, dessen Frist währenddessen abläuft, when der Betreiber die
  Frist vor dem Aufheben verlängert, then bleibt er vorhanden.
- **Boundary:** Given eine Sicherung, in der die Vorfälle A und B zusammengeführt sind, und danach die Trennung und die
  Löschung von B, when die Sicherung mit noch lesbarem Datenbestand wiederhergestellt wird, then ist B samt seinen
  Angaben entfernt und A mit den eigenen Angaben vorhanden und zur erneuten Bewertung gekennzeichnet.
- **Boundary:** Given eine Sicherung mit den getrennten Vorfällen A und B, die danach zusammengeführt und als ein
  Vorfall gelöscht wurden, when die Sicherung mit noch lesbarem Datenbestand wiederhergestellt wird, then sind beide
  entfernt.
- **Boundary:** Given eine Sicherung mit einem Vorfall, der aus einer Nachrichtenmeldung angelegt und nach der Sicherung
  vom Betreiber gelöscht wurde, und ein noch lesbarer Datenbestand, when die Sicherung wiederhergestellt wird, then ist
  der Vorfall samt Handbelegen entfernt und die Nachrichtenmeldung vorhanden.
- **Boundary:** Given eine Sicherung vom Montag, ein am Dienstag gelöschter Datensatz und ein am Mittwoch ausgefallener
  Datenträger, when die Sicherung auf einem neuen Datenträger wiederhergestellt wird, then nennt das System vor dem
  Aufheben der Freigabesperre den Zeitpunkt der Sicherung und weist darauf hin, dass spätere Löschungen fehlen können.
- **Boundary:** Given eine Sicherung mit geschützten Löschvermerken und ein neuer Rechner ohne den zugehörigen
  Schlüssel, when sie wiederhergestellt wird, then nennt das System vor dem Aufheben der Freigabesperre je Quelle Anzahl
  und Löschzeitpunkte der nicht anwendbaren Löschvermerke.
- **Boundary:** Given eine bestehende Freigabesperre und fällige Quellen, when die Weboberfläche gestartet wird, then
  wird keine Quelle abgerufen; deaktiviert der Betreiber eine davon und hebt die Sperre auf, werden nur die übrigen
  abgerufen.
- **Boundary:** Given eine CVE mit Datensätzen aus OSV und NVD, when OSV seinen zurückzieht, then bleibt die
  Schwachstelle ohne Zuschaltung sichtbar und nur der OSV-Datensatz ist als zurückgezogen gekennzeichnet.
- **Boundary:** Given ein Vorfall mit Land Deutschland aus einer Quellenmeldung und einem von Hand erfassten Beleg ohne
  Landangabe, when die Quelle ihre Meldung zurückzieht, then trifft der Filter Deutschland den Vorfall weiterhin und die
  Angabe ist als aus einer zurückgezogenen Meldung stammend gekennzeichnet.
- **Boundary:** Given ein Vorfall, für den eine Quelle Deutschland und eine andere Österreich nennt, when die erste ihre
  Meldung zurückzieht, then trifft ihn nur noch der Filter Österreich und er gilt beim Land nicht mehr als
  widersprüchlich.
- **Boundary:** Given ein Vorfall mit Belegen aus zwei Quellen, when die Frist für den Datensatz der einen abläuft, then
  bleibt der Vorfall mit den Werten der anderen bestehen und ist zur erneuten Bewertung gekennzeichnet; läuft auch deren
  Frist ab, ist er samt von Hand erfassten Belegen entfernt.
- **Boundary:** Given ein nach Fristablauf entfernter Datensatz mit anwendbarem Löschvermerk, when die Quelle ihn
  unverändert liefert, then wird er nicht aufgenommen; liefert sie ihn geändert, wird er mit neuer Frist aufgenommen.
- **Boundary:** Given ein nach einer Frist von 30 Tagen entfernter Datensatz, when der Betreiber die Frist am 40. Tag
  auf 90 Tage verlängert und die Quelle ihn unverändert liefert, then wird er wieder aufgenommen und 90 Tage nach dem
  ursprünglichen Fristbeginn entfernt.
- **Boundary:** Given ein vom Betreiber gelöschter Datensatz, when die Aufbewahrungsfrist der Quelle verlängert oder
  aufgehoben wird, then bleibt er gelöscht.
- **Negative:** Given eine verkürzte Frist, durch die vorhandene Datensätze sofort entfielen, when der Betreiber die
  Bestätigung ablehnt, then gilt die bisherige Frist weiter und kein Datensatz wird entfernt.
- **Negative:** Given eine bestehende Freigabesperre, when ein manueller oder einmaliger Abruf oder ein Dateiimport
  angefordert wird, then wird er mit Hinweis auf die Sperre und ihre Aufhebung abgelehnt.
- **Negative:** Given ein vom Betreiber gelöschter Datensatz mit anwendbarem Löschvermerk, when die Quelle ihn
  unverändert oder geändert erneut liefert, then wird er nicht wieder aufgenommen.

**Out-of-Scope:** Archivierung über die Aufbewahrungsfrist hinaus und Wiederherstellung rechtmäßig gelöschter Inhalte.

---

### LH-FA-14 — Browserbasierte Benutzeroberfläche

**Beschreibung:** Das System muss eine browserbasierte Benutzeroberfläche bereitstellen, über die sämtliche interaktiven
Funktionen ohne Anmeldung nutzbar sind. Dazu gehören Recherche und Auswertung aller vorgesehenen Datenklassen,
Detailansichten, zulässige Exporte, Quellenverwaltung, Quellenzugänge, manuelle Abrufe und Dateiimporte, fachliche
Entscheidungen, Korrekturen, Löschung, Sicherung auf Anforderung und Betriebsübersicht. Die Wiederherstellung einer
Sicherung ist der Kommandozeile vorbehalten. Automatisierte Abrufe und maschinenlesbarer Zugriff bleiben bei laufendem
Programm unabhängig von einem geöffneten Browser nutzbar. Die Oberfläche muss Ladezustände, leere Ergebnisse und Fehler
unterscheidbar anzeigen.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein vorbereiteter Datenbestand, when ein Anwender die interaktiven Funktionen aus LH-FA-01 bis
  LH-FA-13, LH-FA-15 und LH-FA-16 sowie eine Sicherung im Browser ausführt, then sind die jeweiligen fachlichen
  Ergebnisse ohne Kommandozeile oder direkte Schnittstellenaufrufe erreichbar.
- **Happy Path:** Given eine gestartete Weboberfläche, eine aktivierte Quelle und ein geschlossener Browser, when der
  nächste geplante Abruf fällig ist, then wird er ausgeführt.
- **Boundary:** Given ein leerer Datenbestand, when eine Ansicht geöffnet wird, then wird das leere Ergebnis eindeutig
  angezeigt.
- **Boundary:** Given eine noch laufende Abfrage, when ihre Ansicht geöffnet ist, then wird der Ladezustand eindeutig
  angezeigt.
- **Negative:** Given eine fehlgeschlagene Abfrage, when ihre Ansicht geöffnet ist, then erscheint eine verständliche
  Meldung ohne Geheimnisse und kein leeres Ergebnis.

**Out-of-Scope:** Native Desktop- und Mobilanwendungen.

---

### LH-FA-15 — Verwaltung der Quellenzugänge

**Beschreibung:** Das System muss die Zugänge zu den Datenquellen selbst verwalten; ein externer Dienst zur Verwaltung
von Zugangsdaten ist nicht erforderlich. Ein Quellenzugang besteht aus den Zugangsdaten, die der Anbieter für den Abruf
verlangt, zum Beispiel API-Schlüssel oder Benutzername und Passwort des Anbieterkontos. Je Quelle ist festgelegt, ob ein
Zugang erforderlich, optional oder nicht vorgesehen ist.

Betreiber müssen je Quelle einen Zugang hinterlegen, ersetzen, prüfen und entfernen können. Die Prüfung stellt mit
höchstens einem Abruf unter Einhaltung der Quoten und der Kostenfreigabe nach LH-QA-08 fest, ob der Anbieter den Zugang
annimmt. Angezeigt werden Status (nicht hinterlegt, ungeprüft, gültig, abgelehnt), Zeitpunkt der letzten Prüfung und,
soweit bekannt, das Ablaufdatum, nie die Zugangsdaten selbst; deren Schutz regelt LH-QA-03. Ein optionaler Zugang, der
fehlt, verhindert die Aktivierung der Quelle nicht.

Eine Quelle kann mit ungeprüftem Zugang aktiviert werden, mit abgelehntem nicht. Nimmt der Anbieter den Zugang bei einer
Prüfung oder einem Abruf an, ist der Status gültig. Antwortet er nicht, bleibt der Status unverändert und der Fehler
wird angezeigt. Wird der Zugang einer aktivierten Quelle abgelehnt, ruft das System sie nicht mehr ab, bis der Betreiber
den Zugang ersetzt, erfolgreich prüft oder, wenn er optional ist, entfernt; ein Abruf ohne Zugang ersetzt den
abgelehnten nicht von selbst.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine Quelle mit erforderlichem Zugang, when ein Betreiber gültige Zugangsdaten hinterlegt und
  prüft, then ist der Status gültig und die Quelle kann nach LH-FA-01 aktiviert werden.
- **Boundary:** Given eine Quelle mit optionalem Zugang, when keiner hinterlegt ist, then kann sie aktiviert werden und
  wird ohne Zugang mit den dafür geltenden Quoten abgerufen.
- **Boundary:** Given eine aktivierte Quelle, when ein Betreiber ihren Zugang ersetzt, then verwendet der nächste Abruf
  den neuen Zugang und die gespeicherten Daten der Quelle bleiben unverändert.
- **Boundary:** Given eine aktivierte Quelle mit erforderlichem Zugang, when ein Betreiber ihn nach Bestätigung
  entfernt, then wird die Quelle deaktiviert und die Zugangsdaten sind aus dem Datenbestand gelöscht.
- **Boundary:** Given ein Zugang mit Status gültig, when die Prüfung wegen einer Zeitüberschreitung ohne Antwort bleibt,
  then bleibt der Status gültig und der Fehler wird angezeigt.
- **Boundary:** Given eine Quelle mit abgelehntem optionalem Zugang, when ein Betreiber ihn entfernt, then wird die
  Quelle ohne Zugang mit den dafür geltenden Quoten abgerufen.
- **Negative:** Given Zugangsdaten, die der Anbieter ablehnt, when sie geprüft oder bei einem Abruf verwendet werden,
  then ist der Status abgelehnt, der Fehler ist als Authentifizierungsfehler ohne die Zugangsdaten sichtbar und es
  erfolgen keine weiteren Abrufe der Quelle, bis der Zugang ersetzt, erfolgreich geprüft oder, wenn er optional ist,
  entfernt wurde.

**Out-of-Scope:** Beschaffung von Zugangsdaten, Registrierung beim Anbieter und Benutzerkonten für das System selbst.

---

### LH-FA-16 — Nachrichtenrecherche

**Beschreibung:** Anwender müssen Nachrichtenmeldungen getrennt von Vorfällen recherchieren können. Filterbar sind
Freitext über den Titel, Veröffentlichungszeitraum, Quelle, Verknüpfung mit einem Vorfall (verknüpft, nicht verknüpft)
und Kennzeichnung als zurückgezogen; im Übrigen gelten die Regeln aus LH-FA-06. Maßgeblich ist das
Veröffentlichungsdatum der Meldung selbst. Jede Meldung muss mit Titel, Quelle, Quellenlink, Veröffentlichungsdatum,
Abrufzeit, Kennzeichnung, erforderlichen Quellenhinweisen und verknüpften Vorfällen in einer Detailansicht anzeigbar
sein.

**Akzeptanzkriterien:**

- **Happy Path:** Given Nachrichtenmeldungen mehrerer Tage, when nach einem Begriff und einem Veröffentlichungszeitraum
  gefiltert wird, then erscheinen nur Meldungen, die beide Bedingungen erfüllen.
- **Boundary:** Given eine Meldung ohne bekanntes Veröffentlichungsdatum, when ein Zeitfilter gesetzt ist, then
  erscheint sie nicht; über die Auswahl unbekannter Daten ist sie auffindbar.
- **Negative:** Given eine unbekannte Meldungs-ID, when sie aufgerufen wird, then wird ein Nicht-gefunden-Fehler
  ausgegeben.

**Out-of-Scope:** Speicherung vollständiger Artikeltexte und automatische Zusammenfassungen.

---

### LH-FA-17 — Kommandozeile und Programmlebenszyklus

**Beschreibung:** Das System wird über die Kommandozeile bedient. Es muss Befehle für folgende Aufgaben bereitstellen:

- Weboberfläche starten,
- einmaliger Abruf aller fälligen oder einer genannten aktivierten Quelle ohne Weboberfläche,
- Datenbestand sichern und aus einer Sicherung wiederherstellen,
- Hilfe und Programmversion anzeigen.

Beim Start der Weboberfläche gibt das Programm deren lokale Adresse aus und läuft im Vordergrund, bis der Anwender es
beendet. Danach läuft kein Prozess des Systems weiter. Der einmalige Abruf und die Sicherungsbefehle beenden sich
selbst. Jeder Befehl meldet Erfolg oder Fehler auch über den Beendigungsstatus. Auf einen Datenbestand greift höchstens
ein laufendes Programm zu. Bei laufender Weboberfläche ist eine Sicherung auf Anforderung über die Oberfläche möglich.

Eine Wiederherstellung ersetzt den vorhandenen Datenbestand erst, wenn die Sicherung vollständig gelesen und geprüft
ist. Fehlt der Schlüssel für gespeicherte Zugangsdaten, etwa auf einem neuen Rechner, wird der übrige Datenbestand
wiederhergestellt; die betroffenen Zugänge gelten als nicht hinterlegt, und Quellen mit erforderlichem Zugang werden
deaktiviert. Für Löschvermerke und die Freigabesperre nach einer Wiederherstellung gilt LH-FA-13; der Befehl weist auf
die Sperre hin.

Eine neuere Programmversion übernimmt Datenbestände und Sicherungen aller älteren veröffentlichten Versionen. Vor der
Umstellung eines Datenbestands sichert sie ihn; scheitert die Umstellung, bleibt der alte Stand erhalten. Eine ältere
Version lehnt Datenbestände und Sicherungen einer neueren, die sie nicht lesen kann, ohne Änderung ab.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein installiertes Programm, when der Anwender die Weboberfläche startet, then wird die lokale
  Adresse ausgegeben und die Oberfläche ist darunter im Browser erreichbar.
- **Happy Path:** Given eine aktivierte Quelle, when der Befehl zum einmaligen Abruf ausgeführt wird, then wird sie nach
  den Regeln aus LH-FA-02 abgerufen, das Ergebnis wird ausgegeben und das Programm beendet sich.
- **Boundary:** Given ein erster Start ohne vorhandenen Datenbestand, when die Weboberfläche gestartet wird, then wird
  ein leerer Datenbestand angelegt und das System ist ohne weitere Einrichtung nutzbar.
- **Boundary:** Given ein laufender Import, when der Anwender das Programm beendet, then endet es innerhalb von zehn
  Sekunden, bereits übernommene gültige Daten bleiben erhalten und kein Prozess des Systems läuft weiter.
- **Boundary:** Given ein Datenbestand einer älteren Programmversion, when eine neuere darauf gestartet wird, then ist
  er vorher gesichert und danach mit unveränderten fachlichen Inhalten nutzbar.
- **Boundary:** Given eine Sicherung und ein Rechner ohne den zugehörigen Schlüssel, when sie wiederhergestellt wird,
  then sind alle Daten außer den Zugangsdaten vorhanden, die Zugänge gelten als nicht hinterlegt und Quellen mit
  erforderlichem Zugang sind deaktiviert.
- **Negative:** Given ein laufendes Programm, when ein zweiter Befehl auf denselben Datenbestand zugreifen soll, then
  wird er mit verständlicher Meldung und Fehlerstatus abgelehnt und der Datenbestand bleibt unverändert.
- **Negative:** Given eine beschädigte Sicherung oder eine abgebrochene Wiederherstellung, when der Befehl endet, then
  ist der vorhandene Datenbestand unverändert und nutzbar, und das Programm meldet einen Fehler.
- **Negative:** Given ein Datenbestand einer neueren, nicht lesbaren Version, when eine ältere Programmversion gestartet
  wird, then lehnt sie ihn mit verständlicher Meldung ab und verändert ihn nicht.
- **Negative:** Given ein unbekannter Befehl oder eine ungültige Option, when er ausgeführt wird, then erscheinen eine
  verständliche Meldung und ein Verweis auf die Hilfe, und das Programm endet mit Fehlerstatus.

**Out-of-Scope:** Betrieb als Hintergrunddienst, automatischer Start mit dem Betriebssystem und Recherche über die
Kommandozeile.

---

## 4. Nichtfunktionale Anforderungen und Randbedingungen

**Referenzlast:** 100.000 Vorfälle, 1.000.000 Nachrichtenmeldungen, 500.000 Schwachstellen, 500.000
Bedrohungsindikatoren, fünf gleichzeitig laufende Suchabfragen. **Referenzsystem:** x86-64, 4 vCPU, 16 GiB RAM, SSD.

### LH-QA-01 — Performance

- **Anforderung:** Die p95-Antwortzeit interaktiver Suchabfragen, vom Auslösen im Browser bis zur sichtbaren
  Ergebnisliste der ersten Seite, beträgt je Abfrageart höchstens zwei Sekunden bei Referenzlast und laufendem Import,
  ohne externe Live-Abfragen. Abfragearten sind Freitext-, Länder-, Zeit-, Status- und kombinierte Filterabfragen über
  Vorfälle, Freitextabfragen über Nachrichtenmeldungen und Schwachstellen sowie Abfragen von Bedrohungsindikatoren nach
  Wert. Fehler zählen als nicht erfüllte Abfragen.
- **Messmethode:** Reproduzierbarer browsergestützter Lasttest auf dem Referenzsystem mit mindestens 100 Abfragen je
  Abfrageart; fünf gleichzeitig laufende Suchabfragen, ein Import von mindestens 10.000 Datensätzen, der während der
  gesamten Messung läuft und fortlaufend neue oder geänderte Datensätze schreibt, dokumentierter Testdatenbestand und
  getrennte p95-Auswertung je Abfrageart.

### LH-QA-02 — Aktualität

- **Anforderung:** Das System weist je Quelle genau einen der Werte aktuell, veraltet oder unbekannt aus. Eine
  aktivierte, regelmäßig abgefragte Quelle ist veraltet, wenn die Zeit seit ihrem letzten vollständig durchlaufenen Lauf
  (LH-FA-02) das Doppelte des konfigurierten Intervalls überschreitet, sonst aktuell. Ohne vollständig durchlaufenen
  Lauf ist die Aktualität unbekannt. Für manuelle Quellen gilt die vom Betreiber eingestellte Frist seit dem Datenstand
  des letzten Imports. Datenstand ist das in der Datei enthaltene Standdatum; fehlt es, gibt der Betreiber es beim
  Import an. Ohne Frist oder ohne Datenstand ist die Aktualität unbekannt. Das Abrufintervall hält die
  Nutzungsbedingungen der Quelle ein. Der Abrufstatus bleibt von der Aktualität unabhängig.
- **Messmethode:** Zeitgesteuerter Integrationstest mit kontrollierter Quelle, simuliertem Ausfall und einer Quelle mit
  dauerhaft fehlerhaftem Datensatz; Dateiimporte mit enthaltenem, eingegebenem und fehlendem Datenstand.

### LH-QA-03 — Sicherheit: Zugangsdaten

- **Anforderung:** Zugangsdaten der Quellen erscheinen weder in Versionsverwaltung, Exporten, Logs noch Fehlermeldungen.
  Gespeichert sind sie in Datenbestand und Sicherungen nur verschlüsselt; der Schlüssel liegt nicht in derselben
  Sicherung. Die Oberfläche zeigt gespeicherte Zugangsdaten nicht wieder an, sondern erlaubt nur deren Ersetzung oder
  Entfernung. Übertragen werden sie nur verschlüsselt und nur an das freigegebene Ziel der jeweiligen Quelle, auch bei
  Weiterleitungen.
- **Messmethode:** Secret-Scan des Repositorys; Suche nach bekannten Testgeheimnissen in Exporten, Logs, Datenbestand,
  Sicherungen und Antworten der Oberfläche; Abrufe mit Weiterleitung auf eine unverschlüsselte Adresse und auf ein
  fremdes Ziel.

### LH-QA-04 — Datenintegrität

- **Anforderung:** Dreimaliger Import identischer Quelldaten verändert die Anzahl eindeutiger Datensätze nach dem ersten
  Import nicht. Ein abgebrochener Import darf keine bereits gültigen Daten löschen.
- **Messmethode:** Wiederholungs- und Abbruchtests mit festen Testdaten.

### LH-QA-05 — Wiederherstellbarkeit

- **Anforderung:** Vor dem ersten Abruf nach dem Start der Weboberfläche und vor jedem einmaligen Abruf sichert das
  Programm einen nicht leeren Datenbestand, wenn der Datenstand der letzten abgeschlossenen Sicherung sonst älter als 24
  Stunden würde, bevor die nächste abgeschlossen ist. Danach ist dieser Datenstand bei laufender Weboberfläche zu keinem
  Zeitpunkt älter als 24 Stunden, die Dauer der Sicherung eingerechnet. Ausgenommen sind Zeiten, in denen der Rechner im
  Ruhezustand ist, und fehlgeschlagene Sicherungen. Ist die Grenze nach dem Aufwachen überschritten, beginnt sofort eine
  Sicherung. Eine fehlgeschlagene Sicherung wird dem Betreiber angezeigt und verhindert Abrufe nicht; bei laufender
  Weboberfläche folgt spätestens nach einer Stunde ein neuer Versuch, bis eine Sicherung gelingt. Sicherungen sind
  zusätzlich jederzeit auf Anforderung möglich, bei laufender Weboberfläche über diese, sonst über die Kommandozeile.
  Ablageort und Zahl der aufbewahrten automatischen Sicherungen sind einstellbar; Vorgabe sind sieben. Die jeweils
  älteste wird erst gelöscht, wenn eine neue abgeschlossen ist. Sicherungen auf Anforderung und vor der Umstellung auf
  eine neuere Programmversion zählen nicht mit und bleiben, bis der Betreiber sie löscht. Die Wiederherstellung dauert
  auf dem Referenzsystem höchstens vier Stunden.
- **Messmethode:** Dokumentierter Backup- und Restore-Test bei Referenzlast; Auswertung von Datenstand und Abschlusszeit
  aufeinanderfolgender Sicherungen; Start nach mehr als 24 Stunden Stillstand und mit einer knapp 24 Stunden alten
  Sicherung; einmaliger Abruf; Ruhezustand über die Grenze hinaus; achte automatische Sicherung bei Vorgabe sieben neben
  Sicherungen auf Anforderung; Test mit fehlgeschlagener Sicherung und erneutem Versuch.

### LH-QA-06 — Wartbarkeit

- **Anforderung:** Eine zusätzliche Datenquelle kann ohne Änderung bestehender Quellenverträge oder fachlicher
  Funktionen integriert werden; für jede Quelle existieren automatisierte Tests für Erfolg, leere Antwort und Fehler.
- **Messmethode:** Integration einer Testquelle ohne Änderung bestehender Quellenverträge oder fachlicher Funktionen;
  Regressionstests bestehender Quellen und Test des unabhängigen Betriebs bei deaktivierter oder ausgefallener
  Testquelle.

### LH-QA-07 — Bedienbarkeit

- **Anforderung:** Alle interaktiven Funktionen nach LH-FA-14 einschließlich Navigation, Status- und Fehlermeldungen
  sowie Hilfe und Meldungen der Kommandozeile sind deutschsprachig. Jede Fehlermeldung nennt Ursache und mögliche
  Abhilfe; fremdsprachige Originaldaten bleiben unverändert nachvollziehbar. Bei einer Ansichtsbreite von 320 bis 1920
  CSS-Pixeln bleiben alle Bedienelemente erreichbar; breite Datentabellen dürfen innerhalb ihres Bereichs horizontal
  scrollbar sein.
- **Messmethode:** Manueller Abnahmetest aller interaktiven Funktionen bei 320, 768 und 1920 CSS-Pixeln mit Prüfung auf
  erreichbare Bedienelemente; Prüfung der Fehlermeldungen von Oberfläche und Kommandozeile auf Sprache, Ursache und
  Abhilfe.

### LH-QA-08 — Betriebskosten

- **Anforderung:** Keine kostenpflichtigen externen Abrufe ohne ausdrückliche Freigabe des Betreibers. Der Betreiber
  gibt je Quelle an, ob ihr Abruf für ihn kostenfrei, kostenpflichtig oder in den Kosten unbekannt ist; Vorgabe ist
  unbekannt. Abgerufen wird nur eine als kostenfrei angegebene oder ausdrücklich freigegebene Quelle. Ändert der
  Betreiber die Angabe auf kostenpflichtig oder unbekannt, ist eine neue Freigabe nötig. Eine automatische Ermittlung
  von Anbietertarifen ist nicht gefordert.
- **Messmethode:** Tests aller drei Kostenangaben mit und ohne Freigabe sowie einer nachträglichen Änderung der Angabe.

### LH-QA-09 — Browserkompatibilität

- **Anforderung:** Alle interaktiven Funktionen nach LH-FA-14 sind unter Linux in den zum Abnahmezeitpunkt aktuellen
  stabilen Desktop-Versionen von Firefox und Chromium nutzbar.
- **Messmethode:** Ausführung der Abnahmetests aller interaktiven Funktionen in beiden Browsern; verwendete Versionen
  dokumentieren.

### LH-QA-10 — Barrierefreiheit

- **Anforderung:** Die Benutzeroberfläche erfüllt WCAG 2.2 auf Konformitätsstufe AA.
- **Messmethode:** Automatisierte und manuelle Prüfung aller Ansichten und relevanten Zustände gegen die anwendbaren
  Erfolgskriterien, einschließlich Tastaturbedienung, Fokus, Kontrast und zugänglicher Namen.

### LH-QA-11 — Sicherheit: Zugriff nur lokal

- **Anforderung:** Oberfläche und lesende Schnittstelle sind ausschließlich von dem Rechner aus erreichbar, auf dem das
  System läuft; eine Einstellung zur Freigabe im Netzwerk gibt es nicht. Aufrufe, die von fremden Webseiten im Browser
  des Anwenders ausgehen, lösen keine Aktion aus und erhalten keine Daten.
- **Messmethode:** Verbindungsversuche von einem zweiten Rechner auf alle vom System geöffneten Ports; Tests mit einer
  präparierten Webseite, die lesende und ändernde Aufrufe auslöst, auch über einen fremden Rechnernamen, der auf den
  lokalen Rechner zeigt.

### LH-QA-12 — Sicherheit: Externe Inhalte

- **Anforderung:** Externe Inhalte werden nicht als ausführbarer Code interpretiert. Importierte URLs lösen keine
  automatischen Folgeabrufe aus. Abrufe sind auf freigegebene Quellenziele beschränkt und erreichen auch über
  Weiterleitungen keine internen oder lokalen Netzwerkziele.
- **Messmethode:** Tests mit präparierten Importdaten, aktiven HTML-Inhalten und Weiterleitungen auf interne Ziele.

### LH-QA-13 — Entwicklungsumgebung

- **Anforderung:** Build und Prüfungen laufen nur in einer Umgebung, deren Werkzeuge festgelegt sind. Fehlt ein
  gefordertes Werkzeug oder weicht seine Version ab, bricht der Prüflauf vor allen anderen Prüfungen ab und nennt
  Werkzeug, Soll und Ist. Auch ein erfolgreicher Prüflauf gibt je Werkzeug Soll und Ist aus, damit belegt ist, in
  welcher Umgebung er stattfand.
- **Messmethode:** `make environment-check` und `make pin-check`, jeweils in unveränderter Umgebung, mit entferntem
  Werkzeug und mit abweichender Version jedes fest vorgegebenen Werkzeugs; dazu `make gates`, auch parallel mit `make -j
  gates`, mit einem fehlenden und mit einem abweichenden Werkzeug, wobei keine andere Prüfung eine Ausgabe erzeugt.

### LH-RB-01 — Betriebsumgebung

- **Art:** technisch
- **Vorgabe:** Das System ist ein in Go geschriebenes Kommandozeilenprogramm für Linux auf x86-64 und ARM64, das auf dem
  Rechner des Anwenders läuft. Es wird je Architektur als eine ausführbare Datei ausgeliefert, die die Weboberfläche
  enthält, und benötigt zur Laufzeit weder Container noch weitere Dienste wie einen Datenbankserver. Der Build ist
  reproduzierbar. Daten überstehen das Beenden und Neustarten des Programms.
- **Nachweis:** Auf x86-64 und auf ARM64 je: Start der ausführbaren Datei auf einer frischen Installation der zum
  Abnahmezeitpunkt aktuellen Ubuntu-LTS-Version ohne Docker und Datenbankserver; Neustart und Datenvergleich; Prüfung,
  dass nach dem Beenden kein Prozess weiterläuft; zwei Builds desselben Stands mit identischem Ergebnis.

### LH-RB-02 — Externe Datenquellen

- **Art:** technisch
- **Vorgabe:** Die initiale Version muss Integrationen für alle sieben Quellen Ransomware.live, EuRepoC, GDELT, CISA
  KEV, NVD, OSV und ThreatFox enthalten. Jede Quelle ist unabhängig auswählbar; keine Quelle und kein Anbieter-Vertrag
  ist für den Grundbetrieb erforderlich. Die Anbindung erfolgt über zulässige maschinenlesbare Schnittstellen oder
  Datenexporte.

  | Quelle | Datenklasse | Abrufart | Anfangsstatus |
  |---|---|---|---|
  | Ransomware.live | Vorfall | API oder automatisierter Export | behauptet |
  | EuRepoC | Vorfall | manueller Dateiimport; zusätzlich automatisierter Export zulässig | berichtet |
  | GDELT | Nachrichtenmeldung | API oder automatisierter Export | entfällt |
  | CISA KEV | Schwachstelle mit Ausnutzungsnachweis | API oder automatisierter Export | entfällt |
  | NVD | Schwachstelle | API oder automatisierter Export | entfällt |
  | OSV | Schwachstelle | API oder automatisierter Export | entfällt |
  | ThreatFox | Bedrohungsindikator | API oder automatisierter Export | entfällt |

  Aus GDELT werden nur Meldungen übernommen, die einer vom Betreiber einstellbaren Themenauswahl entsprechen; Vorgabe
  sind Cyberangriffe. Den zeitlichen Ausschnitt regelt LH-FA-02. Der Betreiber stellt erforderliche Zugangsdaten und
  Nutzungsfreigaben bereit. Fehlende Freigaben oder Zugangsdaten betreffen ausschließlich die Inbetriebnahme der
  jeweiligen Quelle und blockieren weder Lastenheftfreigabe noch Softwareabnahme, sofern die vereinbarten Funktionen mit
  repräsentativen Testdaten und dokumentierten Schnittstellenverträgen nachgewiesen werden. Ein solcher Nachweis ersetzt
  keinen Live-Integrationstest; dessen Status bleibt sichtbar.
- **Nachweis:** Abgleich der Integrationen mit der Tabelle; Import einer passenden und einer nicht passenden
  GDELT-Meldung; unabhängige Aktivierungs- und Deaktivierungstests, Vertragstests mit repräsentativen Testdaten für alle
  sieben Quellen; Live-Test je tatsächlich in Betrieb genommener Quelle.

### LH-RB-03 — Nutzungsrechte und Datenschutz

- **Art:** rechtlich
- **Vorgabe:** Der Betreiber verantwortet Beschaffung und Einhaltung der erforderlichen Nutzungsrechte,
  Anbieter-Verträge und Datenschutzpflichten seines Betriebs. Das System erhält die ursprüngliche Datenherkunft auch bei
  Zusammenführung und unterstützt erforderliche Quellen- und Anbieterhinweise. Je Quelle gibt der Betreiber folgende
  Nutzungsarten einzeln frei: Speicherung, Anzeige, Auswertung in Statistiken und Export einschließlich lesender
  Schnittstelle. Nicht freigegebene Nutzungsarten werden verhindert. Jede wirkt unabhängig von den anderen und je
  Quelle: In der gesperrten Ausgabe fehlen Werte und Belege dieser Quelle. Ein Eintrag mit Belegen weiterer Quellen
  erscheint dort nur mit deren Werten, auch beim Veröffentlichungsdatum; sein Verifizierungsstatus bleibt. Ohne weitere
  Belege erscheint er dort nicht. Die Einschränkung wird angezeigt. Eine gesperrte Anzeige betrifft Recherche und
  Detailansicht. Für Angaben und Belege, die der Betreiber selbst erfasst, gelten alle Nutzungsarten als freigegeben.
  Ohne Freigabe der Speicherung ist die Quelle nicht aktivierbar. Es werden keine personenbezogenen Leak-Inhalte und
  keine geleakten Zugangsdaten gezielt gesammelt; Felder einer Quelle, die dafür vorgesehen sind, werden nicht
  importiert. Das System sperrt keine Funktion allein wegen eines kommerziellen Zwecks und fragt diesen nicht ab.
- **Nachweis:** Dokumentierte Betreiberkonfiguration, Herkunftsnachweis und Tests erlaubter und gesperrter Fälle je
  Nutzungsart einschließlich Quellenhinweisen und eines Vorfalls mit Belegen aus einer freigegebenen und einer
  gesperrten Quelle; Liste der importierten Felder je Quelle und Import präparierter Testdaten mit Leak-Feldern, die
  danach nicht gespeichert sind.

### LH-RB-04 — Zeitbezug

- **Art:** technisch
- **Vorgabe:** Zeitpunkte sind eindeutig mit Zeitzonenbezug zu verarbeiten; reine Datumsangaben behalten ihre
  ursprüngliche Genauigkeit. Ereignis-, Veröffentlichungs- und Abrufzeit dürfen nicht gleichgesetzt werden.
- **Nachweis:** Tests mit verschiedenen Zeitzonen, Datumsgrenzen und fehlenden Zeitangaben.

---

## 5. Globale Out-of-Scope-Punkte

- Aktive Angriffe, Scans fremder Systeme, Malware-Ausführung und Darknet-Crawling.
- SIEM-Ersatz, Endpoint Detection and Response und automatisierte Incident Response.
- Vollständige Erfassung aller weltweiten Cyberangriffe oder verbindliche Täterzuordnung.
- KI-basierte Vorhersagen, automatische Übersetzung und automatische Handlungsempfehlungen.
- Betrieb als Dienst oder Server, Anmeldung, Benutzerkonten, Rollen und Zugriff über das Netzwerk.
- Mandantenfähigkeit, Bereitstellung eines gehosteten SaaS-Dienstes und Hochverfügbarkeitscluster.
- Zugesicherte Verfügbarkeitsquote; für Ausfälle gelten die Wiederherstellungsziele aus LH-QA-05.
- Juristische Auslegung fremder Lizenzbedingungen, Beschaffung von Zugangsdaten und Abschluss von Anbieter-Verträgen
  durch die Software.
- Native Desktop- und Mobilanwendungen.
- Push-Benachrichtigungen und automatische E-Mail-Berichte in der initialen Version.

## 6. Glossar

| Begriff | Bedeutung im Lastenheft |
|---|---|
| Vorfall | Gemeldetes Ereignis mit Bezug zu einem möglichen oder tatsächlichen Cyberangriff |
| Nachrichtenmeldung | Bericht einer Nachrichtenquelle, der nicht zwingend einen konkreten Vorfall belegt |
| Quellenmeldung | Einzelner Datensatz einer Vorfallquelle zu einem Vorfall |
| Datenklasse | Vorfall, Nachrichtenmeldung, Schwachstelle oder Bedrohungsindikator |
| Bedrohungsindikator | Technischer Hinweis auf eine mögliche Kompromittierung, kein alleiniger Beweis; kurz Indikator, englisch Indicator of Compromise (IOC) |
| Ransomware | Schadsoftware bzw. Erpressungskampagne mit Bezug zur Verschlüsselung oder zum Datendiebstahl |
| CTI | Cyber Threat Intelligence; strukturierte Informationen über Cyberbedrohungen |
| CVE | Standardisierte Kennung einer öffentlich erfassten Schwachstelle |
| OSV | Open Source Vulnerabilities; Datenbank und Kennungsschema für Schwachstellen in Open-Source-Software |
| CVSS | Standardisiertes Verfahren zur Bewertung des Schweregrads einer Schwachstelle |
| KEV | CISA-Katalog bekanntermaßen ausgenutzter Schwachstellen |
| Akteur | Person oder Gruppe, der ein Angriff zugeschrieben wird oder die ihn für sich beansprucht |
| Anwender | Person, die das System zur Recherche und Auswertung nutzt |
| Betreiber | Person oder Stelle, die das System konfiguriert, fachliche Entscheidungen trifft und den Betrieb verantwortet; kann mit dem Anwender identisch sein |
| Quellenzugang | Zugangsdaten, mit denen das System Daten eines Anbieters abruft (LH-FA-15) |
| Behauptet | Verifizierungsstatus: Es liegt ausschließlich die Behauptung eines Akteurs vor (LH-FA-05) |
| Berichtet | Verifizierungsstatus: Es liegt unabhängige Berichterstattung vor, aber keine Bestätigung (LH-FA-05) |
| Bestätigt | Verifizierungsstatus: Die betroffene Organisation oder zuständige Behörde bestätigt den Vorfall ausdrücklich (LH-FA-05) |
| Unbekannt | Als Verifizierungsstatus: keine klassifizierbare Evidenz vorhanden (LH-FA-05); bei anderen Angaben: Wert liegt nicht vor |
| Zurückgezogen | Kennzeichnung: Die Quelle hat ihre Meldung zurückgenommen; ein Vorfall oder eine Schwachstelle gilt erst als zurückgezogen, wenn das für alle vorhandenen Quellenbelege gilt (LH-FA-05, LH-FA-13) |
| Quellenbeleg | Nachweis der Herkunft eines Eintrags; bei Vorfällen eine Quellenmeldung, eine verknüpfte Nachrichtenmeldung oder ein von Hand erfasster Beleg (LH-FA-05) |
| Ereignisdatum | Zeitpunkt oder Datum des tatsächlichen Ereignisses, soweit bekannt |
| Veröffentlichungsdatum | Zeitpunkt oder Datum der Veröffentlichung einer Meldung; für Vorfälle gilt die Regel aus LH-FA-06, für Schwachstellen die aus LH-FA-10 |
| Abrufzeit | Zeitpunkt der Übernahme aus einer Quelle |
| Vollständig durchlaufen | Lauf, dessen Antwort lesbar war und der alle gelieferten Datensätze verarbeitet hat, auch fehlerhafte (LH-FA-02) |
| Fällig | Das Abrufintervall seit Beginn des letzten Versuchs ist abgelaufen, oder es gab noch keinen Versuch; Einzelheiten in LH-FA-02 |
| Löschvermerk | Eintrag ohne gelöschte Inhalte, der die erneute Aufnahme eines gelöschten oder abgelaufenen Datensatzes oder die Rückkehr eines gelöschten Vorfalls aus einer Sicherung nach den Regeln aus LH-FA-13 verhindert |
| Dublette | Mehrfach erfasste Meldung desselben Sachverhalts |
| p95 | Wert, den 95 Prozent der Messungen nicht überschreiten |
| Referenzlast | Vereinbarte Datenmenge und Parallelität zur Prüfung der Qualitätsziele |

## 7. Historie

Regeln dieser Sektion: Ab Status `Accepted` ist **jede** Änderung an diesem Dokument eine Vertragsänderung — auch das
**Hinzufügen** einer neuen Anforderung. Sie entsteht **nur** aus einem Change Request, nie aus einem ADR oder Slice.
Fußabdruck pro angenommenem CR: Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis" (Baseline-Regelwerk
`grundlagen-source-precedence.md` §Spec-Stratifizierung).

**Einzige Ausnahme: die Tatsachenberichtigung** — eine Stelle, die etwas anderes behauptete, als vereinbart war. Sie
braucht keinen Change Request, wenn sie hier **als solche ausgewiesen** ist und keine Aussage einer Anforderung berührt;
„Verweis" trägt dann `—`. Wer eine Sinn-Änderung so etikettiert, hat die Trennung von Entscheidung und Umsetzung
verloren.

Sind Auftraggeber und Entwickler **dieselbe Person**, fehlt nur die Ticket-Form, nicht der Vorgang. Dann trägt der
**Commit** die Trennung: Die Änderung an dieser Datei liegt in einem eigenen Commit, **vor** dem Slice, der sie umsetzt
— und „Verweis" nennt diesen Vorgang statt eines Tickets.

**Auch hier gilt die Decken-Regel:** keine ADR, kein Slice, kein Carveout, keine Welle, kein Verweis auf
`specification.md` oder `architecture.md` — in keiner Spalte. Kein Spec-Stratum nimmt seine Historie davon aus. Die
Spalte „Verweis" trägt den **externen** CR; der steht außerhalb des Repos und damit außerhalb der Referenz-Richtung. Wer
im Repo bemerkt hat, dass eine Änderung nötig wird, hält das auf seiner Seite fest — etwa in der Closure-Notiz des Slice
(Baseline-Regelwerk `modul-03-spec.md` §Ziel-Form: Akzeptanzkriterium).

| Version | Datum | Änderung | Verweis |
|---|---|---|---|
| 0.1.0 | 2026-12-31 | Initiale Fassung | — |

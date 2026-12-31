# Lastenheft — Cyber Threat Intelligence Monitoring

**Version:** 0.1.0  
**Status:** Draft  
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
keine unterschiedlichen Rechte.

## 2. Stakeholder

| Stakeholder | Rolle | Erwartung |
|---|---|---|
| Auftraggeber | Fachlicher Entscheider | Nachvollziehbares, aktuelles Lagebild |
| Sicherheitsinteressierte / Analysten | Anwender | Gezielte Recherche und statistische Auswertung |
| Softwareentwickler | Integrator | Maschinenlesbarer Zugriff und reproduzierbare Ergebnisse |
| Betreiber | Betrieb | Kontrollierbare Kosten, sichere Konfiguration und Fehlerdiagnose |

## 3. Funktionale Anforderungen

ID-Präfix: LH. Jede Anforderung enthält Happy Path, Boundary, Negative und Out-of-Scope. Ein Pfad kann mehrere Szenarien
enthalten; jedes Szenario steht in einem eigenen Punkt.

### LH-FA-01 — Quellenverwaltung

**Beschreibung:** Das System muss Datenquellen einzeln aktivieren, deaktivieren und konfigurieren können. Je Quelle sind
konfigurierbar: Abrufart (API, automatisierter Export oder manueller Dateiimport), Abrufintervall bei regelmäßig
abgefragten Quellen, erforderliche Zugangsdaten nach LH-FA-15, freigegebene Nutzungsarten nach LH-RB-03, Kostenfreigabe
nach LH-QA-08,
Aufbewahrungsfrist nach LH-FA-13 und bei manuellen Quellen eine Aktualitätsfrist nach LH-QA-02. Der Betreiber wählt die
Quellen selbst und bestätigt vor Nutzung die erforderlichen Berechtigungen und gegebenenfalls Kostenfreigaben. Neue
Installationen beginnen ohne aktivierte externe Quellen. Eine deaktivierte Quelle nimmt keine neuen Daten auf, weder
durch geplanten oder manuellen Abruf noch durch Dateiimport.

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
- **Negative:** Given ein ungültiges Intervall, fehlende erforderliche Zugangsdaten oder fehlende Betreiberbestätigung,
  when die Aktivierung oder ein manueller Abruf angefordert wird, then wird die Aktion mit verständlicher Fehlermeldung
  abgelehnt.
- **Negative:** Given eine deaktivierte Quelle, when ein manueller Abruf oder Dateiimport angefordert wird, then wird er
  mit Hinweis auf die Deaktivierung abgelehnt.

**Out-of-Scope:** Automatische Entdeckung beliebiger neuer Quellen.

---

### LH-FA-02 — Automatisierter Datenimport

**Beschreibung:** Das System muss strukturierte Daten regelmäßig und auf Anforderung importieren. Regelmäßige Abrufe
erfolgen nur, solange die Weboberfläche nach LH-FA-17 gestartet ist; bei deren Start wird ein überfälliger Abruf je
Quelle genau einmal nachgeholt. Auch zulässige
strukturierte Dateien müssen manuell importierbar sein. Quoten und Wartefristen der Quelle gelten auch bei
Wiederholungen. Neue oder geänderte Datensätze müssen übernommen werden; unveränderte Datensätze dürfen nicht
vervielfacht werden. Ein Lauf endet mit genau einem Ergebnis:

- **erfolgreich:** Alle gelieferten Datensätze wurden verarbeitet und waren gültig, oder die gültige Antwort war leer.
- **teilweise erfolgreich:** Mindestens ein gültiger Datensatz wurde übernommen, aber einzelne Datensätze waren
  fehlerhaft oder der Lauf brach vorzeitig ab. Gültige Datensätze bleiben erhalten, fehlerhafte werden gezählt.
- **fehlgeschlagen:** Es wurde kein gültiger Datensatz übernommen und die Antwort war nicht leer und gültig.

Ein Lauf ist **vollständig durchlaufen**, wenn er erfolgreich war oder wenn er teilweise erfolgreich war und alle
gelieferten Datensätze verarbeitet wurden. Nach einem nicht vollständig durchlaufenen Lauf darf ein erneuter Abruf keine
Daten überspringen.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine erreichbare Quelle mit neuen Datensätzen, when ein Abruf erfolgreich endet, then sind diese
  recherchierbar und der Abrufstatus ist gespeichert.
- **Boundary:** Given eine leere gültige Antwort oder eine gültige Exportdatei ohne neue Datensätze, when der Import
  endet, then gilt er als erfolgreich ohne neue Datensätze.
- **Boundary:** Given eine Antwort oder Datei mit einem gültigen und einem ungültigen Datensatz, when sie verarbeitet
  wird, then wird der gültige übernommen, der ungültige gezählt und der Lauf als teilweise erfolgreich und vollständig
  durchlaufen ausgewiesen.
- **Boundary:** Given ein nach der Hälfte der Datensätze abgebrochener Lauf, auch durch Beenden des Programms, when die
  Quelle erneut abgerufen wird, then sind danach alle gelieferten gültigen Datensätze genau einmal vorhanden.
- **Boundary:** Given eine aktivierte Quelle mit einem Intervall von 60 Minuten und ein seit drei Tagen beendetes
  Programm, when die Weboberfläche gestartet wird, then wird die Quelle einmal abgerufen, nicht für jedes versäumte
  Intervall.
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
ihr einen neuen Vorfall anlegen und eine Verknüpfung wieder lösen können. Nachrichtenmeldungen werden nicht als Vorfälle
gezählt.

Vorfälle enthalten, soweit verfügbar, Titel, Organisation, Länder, Branchen, Angriffstypen, mutmaßliche Akteure,
Ereignisdatum, Veröffentlichungsdatum und Quellenreferenz. Ursprüngliche Datenherkunft und erforderliche Quellenhinweise
bleiben auch bei normalisierten Daten nachvollziehbar. Abrufzeit und fehlende Werte müssen eindeutig erkennbar sein.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein vollständiger Datensatz einer strukturierten Vorfallquelle, when er importiert wird, then
  entsteht ein Vorfall, dessen gelieferte Felder einheitlich recherchierbar sind.
- **Happy Path:** Given eine Nachrichtenmeldung und ein bestehender Vorfall, when ein Betreiber beide verknüpft, then
  erscheint die Meldung als Quellenbeleg des Vorfalls und die Entscheidung wird mit Zeitpunkt protokolliert.
- **Boundary:** Given ein Vorfall ohne bekanntes Ereignisdatum oder Land, when er importiert wird, then werden diese
  Werte als unbekannt dargestellt, nicht geschätzt.
- **Boundary:** Given eine importierte Nachrichtenmeldung, die einen Angriff beschreibt, when kein Betreiber sie
  zuordnet, then bleibt sie ausschließlich eine Nachrichtenmeldung.
- **Negative:** Given ein Datensatz ohne verwertbare Identität oder Quellenbezug, when er verarbeitet wird, then wird er
  als fehlerhaft protokolliert und nicht als gültiger Vorfall veröffentlicht.

**Out-of-Scope:** Automatische Erfindung fehlender Fakten; automatische Ableitung von Vorfällen aus Nachrichtentexten.

---

### LH-FA-04 — Dubletten und Quellenbelege

**Beschreibung:** Wiederholte Meldungen derselben Quelle müssen zusammengeführt werden. Quellenübergreifende
Übereinstimmungen müssen als mögliche Dubletten erkennbar sein. Zwei Vorfälle verschiedener Quellen sind mögliche
Dubletten, wenn beide folgenden Bedingungen erfüllt sind:

- Die Organisationsnamen sind gleich, nachdem Groß- und Kleinschreibung, Satzzeichen, mehrfache Leerzeichen und
  Rechtsformzusätze entfernt wurden.
- Die Ereignisdaten liegen höchstens 30 Kalendertage auseinander. Fehlt eines davon, gelten für beide die
  Veröffentlichungsdaten; fehlt auch davon eines, gilt die Bedingung als erfüllt.

Eine quellenübergreifende Zusammenführung erfolgt nur durch dokumentierte Entscheidung eines Betreibers. Sie ist
umkehrbar und erhält alle Quellenbelege. Explizit dokumentierte CVE-/OSV-Aliasse werden als Beziehungen zwischen
Schwachstellenkennungen erhalten; bloße Namensähnlichkeit reicht dafür nicht aus.

**Akzeptanzkriterien:**

- **Happy Path:** Given zwei Meldungen mit derselben stabilen Quellenidentität, when beide importiert werden, then
  existiert nur ein aktueller Quelldatensatz.
- **Happy Path:** Given ein dokumentierter CVE-/OSV-Alias, when nach einer der beiden Kennungen gesucht wird, then ist
  die Schwachstelle unter beiden Kennungen auffindbar.
- **Boundary:** Given zwei Vorfälle verschiedener Quellen zu „Muster GmbH“ und „MUSTER“ mit Ereignisdaten im Abstand von
  30 Tagen, when sie verarbeitet werden, then bleiben sie getrennt und werden als mögliche Dubletten markiert.
- **Boundary:** Given dieselben Vorfälle mit Ereignisdaten im Abstand von 31 Tagen, when sie verarbeitet werden, then
  werden sie nicht als mögliche Dubletten markiert.
- **Boundary:** Given eine irrtümliche Zusammenführung, when ein Betreiber sie rückgängig macht, then bestehen beide
  Vorfälle wieder getrennt mit allen Quellenbelegen.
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

Den Anfangsstatus vergibt das System beim Import nach einer festen, dokumentierten und einsehbaren Regel je Quelle. Jede
spätere Statusänderung entscheidet ein Betreiber; ausgenommen ist die automatische Kennzeichnung zurückgezogener
Vorfälle. Beim Zusammenführen von Vorfällen legt der Betreiber den Status fest. Frühere Status bleiben nachvollziehbar,
Widersprüche werden zusätzlich ausgewiesen.

Zieht eine Quelle ihre Meldung zurück und verbleiben andere Quellenbelege, wird der Vorfall zur erneuten Bewertung durch
einen Betreiber gekennzeichnet und behält bis dahin seinen Status. Verbleibt kein Quellenbeleg, kennzeichnet das System
den Vorfall als **zurückgezogen**. Diese Kennzeichnung besteht zusätzlich zum letzten Verifizierungsstatus und entfällt,
wenn ein neuer Quellenbeleg hinzukommt.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine Behauptung einer Ransomware-Gruppe aus einer Quelle mit der Regel „behauptet“, when sie
  importiert wird, then erscheint der Vorfall als behauptet mit Quellenbezug.
- **Happy Path:** Given ein Vorfall mit verknüpfter ausdrücklicher Bestätigung der betroffenen Organisation, when ein
  Betreiber den Status auf bestätigt setzt, then wird er mit Beleg, Begründung und Zeitpunkt gespeichert.
- **Boundary:** Given ein behaupteter Vorfall, when ein Betreiber unabhängige Berichterstattung ohne Bestätigung
  verknüpft und den Status auf berichtet setzt, then gilt der Vorfall als berichtet und der frühere Status bleibt
  einsehbar.
- **Boundary:** Given ein Vorfall mit einem einzigen Quellenbeleg, when die Quelle ihn zurückzieht, then wird der
  Vorfall als zurückgezogen gekennzeichnet.
- **Boundary:** Given ein Vorfall mit zwei Quellenbelegen, when eine Quelle ihren zurückzieht, then behält der Vorfall
  seinen Status und wird zur erneuten Bewertung gekennzeichnet.
- **Negative:** Given ein Statuswechsel zu bestätigt ohne verknüpften Quellenbeleg, when er angefordert wird, then wird
  er abgelehnt.
- **Negative:** Given ein behaupteter Vorfall, when eine weitere Meldung importiert oder verknüpft wird, then ändert
  sich der Status dadurch nicht automatisch.

**Out-of-Scope:** Forensische Untersuchung der betroffenen Systeme; automatische inhaltliche Bewertung der
Unabhängigkeit.

---

### LH-FA-06 — Recherche und Filterung

**Beschreibung:** Anwender müssen Vorfälle nach Freitext, Zeitraum, Land, Branche, Angriffstyp, Akteur, Quelle,
Verifizierungsstatus und Kennzeichnung als zurückgezogen filtern und sortieren können. Für die Filterung gelten folgende
Regeln:

- **Freitext** durchsucht Titel, Organisation und Akteur ohne Unterscheidung von Groß- und Kleinschreibung und findet
  auch Wortteile.
- **Kombination:** Filter unterschiedlicher Felder werden mit UND kombiniert, mehrere Werte desselben Feldes mit ODER.
- **Zeitraum:** Ereignis- und Veröffentlichungszeitraum sind getrennt auswählbar. Datumsgrenzen sind einschließlich des
  gewählten Kalendertags. „Letzte n Tage“ umfasst den heutigen und die n − 1 vorhergehenden Kalendertage.
- **Veröffentlichungsdatum eines Vorfalls** ist das früheste bekannte Veröffentlichungsdatum seiner nicht
  zurückgezogenen Quellenmeldungen; bei zurückgezogenen Vorfällen das früheste aller Quellenmeldungen.
- **Zeitzone:** Kalendertage beziehen sich auf die vom Betreiber systemweit eingestellte und in der Oberfläche
  angezeigte Zeitzone. Reine Datumsangaben gelten ohne Umrechnung für den genannten Kalendertag.
- **Unbekannte Daten** werden bei Zeitfiltern ausgeschlossen und sind separat auswählbar.
- **Sortierung:** Gleichstände werden stabil nach Vorfall-ID sortiert.

**Akzeptanzkriterien:**

- **Happy Path:** Given Vorfälle aus mehreren Ländern, when Deutschland und die letzten sieben Veröffentlichungstage
  gewählt werden, then erscheinen nur Vorfälle mit Land Deutschland, deren Veröffentlichungsdatum auf heute oder einen
  der sechs vorhergehenden Kalendertage fällt, in der gewählten Sortierung.
- **Boundary:** Given ein Vorfall mit Quellenmeldungen vom 1. und 10. März, when nach dem Veröffentlichungszeitraum 5.
  bis 15. März gefiltert wird, then erscheint er nicht; beim Zeitraum 1. bis 5. März erscheint er.
- **Boundary:** Given keine passenden Vorfälle, when gesucht wird, then erscheint eine leere Ergebnisliste mit
  entsprechendem Hinweis.
- **Negative:** Given ein Enddatum vor dem Startdatum, when gesucht wird, then wird die Abfrage mit verständlichem
  Fehler abgelehnt.

**Out-of-Scope:** Suche in nicht importierten privaten Datenbeständen.

---

### LH-FA-07 — Detailansicht

**Beschreibung:** Jeder Vorfall muss mit verfügbaren Metadaten, Status, Statusverlauf, Kennzeichnungen, Zeitangaben,
Quellenlinks, erforderlichen Anbieterhinweisen und gegebenenfalls widersprüchlichen Angaben angezeigt werden. Die
Veröffentlichungsdaten der einzelnen Quellenmeldungen bleiben sichtbar.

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
zurückgezogen gekennzeichnete Vorfälle werden standardmäßig ausgeschlossen und sind zuschaltbar. Zeitreihen verwenden
die ausdrücklich gewählte Datumsart; für das Veröffentlichungsdatum gilt die Regel aus LH-FA-06.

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
- **Negative:** Given eine nicht erreichbare Quelle, when das Lagebild geöffnet wird, then wird die eingeschränkte
  Aktualität angezeigt und nicht als null Angriffe interpretiert.

**Out-of-Scope:** Prognose zukünftiger Angriffe und Hochrechnung auf alle weltweiten Angriffe.

---

### LH-FA-09 — Maschinenlesbarer Zugriff und Export

**Beschreibung:** Importierte normalisierte Daten aller Datenklassen müssen über eine dokumentierte lesende
Schnittstelle sowie als JSON und CSV exportierbar sein. Filter und stabile Seitennavigation müssen unterstützt werden.
Die Schnittstelle ist nur im Rahmen von LH-QA-11 erreichbar. Hat der Betreiber den Export für eine Quelle nicht
freigegeben, werden deren Daten weder exportiert noch über die lesende Schnittstelle ausgegeben. Lizenzbedingt nicht
exportierbare Felder werden ausgelassen und die Einschränkung wird angezeigt; zulässige Quellenreferenzen bleiben
erhalten.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine gültige gefilterte Abfrage, when Daten exportiert werden, then entsprechen sie der
  Recherche einschließlich zulässiger Quellenbelege und erforderlicher Quellenhinweise.
- **Boundary:** Given mehr Treffer als eine Ergebnisseite umfasst, when alle Seiten eines unveränderten Datenbestands
  abgerufen werden, then fehlen keine Treffer und keine erscheinen doppelt.
- **Boundary:** Given eine Quelle mit einzelnen gesperrten Feldern, when ihre Daten exportiert werden, then fehlen diese
  Felder und die Einschränkung ist ausgewiesen.
- **Negative:** Given eine Quelle ohne Exportfreigabe, when ihre Daten exportiert oder über die Schnittstelle abgerufen
  werden, then werden sie nicht ausgegeben und die Einschränkung ist ausgewiesen.
- **Negative:** Given ungültige Filter, when die Schnittstelle aufgerufen wird, then liefert sie einen dokumentierten
  Fehler und keine Daten.

**Out-of-Scope:** Öffentliche Schreibschnittstelle und unbeschränkte Weiterverteilung lizenzierter Rohdaten.

---

### LH-FA-10 — Schwachstellenrecherche

**Beschreibung:** Das System muss CVE- und Open-Source-Schwachstellen recherchierbar machen, einschließlich betroffener
Produkte, verfügbarer Schweregrade und Kennzeichnung nachweislich ausgenutzter Schwachstellen. Filterbar sind Kennung,
Freitext über Kennung, Beschreibung und Produkt, Produkt, Schweregrad, bekannte Ausnutzung, Quelle und
Veröffentlichungszeitraum; für Freitextvergleich, Kombination, Datumsgrenzen, Zeitzone und unbekannte Daten gelten die
Regeln aus LH-FA-06, Gleichstände werden nach Kennung sortiert. Jede Schwachstelle muss mit ihren verfügbaren Angaben,
Aliassen und Quellenbelegen in einer Detailansicht anzeigbar sein. CVE-Einträge dürfen nicht als einzelne Cyberangriffe
gezählt werden.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine CVE mit CISA-KEV-Eintrag, when sie angezeigt wird, then ist der Nachweis bekannter
  Ausnutzung mit Quelle sichtbar.
- **Happy Path:** Given Schwachstellen mehrerer Produkte, when nach einem Produkt und bekannter Ausnutzung gefiltert
  wird, then erscheinen nur Schwachstellen, die beide Bedingungen erfüllen.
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
angezeigt. Deaktivierte Quellen werden als deaktiviert angezeigt, unabhängig vom letzten Erfolg. Ein teilweise
erfolgreicher Lauf ändert den Zeitpunkt des letzten erfolgreichen Laufs nicht. Bei manuellen Quellen wird der letzte
Dateiimport samt Datenstand angezeigt; ohne eingestellte Aktualitätsfrist wird keine Aktualität zugesichert.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein erfolgreicher Import, when die Betriebsübersicht geöffnet wird, then zeigt sie den letzten
  Versuch, den letzten erfolgreichen Lauf und die Importzahlen.
- **Boundary:** Given eine aktivierte, noch nie abgefragte Quelle, when sie angezeigt wird, then ist ihr Abrufstatus
  „noch nicht abgefragt“ und ihre Aktualität unbekannt.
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
unbekannt); für Kombination, Datumsgrenzen, Zeitzone und unbekannte Daten gelten die Regeln aus LH-FA-06, Gleichstände
werden nach Typ und Wert sortiert. Jeder Indikator muss mit seinen verfügbaren Angaben und Quellenbelegen in einer
Detailansicht anzeigbar sein. Quellenseitig bekannte Gültigkeitsfristen und Rücknahmen müssen berücksichtigt werden.
Abgelaufene oder zurückgezogene Indikatoren werden nicht als aktuell gültig dargestellt; fehlende Gültigkeitsangaben
bleiben unbekannt. URLs müssen als nicht automatisch aufgerufene Daten behandelt werden.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein gültiger Indikator, when er importiert wird, then ist er nach Typ und Wert recherchierbar.
- **Boundary:** Given ein Indikator ohne bekannte Beobachtungszeit, when er angezeigt wird, then bleibt diese unbekannt.
- **Boundary:** Given ein Indikator mit bekanntem Ablaufzeitpunkt, when dieser erreicht ist, then wird der Indikator als
  abgelaufen angezeigt.
- **Boundary:** Given ein Indikator ohne Gültigkeitsfrist, when er angezeigt wird, then ist seine Gültigkeit unbekannt.
- **Negative:** Given ein fehlerhafter Hash oder eine nicht dem angegebenen Typ entsprechende Eingabe, when sie
  importiert wird, then wird der Datensatz abgelehnt und der Fehler protokolliert.

**Out-of-Scope:** Abruf schädlicher URLs, Download oder Ausführung von Malware, automatische Sperrmaßnahmen.

---

### LH-FA-13 — Korrekturen und Datenaufbewahrung

**Beschreibung:** Betreiber müssen Quellenkorrekturen und Rücknahmen aller Datenklassen nachvollziehen sowie zulässige
Aufbewahrungsfristen je Quelle festlegen und Daten bei Fristablauf oder berechtigtem Löschbedarf entfernen können.
Gesetzliche und vertragliche Vorgaben haben Vorrang. Das bloße Fehlen eines Datensatzes in einem zeitlich begrenzten
Feed gilt nicht als Rücknahme.

Gelöschte Inhalte dürfen weder durch erneuten Import noch durch Wiederherstellung einer Sicherung zurückkehren. Dafür
darf ausschließlich ein Löschvermerk aus Quelle, Quellenidentität, Löschzeitpunkt und Löschgrund erhalten bleiben;
gelöschte Inhalte enthält er nicht. Enthält die Quellenidentität selbst zu löschende Angaben, wird sie nur in nicht
rückrechenbarer Form aufbewahrt.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine korrigierte Meldung, when sie erneut importiert wird, then wird der aktuelle Stand
  angezeigt und die Änderung mit zulässigen Metadaten nachvollziehbar dokumentiert.
- **Happy Path:** Given ein vorhandener Datensatz, when ein Betreiber ihn mit Begründung löscht, then ist er aus
  Recherche, Statistik, Export und Schnittstelle entfernt und die Löschung ist ohne die gelöschten Inhalte
  protokolliert.
- **Boundary:** Given eine zurückgezogene Schwachstelle, when die Rücknahme importiert wird, then wird sie nicht mehr
  als aktuell gültig angezeigt; für Vorfälle gilt LH-FA-05.
- **Boundary:** Given ein Datensatz am Ende seiner Aufbewahrungsfrist, when die Frist erreicht wird, then wird er aus
  Recherche, Statistik, Export und Schnittstelle entfernt; läuft die Frist bei beendetem Programm ab, geschieht das beim
  nächsten Start, bevor Daten angezeigt oder ausgegeben werden.
- **Boundary:** Given eine Sicherung, die einen später gelöschten Datensatz enthält, when sie wiederhergestellt wird,
  then ist der Datensatz vor der Freigabe des Systems für Anwender wieder entfernt.
- **Negative:** Given ein gelöschter Datensatz, when die Quelle ihn erneut liefert, then wird er nicht wieder
  aufgenommen.

**Out-of-Scope:** Unbegrenzte Archivierung und Wiederherstellung rechtmäßig gelöschter Inhalte.

---

### LH-FA-14 — Browserbasierte Benutzeroberfläche

**Beschreibung:** Das System muss eine browserbasierte Benutzeroberfläche bereitstellen, über die sämtliche interaktiven
Funktionen ohne Anmeldung nutzbar sind. Dazu gehören Recherche und Auswertung aller vorgesehenen Datenklassen,
Detailansichten, zulässige Exporte, Quellenverwaltung, Quellenzugänge, manuelle Abrufe und Dateiimporte, fachliche
Entscheidungen, Korrekturen, Löschung und Betriebsübersicht. Automatisierte Abrufe und maschinenlesbarer Zugriff bleiben
bei laufendem Programm unabhängig von einem geöffneten Browser nutzbar. Die Oberfläche muss Ladezustände, leere
Ergebnisse und
Fehler unterscheidbar anzeigen.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein vorbereiteter Datenbestand, when ein Anwender die interaktiven Funktionen aus LH-FA-01 bis
  LH-FA-13, LH-FA-15 und LH-FA-16 im Browser ausführt, then sind die jeweiligen fachlichen Ergebnisse ohne Kommandozeile
  oder direkte Schnittstellenaufrufe erreichbar.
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
höchstens einem Abruf unter Einhaltung der Quoten fest, ob der Anbieter den Zugang annimmt. Angezeigt werden Status
(nicht hinterlegt, ungeprüft, gültig, abgelehnt), Zeitpunkt der letzten Prüfung und, soweit bekannt, das Ablaufdatum,
nie die Zugangsdaten selbst; deren Schutz regelt LH-QA-03. Ein optionaler Zugang, der fehlt, verhindert die Aktivierung
der Quelle nicht.

**Akzeptanzkriterien:**

- **Happy Path:** Given eine Quelle mit erforderlichem Zugang, when ein Betreiber gültige Zugangsdaten hinterlegt und
  prüft, then ist der Status gültig und die Quelle kann nach LH-FA-01 aktiviert werden.
- **Boundary:** Given eine Quelle mit optionalem Zugang, when keiner hinterlegt ist, then kann sie aktiviert werden und
  wird ohne Zugang mit den dafür geltenden Quoten abgerufen.
- **Boundary:** Given eine aktivierte Quelle, when ein Betreiber ihren Zugang ersetzt, then verwendet der nächste Abruf
  den neuen Zugang und die gespeicherten Daten der Quelle bleiben unverändert.
- **Boundary:** Given eine aktivierte Quelle mit erforderlichem Zugang, when ein Betreiber ihn nach Bestätigung
  entfernt, then wird die Quelle deaktiviert und die Zugangsdaten sind aus dem Datenbestand gelöscht.
- **Negative:** Given Zugangsdaten, die der Anbieter ablehnt, when sie geprüft oder bei einem Abruf verwendet werden,
  then ist der Status abgelehnt, der Fehler ist als Authentifizierungsfehler ohne die Zugangsdaten sichtbar und bis zur
  Ersetzung oder erneuten Prüfung erfolgen keine weiteren Abrufe mit diesem Zugang.

**Out-of-Scope:** Beschaffung von Zugangsdaten, Registrierung beim Anbieter und Benutzerkonten für das System selbst.

---

### LH-FA-16 — Nachrichtenrecherche

**Beschreibung:** Anwender müssen Nachrichtenmeldungen getrennt von Vorfällen recherchieren können. Filterbar sind
Freitext über den Titel, Veröffentlichungszeitraum, Quelle und Verknüpfung mit einem Vorfall (verknüpft, nicht
verknüpft); für Freitextvergleich, Kombination, Datumsgrenzen, Zeitzone und unbekannte Daten gelten die Regeln aus
LH-FA-06, Gleichstände werden nach Meldungs-ID sortiert. Maßgeblich ist das Veröffentlichungsdatum der Meldung selbst.
Jede Meldung muss mit Titel, Quelle, Quellenlink, Veröffentlichungsdatum, Abrufzeit, erforderlichen Quellenhinweisen und
verknüpften Vorfällen in einer Detailansicht anzeigbar sein.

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
ein laufendes Programm zu.

**Akzeptanzkriterien:**

- **Happy Path:** Given ein installiertes Programm, when der Anwender die Weboberfläche startet, then wird die lokale
  Adresse ausgegeben und die Oberfläche ist darunter im Browser erreichbar.
- **Happy Path:** Given eine aktivierte Quelle, when der Befehl zum einmaligen Abruf ausgeführt wird, then wird sie nach
  den Regeln aus LH-FA-02 abgerufen, das Ergebnis wird ausgegeben und das Programm beendet sich.
- **Boundary:** Given ein erster Start ohne vorhandenen Datenbestand, when die Weboberfläche gestartet wird, then wird
  ein leerer Datenbestand angelegt und das System ist ohne weitere Einrichtung nutzbar.
- **Boundary:** Given ein laufender Import, when der Anwender das Programm beendet, then endet es innerhalb von zehn
  Sekunden, bereits übernommene gültige Daten bleiben erhalten und kein Prozess des Systems läuft weiter.
- **Negative:** Given ein laufendes Programm, when ein zweiter Befehl auf denselben Datenbestand zugreifen soll, then
  wird er mit verständlicher Meldung und Fehlerstatus abgelehnt und der Datenbestand bleibt unverändert.
- **Negative:** Given ein unbekannter Befehl oder eine ungültige Option, when er ausgeführt wird, then erscheinen eine
  verständliche Meldung und ein Verweis auf die Hilfe, und das Programm endet mit Fehlerstatus.

**Out-of-Scope:** Betrieb als Hintergrunddienst, automatischer Start mit dem Betriebssystem und Recherche über die
Kommandozeile.

---


## 4. Nichtfunktionale Anforderungen und Randbedingungen

**Referenzlast:** 100.000 Vorfälle, 1.000.000 Nachrichtenmeldungen, 500.000 Schwachstellen, 500.000
Bedrohungsindikatoren, fünf gleichzeitig laufende Suchabfragen. **Referenzsystem:** 4 vCPU, 16 GiB RAM, SSD.

### LH-QA-01 — Performance

- **Anforderung:** Die p95-Antwortzeit interaktiver Suchabfragen, vom Auslösen im Browser bis zur sichtbaren
  Ergebnisliste der ersten Seite, beträgt je Abfrageart höchstens zwei Sekunden bei Referenzlast und laufendem Import,
  ohne externe Live-Abfragen. Abfragearten sind Freitext-, Länder-, Zeit-, Status- und kombinierte Filterabfragen über
  Vorfälle sowie Freitextabfragen über Nachrichtenmeldungen. Fehler zählen als nicht erfüllte Abfragen.
- **Messmethode:** Reproduzierbarer browsergestützter Lasttest auf dem Referenzsystem mit mindestens 100 Abfragen je
  Abfrageart; fünf gleichzeitig laufende Suchabfragen, laufender Import, dokumentierter Testdatenbestand und getrennte
  p95-Auswertung je Abfrageart.

### LH-QA-02 — Aktualität

- **Anforderung:** Das System weist je Quelle genau einen der Werte aktuell, veraltet oder unbekannt aus. Eine
  aktivierte, regelmäßig abgefragte Quelle ist veraltet, wenn die Zeit seit ihrem letzten vollständig durchlaufenen Lauf
  (LH-FA-02) das Doppelte des konfigurierten Intervalls überschreitet, sonst aktuell. Ohne vollständig durchlaufenen
  Lauf ist die Aktualität unbekannt. Für manuelle Quellen gilt die vom Betreiber eingestellte Frist seit dem Datenstand
  des letzten Imports; ohne Frist ist die Aktualität unbekannt. Das Abrufintervall hält die Nutzungsbedingungen der
  Quelle ein. Der Abrufstatus bleibt von der Aktualität unabhängig.
- **Messmethode:** Zeitgesteuerter Integrationstest mit kontrollierter Quelle, simuliertem Ausfall und einer Quelle mit
  dauerhaft fehlerhaftem Datensatz.

### LH-QA-03 — Sicherheit: Zugangsdaten

- **Anforderung:** Zugangsdaten der Quellen erscheinen weder in Versionsverwaltung, Exporten, Logs noch Fehlermeldungen.
  Gespeichert sind sie in Datenbestand und Sicherungen nur verschlüsselt; der Schlüssel liegt nicht in derselben
  Sicherung. Die Oberfläche zeigt gespeicherte Zugangsdaten nicht wieder an, sondern erlaubt nur deren Ersetzung oder
  Entfernung.
- **Messmethode:** Secret-Scan des Repositorys; Suche nach bekannten Testgeheimnissen in Exporten, Logs, Datenbestand,
  Sicherungen und Antworten der Oberfläche.

### LH-QA-04 — Datenintegrität

- **Anforderung:** Dreimaliger Import identischer Quelldaten verändert die Anzahl eindeutiger Datensätze nach dem ersten
  Import nicht. Ein abgebrochener Import darf keine bereits gültigen Daten löschen.
- **Messmethode:** Wiederholungs- und Abbruchtests mit festen Testdaten.

### LH-QA-05 — Wiederherstellbarkeit

- **Anforderung:** Beim Start der Weboberfläche sichert das Programm den Datenbestand, bevor es Quellen abruft, wenn die
  letzte abgeschlossene Sicherung älter als 24 Stunden ist. Danach ist, solange das Programm läuft, der Datenstand der
  letzten abgeschlossenen Sicherung zu keinem Zeitpunkt älter als 24 Stunden, die Dauer der Sicherung eingerechnet.
  Sicherungen sind zusätzlich jederzeit auf Anforderung möglich. Die Wiederherstellung dauert auf dem Referenzsystem
  höchstens vier Stunden. Eine fehlgeschlagene Sicherung wird dem Betreiber angezeigt.
- **Messmethode:** Dokumentierter Backup- und Restore-Test bei Referenzlast; Auswertung von Datenstand und Abschlusszeit
  aufeinanderfolgender Sicherungen; Start nach mehr als 24 Stunden Stillstand; Test mit fehlgeschlagener Sicherung.

### LH-QA-06 — Wartbarkeit

- **Anforderung:** Eine zusätzliche Datenquelle kann ohne Änderung bestehender Quellenverträge oder fachlicher
  Funktionen integriert werden; für jede Quelle existieren automatisierte Tests für Erfolg, leere Antwort und Fehler.
- **Messmethode:** Integration einer Testquelle ohne Änderung bestehender Quellenverträge oder fachlicher Funktionen;
  Regressionstests bestehender Quellen und Test des unabhängigen Betriebs bei deaktivierter oder ausgefallener
  Testquelle.

### LH-QA-07 — Bedienbarkeit

- **Anforderung:** Alle interaktiven Funktionen nach LH-FA-14 einschließlich Navigation, Status- und Fehlermeldungen
  sind deutschsprachig bedienbar; fremdsprachige Originaldaten bleiben unverändert nachvollziehbar. Bei einer
  Ansichtsbreite von 320 bis 1920 CSS-Pixeln bleiben alle Bedienelemente erreichbar; breite Datentabellen dürfen
  innerhalb ihres Bereichs horizontal scrollbar sein.
- **Messmethode:** Manueller Abnahmetest aller interaktiven Funktionen bei 320, 768 und 1920
  CSS-Pixeln; Prüfung auf erreichbare Bedienelemente und darauf, dass jede Fehlermeldung Ursache und mögliche Abhilfe
  auf Deutsch nennt.

### LH-QA-08 — Betriebskosten

- **Anforderung:** Keine kostenpflichtigen externen Abrufe ohne ausdrückliche Freigabe des Betreibers. Bei unbekanntem
  Tarif bleibt der Abruf bis zur ausdrücklichen Betreiberfreigabe gesperrt; bekannte nicht freigegebene Mehrkosten
  sperren den Abruf. Eine automatische Ermittlung von Anbietertarifen ist nicht gefordert.
- **Messmethode:** Tests mit fehlender und vorhandener Betreiberfreigabe sowie bekannten nicht freigegebenen Mehrkosten.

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
  Werkzeug, Soll und Ist.
- **Messmethode:** Prüflauf in unveränderter Umgebung sowie mit entferntem Werkzeug und mit abweichender Go-Version.

### LH-RB-01 — Betriebsumgebung

- **Art:** technisch
- **Vorgabe:** Das System ist ein in Go geschriebenes Kommandozeilenprogramm für Linux, das auf dem Rechner des
  Anwenders läuft. Es wird als eine ausführbare Datei ausgeliefert, die die Weboberfläche enthält, und benötigt zur
  Laufzeit weder Container noch weitere Dienste wie einen Datenbankserver. Der Build ist reproduzierbar. Daten
  überstehen das Beenden und Neustarten des Programms.
- **Nachweis:** Start der ausführbaren Datei auf einem sauberen Linux-System ohne Docker und Datenbankserver; Neustart
  und Datenvergleich; Prüfung, dass nach dem Beenden kein Prozess weiterläuft; zwei Builds desselben Stands mit
  identischem Ergebnis.

### LH-RB-02 — Externe Datenquellen

- **Art:** technisch
- **Vorgabe:** Die initiale Version muss Integrationen für alle sieben Quellen Ransomware.live, EuRepoC, GDELT, CISA
  KEV, NVD, OSV und ThreatFox enthalten. Jede Quelle ist unabhängig auswählbar; keine Quelle und kein Anbieter-Vertrag
  ist für den Grundbetrieb erforderlich. Die Anbindung erfolgt über zulässige maschinenlesbare Schnittstellen oder
  Datenexporte. EuRepoC darf per Dateiimport angebunden werden. Der Betreiber stellt erforderliche Zugangsdaten und
  Nutzungsfreigaben bereit. Fehlende Freigaben oder Zugangsdaten betreffen ausschließlich die Inbetriebnahme der
  jeweiligen Quelle und blockieren weder Lastenheftfreigabe noch Softwareabnahme, sofern die vereinbarten Funktionen mit
  repräsentativen Testdaten und dokumentierten Schnittstellenverträgen nachgewiesen werden. Ein solcher Nachweis ersetzt
  keinen Live-Integrationstest; dessen Status bleibt sichtbar.
- **Nachweis:** Quellenmatrix mit Datenklasse, Abrufart und Anfangsstatusregel je Quelle, unabhängige Aktivierungs- und
  Deaktivierungstests, Vertragstests mit repräsentativen Testdaten für alle sieben Quellen; Live-Test je tatsächlich in
  Betrieb genommener Quelle.

### LH-RB-03 — Nutzungsrechte und Datenschutz

- **Art:** rechtlich
- **Vorgabe:** Der Betreiber verantwortet Beschaffung und Einhaltung der erforderlichen Nutzungsrechte,
  Anbieter-Verträge und Datenschutzpflichten seines Betriebs. Das System erhält die ursprüngliche Datenherkunft auch bei
  Zusammenführung und unterstützt erforderliche Quellen- und Anbieterhinweise. Je Quelle gibt der Betreiber folgende
  Nutzungsarten einzeln frei: Speicherung, Anzeige, Auswertung in Statistiken und Export einschließlich lesender
  Schnittstelle. Nicht freigegebene Nutzungsarten werden verhindert; ohne Freigabe der Speicherung ist die Quelle nicht
  aktivierbar. Es werden keine personenbezogenen Leak-Inhalte und keine geleakten Zugangsdaten gezielt gesammelt; Felder
  einer Quelle, die dafür vorgesehen sind, werden nicht importiert. Die eigenen rechtlichen Pflichten des
  Softwareanbieters, insbesondere bei mitgelieferten Daten oder eigener Weitergabe, bleiben unberührt. Keine pauschale
  Beschränkung auf nichtkommerzielle Nutzung.
- **Nachweis:** Dokumentierte Betreiberkonfiguration, Herkunftsnachweis und Tests erlaubter und gesperrter Fälle je
  Nutzungsart einschließlich Quellenhinweisen; Liste der importierten Felder je Quelle und Import präparierter Testdaten
  mit Leak-Feldern, die danach nicht gespeichert sind.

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
- Zugesicherte Verfügbarkeitsquote; für Ausfälle gelten die Wiederherstellungsziele aus
  LH-QA-05.
- Juristische Auslegung fremder Lizenzbedingungen, Beschaffung von Zugangsdaten und Abschluss von Anbieter-Verträgen
  durch die Software.
- Native Desktop- und Mobilanwendungen.
- Push-Benachrichtigungen und automatische E-Mail-Berichte in der initialen Version.

## 6. Glossar

| Begriff | Bedeutung im Lastenheft |
|---|---|
| Vorfall | Gemeldetes Ereignis mit Bezug zu einem möglichen oder tatsächlichen Cyberangriff |
| Nachrichtenmeldung | Bericht einer Nachrichtenquelle, der nicht zwingend einen konkreten Vorfall belegt |
| Quellenmeldung | Einzelner Datensatz einer Quelle zu einem Vorfall |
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
| Zurückgezogen | Kennzeichnung: Die Quelle hat ihre Meldung zurückgenommen; bei Vorfällen verbleibt kein Quellenbeleg (LH-FA-05) |
| Quellenbeleg | Referenz auf Herkunft und gegebenenfalls Beleg einer konkreten Aussage |
| Ereignisdatum | Zeitpunkt oder Datum des tatsächlichen Ereignisses, soweit bekannt |
| Veröffentlichungsdatum | Zeitpunkt oder Datum der Veröffentlichung einer Meldung; für Vorfälle gilt die Regel aus LH-FA-06 |
| Abrufzeit | Zeitpunkt der Übernahme aus einer Quelle |
| Vollständig durchlaufen | Lauf, der alle gelieferten Datensätze verarbeitet hat (LH-FA-02) |
| Dublette | Mehrfach erfasste Meldung desselben Sachverhalts |
| p95 | Wert, den 95 Prozent der Messungen nicht überschreiten |
| Referenzlast | Vereinbarte Datenmenge und Parallelität zur Prüfung der Qualitätsziele |

## 7. Historie

| Version | Datum | Änderung | Verweis |
|---|---|---|---|
| 0.1.0 | 2026-12-31 | Initiale Fassung | — |

# Requirements-Baseline

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.3 |
| Meilenstein | M2 – Requirements-Baseline |
| Status | Entwurf zur Freigabe |
| Umfang | 31 übergeordnete Systemanforderungen |

## 1. Zielsetzung

Die Requirements-Baseline beschreibt die funktionalen
und nicht-funktionalen Anforderungen sowie die
verbindlichen technischen Vorgaben des RPi-JUS.

Sie dient als Grundlage für die Systemarchitektur,
Implementierung, Verifikation und Validierung.

Grundlagen:
- [Vision, Mission und Value](vision_mission_value.md)
- [Ziele-Mittel-Hierarchie](goal_hierarchy.md)
- [Stakeholderanalyse](stakeholder_analysis.md)
- [Use-Case-Modell](use_cases.md)

## 2. Klassifizierung und Priorisierung

| Typ | Präfix | Anzahl |
|---|---|---:|
| Funktionale Anforderungen | FA | 16 |
| Nicht-funktionale Anforderungen | NFA | 9 |
| Constraints | C | 6 |
| Gesamt | | 31 |

```mermaid
pie showData
    title Verteilung der Systemanforderungen
    "Funktionale Anforderungen" : 16
    "Nicht-funktionale Anforderungen" : 9
    "Constraints" : 6
```

### 2.1 Priorisierung nach MoSCoW

| Priorität | Bedeutung |
|---|---|
| M – Must have | Zwingend erforderlich |
| S – Should have | Wichtig, aber nicht zwingend erforderlich |
| C – Could have | Optional bei ausreichenden Ressourcen |
| W – Won't have | Nicht Bestandteil dieser Projektversion |
| M* | Vorgeschlagene Muss-Anforderung, noch abzustimmen |

## 3. Funktionale Anforderungen

| ID | Bezeichnung | Systemanforderung | Priorität | Use Case |
|---|---|---|---|---|
| FA-01 | Profilverwaltung | Das System muss das Anlegen und Ändern eines individuellen Suchprofils mit E-Mail-Adresse, Rollentitel, Arbeitsort und Suchumkreis ermöglichen. | M | UC-01 |
| FA-02 | Eingabevalidierung | Das System muss Profilangaben und Konfigurationswerte vor ihrer Übernahme auf Gültigkeit prüfen. | M* | UC-01, UC-02 |
| FA-03 | Intervallkonfiguration | Das System muss die Konfiguration des automatischen Suchintervalls ermöglichen. | M | UC-02 |
| FA-04 | Suchlaufauslösung | Das System muss Suchläufe automatisch nach Ablauf des konfigurierten Intervalls sowie auf manuelle Anforderung auslösen können. | M | UC-03 |
| FA-05 | Stellenabruf | Das System muss Stellenangebote entsprechend den hinterlegten Suchkriterien abrufen. | M | UC-03 |
| FA-06 | Duplikatvermeidung | Das System muss bereits gemeldete Stellenangebote erkennen und innerhalb der festgelegten Speicherfrist von einer erneuten regulären Benachrichtigung ausschließen. | M* | UC-03 |
| FA-07 | Relevanzbewertung | Das System muss neue Stellenangebote anhand des Suchprofils und vorhandener positiver Referenzen hinsichtlich ihrer Passung bewerten. | M | UC-04 |
| FA-08 | Sortierung und Filterung | Das System muss Stellenangebote entsprechend ihrer Passung sortieren und anhand eines festgelegten Relevanzkriteriums filtern. | M | UC-04 |
| FA-09 | Benachrichtigung | Das System muss die zu meldenden Stellenangebote einschließlich eindeutig zuordenbarer Stellen-IDs an die NutzerIn übermitteln. | M | UC-05 |
| FA-10 | Feedbackverarbeitung | Das System muss zurückgemeldete Stellen-IDs erfassen, validieren und den entsprechenden Stellenangeboten zuordnen. | M | UC-06 |
| FA-11 | Referenzspeicherung | Das System muss gültige positive Rückmeldungen dauerhaft speichern und für nachfolgende Bewertungen bereitstellen. | M | UC-04, UC-06 |
| FA-12 | Statusanzeige | Das System muss seinen aktuellen Betriebszustand einschließlich der Betriebsbereitschaft nach einem Systemstart und auftretender Fehlerzustände erkennbar darstellen. | M | UC-07, UC-09 |
| FA-13 | Fehlerbehandlung | Das System muss definierte Betriebs- und Schnittstellenfehler einschließlich einer unterbrochenen Netzwerkverbindung erkennen und entsprechend einer festgelegten Fehlerstrategie behandeln. | M* | Übergreifend, UC-09 |
| FA-14 | Temperaturerfassung | Das System muss ab Aufnahme des Systembetriebs regelmäßig die für die Kühlung relevante Temperatur erfassen. | M | UC-08, UC-09 |
| FA-15 | Aktive Kühlung | Das System muss die aktive Kühlung selbstständig entsprechend dem erfassten thermischen Zustand anpassen. Die Kühlfunktion muss unabhängig von der Netzwerkverfügbarkeit und der Ausführung eines Suchlaufs verfügbar sein, solange eine geeignete Stromversorgung besteht. | M | UC-08, UC-09 |
| FA-16 | Automatische Betriebsaufnahme | Das System muss bei Inbetriebnahme und nach Wiederherstellung der Stromversorgung selbstständig starten, die gespeicherte Konfiguration laden und die erforderlichen Systemfunktionen initialisieren. | M* | UC-09 |

## 4. Nicht-funktionale Anforderungen

| ID | Qualitätsmerkmal | Systemanforderung | Priorität |
|---|---|---|---|
| NFA-01 | Betriebszuverlässigkeit | Das System muss unter definierten infrastrukturellen Betriebsbedingungen mindestens 14 Tage ohne ungeplanten manuellen Eingriff betrieben werden können. Nach Wiederherstellung der Stromversorgung muss die Betriebsbereitschaft innerhalb einer festgelegten Wiederanlaufzeit erreicht werden. | M* |
| NFA-02 | Fehlertoleranz | Der Ausfall eines externen Dienstes oder der Netzwerkverbindung darf nicht zum unkontrollierten Absturz des Gesamtsystems führen. Nicht betroffene lokale Systemfunktionen müssen weiterhin verfügbar bleiben. | M* |
| NFA-03 | Datenpersistenz | Gespeicherte Profile, bereits gemeldete Stellen und positive Referenzen müssen einen Systemneustart sowie eine ungeplante Unterbrechung der Stromversorgung ohne Verlust bestätigter Daten überstehen. | M |
| NFA-04 | Leistung | Ein Suchlauf mit bis zu 50 neuen Stellenangeboten soll unter definierten Schnittstellenbedingungen innerhalb von fünf Minuten abgeschlossen werden. | S |
| NFA-05 | Thermische Stabilität | Das System muss unter definierten Last-, Aufstellungs- und Umgebungsbedingungen eine festgelegte maximale Betriebstemperatur einhalten. | M |
| NFA-06 | Sicherheit und Datenschutz | Das System muss personenbezogene Daten und Zugangsdaten vor unbefugtem Zugriff und unnötiger Weitergabe schützen. | M* |
| NFA-07 | Bedienbarkeit | Das System soll eine verständliche Bedienung und Informationsbereitstellung ermöglichen. | S |
| NFA-08 | Wartbarkeit und Testbarkeit | Das System soll eine nachvollziehbare Fehlerdiagnose und die isolierte Überprüfung seiner wesentlichen Funktionen ermöglichen. | S |
| NFA-09 | Wirtschaftlichkeit und Ressourceneffizienz | Das System soll innerhalb eines festgelegten Kosten- und Ressourcenbudgets betrieben werden können. | S |

Die quantitativen Zielwerte stellen vorläufige
Festlegungen dar und müssen vor der Freigabe
bestätigt werden.

## 5. Constraints

| ID | Bezeichnung | Verbindliche Lösungsvorgabe | Priorität | Quelle |
|---|---|---|---|---|
| C-01 | Hardwareplattform | Realisierung auf einem Raspberry Pi | M | Grundaufgabe |
| C-02 | Datenquelle | Nutzung des Stellenfeeds der Bundesagentur für Arbeit mittels API | M | Grundaufgabe |
| C-03 | KI-Technologie | Stellenbewertung mittels LLM über einen API-Aufruf | M | Grundaufgabe |
| C-04 | Kommunikation | Benachrichtigung per E-Mail und Feedback per Antwortmail | M | Grundaufgabe |
| C-05 | Hardwarebedienung | Statusanzeige mittels LED und manuelle Suchlaufauslösung mittels Taster | M | Grundaufgabe |
| C-06 | Aktive Kühlung | Temperaturabhängige aktive Kühlung mittels Lüfter im Dauerbetrieb | M | Schwerpunktthema |

## 6. Akzeptanzkriterien und Verifikationsmethoden

### 6.1 Funktionale Anforderungen

| ID | Akzeptanzkriterium | Verifikationsmethode |
|---|---|---|
| FA-01 | Alle vier Pflichtfelder können gespeichert, geladen und geändert werden. | Funktionstest |
| FA-02 | Fehlende Pflichtfelder, ungültige E-Mail-Adressen sowie unzulässige Suchradien und Intervalle werden zurückgewiesen. | Äquivalenzklassen, Grenzwertanalyse |
| FA-03 | Das Suchintervall kann ohne Quellcodeänderung geändert werden und wird bei zukünftigen Suchläufen berücksichtigt. | Funktionstest |
| FA-04 | Automatischer Suchlauf und manuelle Auslösung funktionieren. Ein zulässiger Tastendruck löst genau einen Suchlauf aus. Es werden keine parallelen Suchläufe gestartet. | Funktions- und Hardwaretest |
| FA-05 | Hinterlegte Suchparameter werden korrekt an die BA-API übergeben und gültige Stellendaten verarbeitet. | Schnittstellentest |
| FA-06 | Bereits gemeldete Stellen werden innerhalb der vereinbarten Speicherfrist nicht erneut gemeldet. | Funktionstest |
| FA-07 | Neue Stellen erhalten einen gültigen Passungswert. Vorhandene positive Referenzen werden bei der Bewertung berücksichtigt. | Mock-Test, Prompt-Review |
| FA-08 | Stellen werden absteigend nach Passungswert sortiert. Angebote unterhalb des festgelegten Schwellwertes werden ausgeschlossen. | Grenzwertanalyse, Entscheidungstabelle |
| FA-09 | Meldbare Angebote werden mit eindeutigen IDs an die hinterlegte Adresse gesendet. Ohne meldbare Angebote erfolgt keine E-Mail. | End-to-End-Test |
| FA-10 | Gültige Stellen-IDs werden aus autorisierten Rückmeldungen extrahiert und zugeordnet. Ungültige Rückmeldungen werden gemäß Fehlerstrategie behandelt. | Äquivalenzklassen |
| FA-11 | Positive Referenzen bleiben nach einem Neustart verfügbar und werden bei zukünftigen Bewertungen berücksichtigt. | Neustarttest, Schnittstellentest |
| FA-12 | Die Zustände Bereit, Suchlauf aktiv und Fehler sind auch nach einem Neustart korrekt unterscheidbar. | Zustandsbasierter Test |
| FA-13 | Definierte Betriebs-, Schnittstellen-, Netzwerk- und Temperaturfehler werden erkannt, protokolliert und gemäß Fehlerstrategie behandelt. | Fehlerinjektion |
| FA-14 | Die Temperaturerfassung startet automatisch und erfolgt während des Systembetriebs im festgelegten Messintervall. Ungültige Messwerte werden erkannt. | Zeitmessung, Logprüfung, Fehlerinjektion |
| FA-15 | Die Lüfteransteuerung entspricht der festgelegten temperaturabhängigen Regelcharakteristik und funktioniert unabhängig von Suchlauf und Netzwerkverfügbarkeit. | Grenzwertanalyse, HiL-Test |
| FA-16 | Bei Inbetriebnahme und nach Stromwiederkehr werden die gespeicherte Konfiguration geladen und die erforderlichen Funktionen ohne manuellen Eingriff initialisiert. | Neustarttest |

### 6.2 Nicht-funktionale Anforderungen

| ID | Akzeptanzkriterium | Verifikationsmethode |
|---|---|---|
| NFA-01 | Mindestens 14 Tage Betrieb ohne ungeplanten manuellen Eingriff. Wiederanlauf innerhalb der vereinbarten Zeitgrenze. | Dauerbetriebs- und Neustarttest |
| NFA-02 | Kein unkontrollierter Absturz bei Ausfall von BA-API, LLM, E-Mail-Dienst oder Netzwerk. Nicht betroffene lokale Funktionen bleiben verfügbar. | Fehlerinjektion |
| NFA-03 | Kein Verlust bestätigter Profile, Stellen-IDs und Referenzen nach Neustart oder ungeplanter Stromunterbrechung. | Persistenztest |
| NFA-04 | Suchlauf mit bis zu 50 neuen Stellen innerhalb von 300 Sekunden unter definierten Schnittstellenbedingungen. | Zeitmessung |
| NFA-05 | Maximaltemperatur und Reaktionszeit werden unter spezifizierten Last-, Aufstellungs- und Umgebungsbedingungen eingehalten. Keine kühlungsbedingten Funktionsbeeinträchtigungen. | Thermischer Lasttest, HiL-Test, Integrationstest |
| NFA-06 | Keine Zugangsdaten im Quellcode oder Abgabe-ZIP. Verschlüsselte externe Kommunikation, keine Übertragung der Nutzer-E-Mail-Adresse an das LLM und Umsetzung des definierten Löschverfahrens. | Code-, Prompt- und Schnittstellenreview |
| NFA-07 | LED-Reaktion auf akzeptierten Tastendruck innerhalb einer Sekunde. Benachrichtigung auf definiertem Smartphone ohne horizontales Scrollen lesbar. | Zeitmessung, Bedienbarkeitstest |
| NFA-08 | Betriebs- und Fehlerereignisse werden protokolliert. Externe Dienste und Temperaturwerte können simuliert werden. Dienstanbieter sind über definierte Schnittstellen austauschbar. | Architekturreview, Logprüfung, SiL-Test |
| NFA-09 | LLM-Kosten maximal 5 EUR pro Monat im vereinbarten Nutzungsprofil. Mittlere CPU-Auslastung unter 50 Prozent und keine Swap-Nutzung im definierten Normalbetrieb. | Kostenanalyse, Ressourcenmonitoring |

### 6.3 Constraints

| ID | Akzeptanzkriterium | Verifikationsmethode |
|---|---|---|
| C-01 | System ist auf Raspberry Pi betriebsfähig. | Inspektion, Demonstration |
| C-02 | Stellendaten werden über die BA-API bezogen. | Schnittstellentest |
| C-03 | Stellenbewertung erfolgt über eine LLM-API. | Schnittstellentest |
| C-04 | E-Mail-Versand und Feedback per Antwortmail funktionieren. | End-to-End-Test |
| C-05 | LED und Taster erfüllen ihre vorgesehenen Funktionen. | Hardwaretest |
| C-06 | Lüfter ist integriert und wird temperaturabhängig angesteuert. | Inspektion, HiL-Test |

SiL = Software-in-the-Loop  
HiL = Hardware-in-the-Loop

## 7. Schwerpunktthema – Aktive Kühlung

### 7.1 Thermische Detailanforderungen

| ID | Übergeordnete Anforderung | Detailanforderung |
|---|---|---|
| FA-14.1 | Temperaturerfassung | Die relevante Betriebstemperatur muss regelmäßig erfasst werden. |
| FA-14.2 | Temperaturerfassung | Fehlende oder ungültige Temperaturwerte müssen erkannt werden. |
| FA-15.1 | Aktive Kühlung | Bei steigendem Kühlbedarf muss der Lüfter aktiviert bzw. seine Kühlleistung erhöht werden. |
| FA-15.2 | Aktive Kühlung | Bei sinkendem Kühlbedarf muss die Kühlleistung reduziert bzw. der Lüfter deaktiviert werden können. |
| FA-15.3 | Aktive Kühlung | Die Kühlfunktion muss unabhängig von der Ausführung eines Suchlaufs und der Netzwerkverfügbarkeit während des Systembetriebs verfügbar sein. |
| FA-13.1 | Fehlerbehandlung | Bei Ausfall der Temperaturerfassung muss eine definierte Schutzreaktion erfolgen. |
| FA-13.2 | Fehlerbehandlung | Erkannte unzureichende Kühlwirkung muss gemäß einer festgelegten Schutzstrategie behandelt werden. |
| NFA-05.1 | Thermische Stabilität | Die maximal zulässige Betriebstemperatur darf im spezifizierten Normal- und Lastbetrieb nicht überschritten werden. |
| NFA-05.2 | Thermische Stabilität | Die Kühlung muss innerhalb einer festgelegten Reaktionszeit auf steigenden Kühlbedarf reagieren. |
| NFA-05.3 | Thermische Stabilität | Der Kühlbetrieb darf die ordnungsgemäße Ausführung der übrigen Systemfunktionen nicht beeinträchtigen. |

Die Detailanforderungen konkretisieren die
übergeordneten Systemanforderungen und werden
bei der späteren Testfallspezifikation separat
berücksichtigt.

### 7.2 Thermische Parameter

| Parameter | Vorschlagswert | Status |
|---|---|---|
| Regelgröße | CPU-Temperatur | Offen |
| Temperaturmessintervall | 1 s | Offen |
| Maximale Reaktionszeit | 2 s | Offen |
| Einschalttemperatur | 60 °C | Offen |
| Ausschalttemperatur | 50 °C | Offen |
| Hysterese | 10 °C | Offen |
| Maximale Betriebstemperatur | 75 °C | Offen |
| Umgebungstemperatur beim Lasttest | 20–25 °C | Offen |
| Dauerbetriebstest | 14 Tage | Offen |
| Schutzreaktion bei Sensorausfall | Lüfter nach Möglichkeit aktivieren und Fehler melden | Offen |
| Lüfterausfallerkennung | Noch festzulegen | Offen |

Die genannten Temperaturen und Zeitgrenzen sind
keine bestätigten Hardwaregrenzwerte.

Die Ein- und Ausschaltschwellen sowie die Hysterese
gelten ausschließlich für die vorgeschlagene
Variante einer Zweipunktregelung. Die endgültige
Regelstrategie wird im Architekturentwurf festgelegt.

### 7.3 Beispielhafte Regelcharakteristik

| Temperaturbereich | Erwartetes Systemverhalten |
|---|---|
| T ≤ 50 °C | Lüfter AUS |
| 50 °C < T < 60 °C | Vorherigen Lüfterzustand beibehalten |
| 60 °C ≤ T ≤ 75 °C | Lüfter AN |
| T > 75 °C | Lüfter AN und definierte Schutzreaktion |
| Temperaturwert ungültig | Definierte Schutzreaktion |

```mermaid
stateDiagram-v2

    direction LR

    state "Lüfter AUS" as OFF
    state "Lüfter AN" as ON
    state "Schutzreaktion" as ERROR

    OFF --> ON: T ≥ 60 °C
    ON --> OFF: T ≤ 50 °C

    OFF --> OFF: T < 60 °C
    ON --> ON: 50 °C < T ≤ 75 °C

    OFF --> ERROR: Ungültiger Messwert oder T > 75 °C
    ON --> ERROR: Ungültiger Messwert oder T > 75 °C
```

Das Zustandsdiagramm stellt einen vorläufigen
Konzeptausschnitt dar. Initialzustand,
Übergangsprioritäten und Rückkehr aus dem
Fehlerzustand sind noch festzulegen.
Fehlerbedingungen haben Vorrang vor regulären
temperaturabhängigen Zustandswechseln.

### 7.4 Rückverfolgbarkeit des Schwerpunktthemas

```mermaid
flowchart TD

    SH01["SH-01: NutzerIn / BetreiberIn"]
    SH02["SH-02: Auftraggeber"]
    SH08["SH-08: Betriebsinfrastruktur"]

    V05["V-05: Zuverlässigkeit"]
    Z052["Z-05.2: Thermisch stabiler Dauerbetrieb"]

    SR["SR-07, SR-09, SR-10, SR-14"]

    UC08["UC-08: Thermischen Dauerbetrieb sicherstellen"]

    SH01 --> V05
    SH02 --> V05
    SH08 --> V05

    V05 --> Z052
    Z052 --> SR
    SR --> UC08

    UC08 --> FA13["FA-13: Fehlerbehandlung"]
    UC08 --> FA14["FA-14: Temperaturerfassung"]
    UC08 --> FA15["FA-15: Aktive Kühlung"]
    UC08 --> NFA05["NFA-05: Thermische Stabilität"]
    UC08 --> C06["C-06: Lüftervorgabe"]

    FA13 --> VV["Verifikation und Validierung"]
    FA14 --> VV
    FA15 --> VV
    NFA05 --> VV
    C06 --> VV

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef standard fill:#F1F5F9,stroke:#64748B,color:#334155

    class SH01,SH02,SH08,V05 root
    class Z052,SR,UC08,FA13,FA14,FA15,NFA05,C06 thermal
    class VV standard
```

## 8. Validierungskriterien

| ID | Validierungsziel | Messgröße | Vorgeschlagenes Erfolgskriterium |
|---|---|---|---|
| VAL-01 | Verbesserung der Trefferqualität durch Feedback | Precision@10 | Positive mittlere Veränderung gegenüber der Bewertung ohne Feedback bei identischen Testbedingungen |
| VAL-02 | Reduzierung des manuellen Suchaufwands | Zeitaufwand der NutzerIn | Geringerer Zeitaufwand bei vergleichbarer Suchaufgabe |
| VAL-03 | Wirksamkeit der aktiven Kühlung | Temperaturverlauf und Maximaltemperatur | Einhaltung der thermischen Betriebsgrenzen im definierten Lastszenario |

Die tatsächliche Verbesserung der Trefferqualität
muss durch eine Validierungsstudie untersucht
werden. Die Speicherung und Verwendung positiver
Referenzen allein stellt noch keinen Nachweis
einer verbesserten Trefferqualität dar.

## 9. Abgrenzung des Funktionsumfangs

| Funktion | Priorität | Begründung |
|---|---|---|
| Mehrbenutzerfähigkeit | W | Private Einzelnutzung |
| Weboberfläche | C | Nicht ausdrücklich gefordert |
| Zusätzliche Freitextpräferenzen | C | Optionaler Mehrwert |
| Mobile App | W | Nicht gefordert |
| Lokales LLM ohne API | W | Außerhalb der vorgesehenen Lösungsvorgaben |
| Bestätigungsmail für Feedback | C | Optionale Komfortfunktion |
| USV oder Akkubetrieb | W | Zusätzlicher Hardwareaufwand |

Die Abgrenzung stellt einen Vorschlag für den
Projektumfang dar.

## 10. Offene Festlegungen

| Gegenstand | Offene Festlegung |
|---|---|
| Hardware | Raspberry-Pi-Modell und Lüfterbauart |
| Thermik | Temperaturgrenzen, Messintervall und Reaktionszeit |
| Regelung | Zweipunktregelung, PWM oder Firmware-Regelung |
| Fehlerbehandlung | Verhalten bei Dienst-, Sensor- und Lüfterausfällen |
| Wiederanlauf | Maximal zulässige Wiederanlaufzeit |
| Betriebsinfrastruktur | Netzwerk-, Stromversorgungs- und Aufstellbedingungen |
| Konfiguration | Zulässige Suchradien und Suchintervalle |
| KI-Matching | Ausgabeformat und Relevanzschwellwert |
| Datenhaltung | Speicherfristen und Löschkonzept |
| Wirtschaftlichkeit | Kosten- und Ressourcenbudget |
| Externe Dienste | Nutzungsbedingungen und Nutzungslimits |
| Validierung | Nutzerpersona, Testdatensatz und Erfolgskriterien |

Die offenen Punkte werden im Annahmen-Log
detailliert dokumentiert.

## 11. Baseline-Freigabe

| Prüfkriterium | Status |
|---|---|
| Grundfunktionen der Aufgabenstellung abgedeckt | Im Entwurf berücksichtigt |
| Schwerpunktthema Lüfter integriert | Im Entwurf berücksichtigt |
| Betriebsinfrastruktur berücksichtigt | Im Entwurf berücksichtigt |
| Anforderungen klassifiziert und priorisiert | Im Entwurf berücksichtigt |
| Akzeptanzkriterien definiert | Teilweise offen |
| Technische Realisierbarkeit bestätigt | Offen |
| Annahmen abgestimmt | Offen |
| Review durch Projektteam | Offen |
| Freigabe durch Auftraggeber | Offen |

Nach gemeinsamer Prüfung und Freigabe dient die
Requirements-Baseline als verbindliche Referenz
für Architektur, Implementierung und Verifikation.

Änderungen nach der Freigabe müssen hinsichtlich
ihrer Auswirkungen auf abhängige Anforderungen,
Architekturkomponenten und Testfälle bewertet werden.

## 12. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Systematische Überführung der Stakeholderbedürfnisse und Use Cases in priorisierte, rückverfolgbare und überprüfbare Systemanforderungen |
| Ergebnis | 16 funktionale Anforderungen, neun nicht-funktionale Anforderungen, sechs Constraints und zugeordnete Akzeptanzkriterien |
| Konsequenz | Grundlage für Architekturentwurf, Variantenbewertung, Implementierung, Verifikation und Validierung |

## 13. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.2 | Konsolidierter Anforderungskatalog mit 30 übergeordneten Anforderungen einschließlich aktiver Kühlung |
| v0.3 | Integration der Betriebsinfrastruktur und des automatischen Wiederanlaufs, Ergänzung FA-16 sowie Aktualisierung der Akzeptanzkriterien und thermischen Detailanforderungen |

Der aktuelle Stand ist ein Baseline-Kandidat
und noch keine verbindlich freigegebene
Requirements-Baseline.

# Utility Tree

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.2 |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Der Utility Tree dient der hierarchischen Strukturierung,
Operationalisierung und Priorisierung der
Qualitätsanforderungen des RPi-JUS.

Insbesondere wird das Qualitätsmerkmal Zuverlässigkeit
durch messbare Qualitätsszenarien konkretisiert.
Die thermische Stabilität bildet aufgrund des
gruppenspezifischen Schwerpunktthemas einen eigenen Zweig.

Grundlagen:
- [Ziele-Mittel-Hierarchie](goal_hierarchy.md)
- [Stakeholderanalyse](stakeholder_analysis.md)
- [Use-Case-Modell](use_cases.md)
- [Requirements-Baseline](system_requirements.md)

## 2. Identifikation der Qualitätsmerkmale

| ID | Qualitätsmerkmal | Qualitätsaspekte | Requirements |
|---|---|---|---|
| QM-01 | Zuverlässigkeit | Dauerbetrieb, Wiederanlauf, Fehlertoleranz, Datenpersistenz, Thermik | NFA-01–03, NFA-05 |
| QM-02 | Leistung | Bearbeitungszeit, Reaktionszeit | NFA-04, NFA-07 |
| QM-03 | Sicherheit und Datenschutz | Zugangsdaten, Kommunikation, Datenminimierung, Datenlöschung | NFA-06 |
| QM-04 | Bedienbarkeit | Lesbarkeit und Verständlichkeit | NFA-07 |
| QM-05 | Wartbarkeit und Testbarkeit | Fehlerdiagnose, Simulierbarkeit, Austauschbarkeit | NFA-08 |
| QM-06 | Wirtschaftlichkeit und Ressourceneffizienz | Betriebskosten und Ressourcenauslastung | NFA-09 |

## 3. Utility Tree – Gesamtsystem

```mermaid
flowchart LR

    U["Utility: Effiziente, personalisierte und zuverlässige Stellensuche"]

    U --> QM01["QM-01: Zuverlässigkeit"]
    U --> QM02["QM-02: Leistung"]
    U --> QM03["QM-03: Sicherheit und Datenschutz"]
    U --> QM04["QM-04: Bedienbarkeit"]
    U --> QM05["QM-05: Wartbarkeit und Testbarkeit"]
    U --> QM06["QM-06: Wirtschaftlichkeit und Ressourceneffizienz"]

    QM01 --> QS01["QS-01: 14 Tage Dauerbetrieb – H/H"]
    QM01 --> QS02["QS-02: Automatischer Wiederanlauf innerhalb Zeitgrenze – H/H"]
    QM01 --> QS03["QS-03: Fehlertoleranz bei Dienst- und Netzausfall – H/M"]
    QM01 --> QS04["QS-04: Datenpersistenz bei Neustart und Stromausfall – H/M"]

    QM01 --> TH["Thermische Stabilität – NFA-05"]

    TH --> QS05["QS-05: Maximaltemperatur ≤ 75 °C – H/H"]
    TH --> QS06["QS-06: Kühlreaktion ≤ 2 s – H/M"]
    TH --> QS07["QS-07: Funktionsverträglichkeit und Netzwerkunabhängigkeit – H/M"]

    QM02 --> QS08["QS-08: Suchlauf ≤ 300 s – M/M"]
    QM02 --> QS09["QS-09: LED-Reaktion ≤ 1 s – M/L"]

    QM03 --> QS10["QS-10: Schutz von Zugangsdaten – H/L"]
    QM03 --> QS11["QS-11: Verschlüsselte Kommunikation – H/M"]
    QM03 --> QS12["QS-12: Datenminimierung – H/L"]
    QM03 --> QS13["QS-13: Datenlöschung – M/M"]

    QM04 --> QS14["QS-14: Lesbare Benachrichtigung – M/L"]
    QM04 --> QS15["QS-15: Verständliche Statusanzeige – H/L"]

    QM05 --> QS16["QS-16: Fehlerdiagnose – H/L"]
    QM05 --> QS17["QS-17: Simulierbare Schnittstellen – H/M"]
    QM05 --> QS18["QS-18: Austauschbarkeit – M/M"]

    QM06 --> QS19["QS-19: LLM-Kosten ≤ 5 EUR pro Monat – M/M"]
    QM06 --> QS20["QS-20: CPU unter 50 Prozent, kein Swap – M/M"]

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef quality fill:#E2E8F0,stroke:#64748B,color:#334155
    classDef scenario fill:#F8FAFC,stroke:#94A3B8,color:#334155
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef critical fill:#FEE2E2,stroke:#DC2626,color:#991B1B

    class U root
    class QM01,QM02,QM03,QM04,QM05,QM06 quality
    class QS03,QS04,QS08,QS09,QS10,QS11,QS12,QS13,QS14,QS15,QS16,QS17,QS18,QS19,QS20 scenario
    class TH,QS06,QS07 thermal
    class QS01,QS02,QS05 critical
```

Die Bewertung erfolgt anhand der Bedeutung und
des technischen Realisierungsrisikos (B/R).

H = High, M = Medium, L = Low.

Alle quantitativen Zielwerte stellen vorläufige
Festlegungen dar und müssen bestätigt werden.

## 4. Spezifikation der Qualitätsszenarien

### 4.1 Zuverlässigkeit – QM-01

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-01 | Dauerbetrieb | Regulärer Betrieb unter definierten infrastrukturellen Bedingungen | Mindestens 14 Tage ohne ungeplanten manuellen Eingriff | NFA-01 |
| QS-02 | Wiederanlauf | Stromversorgung wird nach einer Unterbrechung wiederhergestellt | Automatische Betriebsbereitschaft innerhalb der festgelegten Wiederanlaufzeit | FA-16, NFA-01 |
| QS-03 | Fehlertoleranz | BA-API, LLM, E-Mail-Dienst oder Netzwerk fällt aus | Kein unkontrollierter Absturz; nicht betroffene lokale Funktionen bleiben verfügbar | FA-13, NFA-02 |
| QS-04 | Datenpersistenz | Neustart oder ungeplante Stromunterbrechung | Kein Verlust bestätigter Profile, Stellen-IDs und Referenzen | NFA-03 |
| QS-05 | Thermische Stabilität | Betrieb unter definierten Last-, Aufstellungs- und Umgebungsbedingungen | Maximaltemperatur ≤ 75 °C | NFA-05.1 |
| QS-06 | Thermische Reaktionsfähigkeit | Temperatur erreicht den definierten Kühlbedarf | Anpassung der Kühlung innerhalb von 2 s | NFA-05.2 |
| QS-07 | Funktionale Verträglichkeit | Kühlung während eines Suchlaufs sowie bei Netzwerkunterbrechung | Keine kühlungsbedingten Funktionsfehler; Kühlung bleibt bei Netzwerkausfall verfügbar | FA-15.3, NFA-05.3 |

### 4.2 Leistung – QM-02

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-08 | Bearbeitungszeit | Suchlauf mit bis zu 50 neuen Stellen unter definierten Schnittstellenbedingungen | Abschluss innerhalb von 300 s | NFA-04 |
| QS-09 | Reaktionszeit | NutzerIn löst einen zulässigen manuellen Suchlauf aus | LED-Reaktion innerhalb von 1 s | NFA-07 |

### 4.3 Sicherheit und Datenschutz – QM-03

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-10 | Schutz von Zugangsdaten | Quellcode und Abgabe-ZIP werden weitergegeben | Keine enthaltenen API-Schlüssel oder Passwörter | NFA-06 |
| QS-11 | Kommunikationssicherheit | Kommunikation mit externen Diensten | Vorgesehene externe Dienstverbindungen sind verschlüsselt | NFA-06 |
| QS-12 | Datenminimierung | Stellenangebote werden zur Bewertung an das LLM übergeben | Keine Übertragung der Nutzer-E-Mail-Adresse | NFA-06 |
| QS-13 | Datenlöschung | NutzerIn fordert die Löschung personenbezogener Daten an | Alle vom vereinbarten Löschumfang erfassten Daten werden entfernt | NFA-06 |

### 4.4 Bedienbarkeit – QM-04

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-14 | Lesbarkeit | Benachrichtigung wird auf einem definierten Smartphone geöffnet | Kein horizontales Scrollen erforderlich | NFA-07 |
| QS-15 | Verständlichkeit | NutzerIn betrachtet die Status-LED | Zustände Bereit, Suchlauf aktiv und Fehler werden korrekt zugeordnet | FA-12, NFA-07 |

### 4.5 Wartbarkeit und Testbarkeit – QM-05

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-16 | Fehlerdiagnose | Suchlauf oder Temperaturüberwachung erzeugt ein relevantes Ereignis | Vorgesehene Betriebs- und Fehlerereignisse sind anhand der Logs nachvollziehbar | NFA-08 |
| QS-17 | Testbarkeit | Externe Dienste oder reale Temperaturwerte stehen nicht zur Verfügung | BA-API, LLM, Mailserver und Temperaturwerte können für definierte SiL-Tests simuliert werden | NFA-08 |
| QS-18 | Austauschbarkeit | Externer Dienstanbieter wird ersetzt | Keine Änderung der übrigen Anwendungslogik erforderlich | NFA-08 |

### 4.6 Wirtschaftlichkeit und Ressourceneffizienz – QM-06

| ID | Qualitätsaspekt | Szenario | Erfolgskriterium | Requirements |
|---|---|---|---|---|
| QS-19 | Betriebskosten | Regelmäßige Suchläufe im vereinbarten Nutzungsprofil | LLM-Kosten ≤ 5 EUR pro Monat | NFA-09 |
| QS-20 | Ressourceneffizienz | Systembetrieb unter definierten Normalbetriebsbedingungen | Mittlere CPU-Auslastung unter 50 Prozent; keine Swap-Nutzung | NFA-09 |

## 5. Priorisierung der Qualitätsszenarien

### 5.1 Bewertungsskala

| Bewertung | Bedeutung (B) | Technisches Risiko (R) |
|---|---|---|
| H – High | Kritisch für Systemnutzen oder Aufgabenerfüllung | Hohe technische Unsicherheit oder aufwendiger Nachweis |
| M – Medium | Relevant für die Systemqualität | Beherrschbare technische Unsicherheit |
| L – Low | Geringe Bedeutung für den Gesamtnutzen | Bekannte und einfach realisierbare Lösung |

### 5.2 Bewertung

| ID | Qualitätsszenario | B | R | Begründung |
|---|---|---|---|---|
| QS-01 | Dauerbetrieb | H | H | Langzeitstabilität muss experimentell nachgewiesen werden |
| QS-02 | Wiederanlauf | H | H | Zuverlässige Wiederherstellung der Systemfunktionen erforderlich |
| QS-03 | Fehlertoleranz | H | M | Abhängigkeit von externen Schnittstellen und Netzwerk |
| QS-04 | Datenpersistenz | H | M | Wesentlich für Profilverwaltung und Lernfähigkeit |
| QS-05 | Thermische Stabilität | H | H | Schwerpunktthema; reales thermisches Verhalten noch unbekannt |
| QS-06 | Thermische Reaktionsfähigkeit | H | M | Steuerungsprinzipien bekannt, konkrete Hardware noch abzustimmen |
| QS-07 | Funktionale Verträglichkeit | H | M | Kühlung muss unabhängig von Suchlauf und Netzwerk funktionieren |
| QS-08 | Bearbeitungszeit | M | M | Abhängigkeit von externen Schnittstellen und LLM-Leistung |
| QS-09 | LED-Reaktionszeit | M | L | Etablierte Hardwareansteuerung |
| QS-10 | Schutz von Zugangsdaten | H | L | Bekannte Schutzmaßnahmen |
| QS-11 | Kommunikationssicherheit | H | M | Abhängig von korrekter Schnittstellenkonfiguration |
| QS-12 | Datenminimierung | H | L | Gezielte Auswahl übertragener Daten möglich |
| QS-13 | Datenlöschung | M | M | Vollständiger Löschumfang noch festzulegen |
| QS-14 | Lesbarkeit | M | L | Einfache Überprüfung der E-Mail-Darstellung |
| QS-15 | Verständlichkeit | H | L | Statusanzeige ausdrücklich gefordert |
| QS-16 | Fehlerdiagnose | H | L | Logging unterstützt Betrieb und Nachweisführung |
| QS-17 | Testbarkeit | H | M | Schnittstellen müssen gezielt für Tests ausgelegt werden |
| QS-18 | Austauschbarkeit | M | M | Geeignete Modularisierung erforderlich |
| QS-19 | Betriebskosten | M | M | Abhängig von LLM-Anbieter und Nutzungsprofil |
| QS-20 | Ressourceneffizienz | M | M | Abhängig von Hardware und Implementierung |

### 5.3 Bedeutung-Risiko-Matrix

| Technisches Risiko / Bedeutung | L – Gering | M – Mittel | H – Hoch |
|---|---|---|---|
| H – Hoch | – | – | **QS-01, QS-02, QS-05** |
| M – Mittel | – | QS-08, QS-13, QS-18, QS-19, QS-20 | QS-03, QS-04, QS-06, QS-07, QS-11, QS-17 |
| L – Gering | – | QS-09, QS-14 | QS-10, QS-12, QS-15, QS-16 |

```mermaid
flowchart TB

    subgraph MATRIX["Bedeutung-Risiko-Matrix"]

        direction TB

        subgraph HIGH["Technisches Risiko: Hoch"]
            direction LR
            HL["Bedeutung L: keine"]
            HM["Bedeutung M: keine"]
            HH["Bedeutung H: QS-01, QS-02, QS-05"]
            HL ~~~ HM ~~~ HH
        end

        subgraph MEDIUM["Technisches Risiko: Mittel"]
            direction LR
            ML["Bedeutung L: keine"]
            MM["Bedeutung M: QS-08, QS-13, QS-18, QS-19, QS-20"]
            MH["Bedeutung H: QS-03, QS-04, QS-06, QS-07, QS-11, QS-17"]
            ML ~~~ MM ~~~ MH
        end

        subgraph LOW["Technisches Risiko: Gering"]
            direction LR
            LL["Bedeutung L: keine"]
            LM["Bedeutung M: QS-09, QS-14"]
            LH["Bedeutung H: QS-10, QS-12, QS-15, QS-16"]
            LL ~~~ LM ~~~ LH
        end

        HIGH ~~~ MEDIUM ~~~ LOW

    end

    classDef critical fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef elevated fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef normal fill:#F1F5F9,stroke:#94A3B8,color:#334155

    class HH critical
    class MH elevated
    class HL,HM,ML,MM,LL,LM,LH normal
```

Die Matrix wird anhand der Bewertungstabelle
erstellt. Die Einstufungen sind qualitative
Ersteinschätzungen und müssen im Projektteam
überprüft werden.

### 5.4 Ergebnis der Priorisierung

| Kennzahl | Anzahl |
|---|---:|
| Qualitätsmerkmale | 6 |
| Qualitätsszenarien | 20 |
| Szenarien mit hoher Bedeutung | 13 |
| Szenarien mit mittlerer Bedeutung | 7 |
| Besonders kritische H/H-Szenarien | 3 |

| Kritisches Szenario | Konsequenz für die Entwicklung |
|---|---|
| QS-01 – Dauerbetrieb | Frühzeitiger Start des Pilotbetriebs |
| QS-02 – Wiederanlauf | Frühzeitige Überprüfung des automatischen Systemstarts |
| QS-05 – Thermische Stabilität | Thermische Vorversuche und Hardware-in-the-Loop-Lasttests |

## 6. Schwerpunktthema – Thermischer Utility Tree

```mermaid
flowchart TD

    U["Utility: Zuverlässiger Systembetrieb"]
    QM01["QM-01: Zuverlässigkeit"]
    TH["NFA-05: Thermische Stabilität"]

    U --> QM01
    QM01 --> TH

    TH --> QS05["QS-05: Temperaturgrenze einhalten – H/H"]
    TH --> QS06["QS-06: Rechtzeitig auf Kühlbedarf reagieren – H/M"]
    TH --> QS07["QS-07: Funktionsverträglichkeit und Netzwerkunabhängigkeit – H/M"]

    QS05 --> M05["Maximaltemperatur ≤ 75 °C"]
    QS06 --> M06["Reaktionszeit ≤ 2 s"]
    QS07 --> M07["Keine kühlungsbedingten Funktionsfehler; Kühlung bei Netzausfall verfügbar"]

    M05 --> T05["Thermischer Lasttest"]
    M06 --> T06["Grenzwertanalyse und HiL-Test"]
    M07 --> T07["Integrationstest und Fehlerinjektion"]

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef critical fill:#FEE2E2,stroke:#DC2626,color:#991B1B
    classDef test fill:#F1F5F9,stroke:#94A3B8,color:#334155

    class U root
    class QM01,TH,QS06,QS07,M05,M06,M07 thermal
    class QS05 critical
    class T05,T06,T07 test
```

### 6.1 Vollständige thermische Qualitätsszenarien

| Szenarioelement | QS-05 | QS-06 | QS-07 |
|---|---|---|---|
| Stimulus Source | Systemauslastung | Thermische Belastung | Suchlauf oder Betriebsinfrastruktur |
| Stimulus | Erhöhte Wärmeentwicklung | Erreichen des definierten Kühlbedarfs | Gleichzeitiger Suchlauf oder Netzwerkunterbrechung |
| Environment | Definierte Last, geeigneter Aufstellort, 20–25 °C Umgebungstemperatur | Normalbetrieb | Systembetrieb bei verfügbarer Stromversorgung |
| Artifact | Raspberry Pi und Kühlfunktion | Temperaturerfassung und Lüftersteuerung | Gesamtsystem |
| Response | Aktive Wärmeabfuhr | Anpassung der Kühlleistung | Kühlung bleibt verfügbar; übrige nicht betroffene Funktionen bleiben erhalten |
| Response Measure | Maximal 75 °C | Maximal 2 s | Keine kühlungsbedingten Funktionsfehler; temperaturabhängige Kühlung auch bei Netzwerkausfall |
| Bedeutung / Risiko | H/H | H/M | H/M |
| Requirements | NFA-05.1 | NFA-05.2 | FA-15.3, NFA-05.3 |
| Verifikation | Lasttest | Grenzwertanalyse, HiL-Test | Integrationstest, Fehlerinjektion |

Die Temperaturgrenzen, Reaktionszeiten,
Lastbedingungen und Umgebungsparameter sind
noch nicht verbindlich festgelegt.

### 6.2 Thermisches Fehlerverhalten

| Fehlerereignis | Erwartete Reaktion | Requirements | Verifikationsmethode |
|---|---|---|---|
| Temperaturwert fehlt | Definierte Schutzreaktion auslösen | FA-13.1 | Fehlerinjektion |
| Temperaturwert ungültig | Ungültigen Wert erkennen und Fehler behandeln | FA-14.2 | Äquivalenzklassen |
| Erkannte unzureichende Kühlwirkung | Definierte Schutzstrategie anwenden | FA-13.2 | Fehlerinjektion, HiL-Test |
| Temperaturgrenze überschritten | Fehler erkennen und Schutzreaktion auslösen | FA-13, NFA-05.1 | Simulierter Grenzwerttest |
| Netzwerkverbindung unterbrochen | Temperaturabhängige Kühlung aufrechterhalten | FA-15.3, NFA-02 | Fehlerinjektion, HiL-Test |

Die konkrete thermische Fehlererkennung und die
Schutzreaktionen sind mit dem Systemarchitekten
und Hardwareentwickler abzustimmen.

## 7. Weiterverwendung für Architektur und Test

| Qualitätsszenario | Konsequenz für die Systemarchitektur | Verifikation |
|---|---|---|
| QS-01, QS-02 | Autonomer Betrieb und automatischer Wiederanlauf | Dauerbetriebs- und Neustarttest |
| QS-03 | Definierte Dienst- und Netzwerkfehlerbehandlung | Fehlerinjektion |
| QS-04 | Persistentes und robustes Speicherkonzept | Persistenztest |
| QS-05 | Auswahl eines geeigneten thermischen Konzepts | Thermischer Lasttest |
| QS-06 | Geeignete Temperaturmessung und Regelstrategie | Grenzwertanalyse, HiL-Test |
| QS-07 | Unabhängigkeit der Kühlung von Suchlauf und Netzwerk | Integrationstest, Fehlerinjektion |
| QS-08, QS-09 | Geeignete Ablauf- und Reaktionszeiten | Zeitmessung |
| QS-10–13 | Sicherheits- und Datenschutzkonzept | Code- und Schnittstellenreview |
| QS-14, QS-15 | Verständliche Informationsbereitstellung | Bedienbarkeitstest |
| QS-16–18 | Modularisierung und Design for Test | Architekturreview, SiL-Test |
| QS-19, QS-20 | Ressourcenschonender Systembetrieb | Kostenanalyse, Monitoring |

## 8. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Operationalisierung abstrakter Qualitätsanforderungen und frühzeitige Identifikation architekturrelevanter Qualitätsrisiken |
| Ergebnis | Sechs Qualitätsmerkmale, 20 Qualitätsszenarien und drei besonders kritische H/H-Szenarien |
| Konsequenz | Konkretisierung der nicht-funktionalen Anforderungen, Priorisierung thermischer Untersuchungen und Vorbereitung der Architekturentscheidungen und Verifikation |

## 9. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.1 | Initialer Utility Tree mit sechs Qualitätsmerkmalen und 20 Qualitätsszenarien |
| v0.2 | Aktualisierung von QS-01, QS-02, QS-03, QS-04 und QS-07 hinsichtlich Betriebsinfrastruktur, Wiederanlauf, Datenpersistenz und Netzwerkunabhängigkeit der Kühlung |

Die Qualitätsszenarien und deren Bewertungen
sind vor der Requirements-Freigabe gemeinsam
abzustimmen.

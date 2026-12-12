# Traceability-Matrix

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.1 |
| Meilenstein | M2 – Requirements-Baseline |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Die Traceability-Matrix dient der durchgängigen
Rückverfolgbarkeit der Stakeholderbedürfnisse,
Systemziele, Use Cases und Systemanforderungen.

Sie ermöglicht die Identifikation fehlender
Anforderungszuordnungen und unterstützt die
Bewertung der Auswirkungen von Änderungen.

In der nachfolgenden Entwicklungsphase wird
die Rückverfolgbarkeit um Architekturkomponenten
und Testfälle erweitert.

## 2. Referenzierte Entwicklungsartefakte

| Entwicklungsartefakt | Version | Referenz |
|---|---|---|
| Vision, Mission und Value | v0.1 | [Dokument](vision_mission_value.md) |
| Ziele-Mittel-Hierarchie | v0.2 | [Dokument](goal_hierarchy.md) |
| Stakeholderanalyse | v0.4 | [Dokument](stakeholder_analysis.md) |
| Use-Case-Modell | v0.4 | [Dokument](use_cases.md) |
| Requirements-Baseline | v0.3 | [Dokument](system_requirements.md) |
| Utility Tree | v0.2 | [Dokument](utility_tree.md) |
| Annahmen-Log | v0.3 | [Dokument](assumptions_log.md) |

## 3. Struktur der Rückverfolgbarkeit

```mermaid
flowchart TD

    SH["Stakeholder – SH"]
    V["Value – V"]
    Z["Systemziele – Z"]
    SR["Stakeholderanforderungen – SR"]
    UC["Use Cases – UC"]

    FA["Funktionale Anforderungen – FA"]
    NFA["Nicht-funktionale Anforderungen – NFA"]
    C["Constraints – C"]

    QS["Qualitätsszenarien – QS"]
    AL["Annahmen – AL"]
    OE["Offene Entscheidungen – OE"]

    ARCH["Systemarchitektur"]
    TC["Testfälle – TC"]
    VAL["Validierung – VAL"]

    SH --> V
    V --> Z
    SH --> SR
    Z --> SR
    SR --> UC

    UC --> FA
    SR --> NFA
    SR --> C
    SH -->|Auftraggebervorgaben| C

    NFA --> QS
    FA --> QS

    AL -.-> FA
    AL -.-> NFA
    AL -.-> C
    OE -.-> AL

    FA --> ARCH
    NFA --> ARCH
    C --> ARCH
    QS --> ARCH

    FA --> TC
    NFA --> TC
    C --> TC
    QS --> TC

    Z --> VAL
    V --> VAL

    classDef analysis fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef requirements fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef assumptions fill:#FEF3C7,stroke:#D97706,color:#92400E
    classDef future fill:#F1F5F9,stroke:#94A3B8,color:#334155,stroke-dasharray:5 5

    class SH,V,Z,SR,UC analysis
    class FA,NFA,C,QS requirements
    class AL,OE assumptions
    class ARCH,TC,VAL future
```

Die gestrichelt umrandeten Elemente kennzeichnen
nachfolgende Entwicklungs- und Nachweisaktivitäten.
Es handelt sich noch nicht um erbrachte Nachweise.

## 4. Übergreifende Traceability-Matrix

| Stakeholder | Value | Systemziel | Stakeholderanforderung | Use Case | Systemanforderungen |
|---|---|---|---|---|---|
| SH-01 | V-01 | Z-01.1 | SR-01 | UC-03 | FA-04, FA-05, FA-06 |
| SH-01 | V-01 | Z-01.2 | SR-01 | UC-05 | FA-09 |
| SH-01 | V-02 | Z-02.1 | SR-02 | UC-04 | FA-07 |
| SH-01 | V-02 | Z-02.2 | SR-02 | UC-04 | FA-08 |
| SH-01 | V-03 | Z-03.1 | SR-03 | UC-01 | FA-01, FA-02 |
| SH-01 | V-02, V-03 | Z-03.2 | SR-04 | UC-04, UC-06 | FA-07, FA-10, FA-11 |
| SH-01 | V-04 | Z-04.1 | SR-05 | UC-02, UC-03, UC-05 | FA-02–05, FA-09, NFA-04 |
| SH-01 | V-04 | Z-04.2 | SR-06 | UC-03 | FA-04, C-05 |
| SH-01, SH-02 | V-05 | Z-05.1 | SR-07 | UC-09, übergreifend | FA-13, FA-16, NFA-01–03 |
| SH-01 | V-05 | Z-05.1 | SR-08 | UC-07, UC-09 | FA-12, NFA-07, C-05 |
| SH-01, SH-02 | V-05 | Z-05.2 | SR-09 | UC-08 | FA-14, FA-15, NFA-05, C-06 |
| SH-01 | V-05 | Z-05.2.3 | SR-10 | UC-08 | FA-13.1, FA-13.2, FA-14.2 |
| SH-01 | Übergreifend | Übergreifend | SR-11 | Übergreifend | NFA-06 |
| SH-04, SH-05, SH-06 | Übergreifend | Übergreifend | SR-12 | UC-03–06 | C-02–04; konkrete Nutzungsbedingungen offen |
| SH-01 | V-05 | Z-05.1 | SR-13 | Übergreifend | NFA-07, NFA-08 |
| SH-01, SH-08 | V-05 | Z-05 | SR-14 | UC-03–06, UC-08, UC-09 | FA-13, FA-15, FA-16, NFA-01, NFA-02, NFA-05, NFA-09 |
| SH-02 | Übergreifend | Gesamtsystem | Auftraggebervorgabe | Gesamtsystem | C-01–06 |

Constraints besitzen zusätzlich einen direkten
Bezug zur offiziellen Aufgabenstellung und zum
gruppenspezifischen Schwerpunktthema.

Die konkreten Anforderungen aus den Nutzungsbedingungen
externer Dienste und der Betriebsinfrastruktur sind
nach deren Prüfung gegebenenfalls zu ergänzen.

## 5. Rückverfolgbarkeit der funktionalen Anforderungen

| Requirement | Bezeichnung | Use Case | Stakeholderanforderung | Verifikationsmethode |
|---|---|---|---|---|
| FA-01 | Profilverwaltung | UC-01 | SR-03 | Funktionstest |
| FA-02 | Eingabevalidierung | UC-01, UC-02 | SR-03, SR-05 | Äquivalenzklassen, Grenzwertanalyse |
| FA-03 | Intervallkonfiguration | UC-02 | SR-05 | Funktionstest |
| FA-04 | Suchlaufauslösung | UC-03 | SR-01, SR-05, SR-06 | Funktions- und Hardwaretest |
| FA-05 | Stellenabruf | UC-03 | SR-01, SR-05 | Schnittstellentest |
| FA-06 | Duplikatvermeidung | UC-03 | SR-01 | Funktionstest |
| FA-07 | Relevanzbewertung | UC-04 | SR-02, SR-04 | Mock-Test, Prompt-Review |
| FA-08 | Sortierung und Filterung | UC-04 | SR-02 | Grenzwertanalyse, Entscheidungstabelle |
| FA-09 | Benachrichtigung | UC-05 | SR-01, SR-05 | End-to-End-Test |
| FA-10 | Feedbackverarbeitung | UC-06 | SR-04 | Äquivalenzklassen |
| FA-11 | Referenzspeicherung | UC-04, UC-06 | SR-04 | Neustarttest, Schnittstellentest |
| FA-12 | Statusanzeige | UC-07, UC-09 | SR-08 | Zustandsbasierter Test |
| FA-13 | Fehlerbehandlung | Übergreifend, UC-08, UC-09 | SR-07, SR-10, SR-14 | Fehlerinjektion |
| FA-14 | Temperaturerfassung | UC-08, UC-09 | SR-09, SR-10 | Zeitmessung, Logprüfung, Fehlerinjektion |
| FA-15 | Aktive Kühlung | UC-08, UC-09 | SR-09, SR-14 | Grenzwertanalyse, HiL-Test |
| FA-16 | Automatische Betriebsaufnahme | UC-09 | SR-07, SR-14 | Neustarttest |

## 6. Rückverfolgbarkeit der nicht-funktionalen Anforderungen

| Requirement | Qualitätsmerkmal | Qualitätsszenario | Stakeholderanforderung | Verifikationsmethode |
|---|---|---|---|---|
| NFA-01 | Betriebszuverlässigkeit | QS-01, QS-02 | SR-07, SR-14 | Dauerbetriebs- und Neustarttest |
| NFA-02 | Fehlertoleranz | QS-03 | SR-07, SR-14 | Fehlerinjektion |
| NFA-03 | Datenpersistenz | QS-04 | SR-04, SR-07 | Persistenztest |
| NFA-04 | Leistung | QS-08 | SR-05 | Zeitmessung |
| NFA-05 | Thermische Stabilität | QS-05, QS-06, QS-07 | SR-09, SR-14 | Thermischer Lasttest, HiL-Test, Integrationstest |
| NFA-06 | Sicherheit und Datenschutz | QS-10–13 | SR-11 | Code-, Prompt- und Schnittstellenreview |
| NFA-07 | Bedienbarkeit | QS-09, QS-14, QS-15 | SR-08, SR-13 | Zeitmessung, Bedienbarkeitstest |
| NFA-08 | Wartbarkeit und Testbarkeit | QS-16–18 | SR-13, PA-02 | Architekturreview, Logprüfung, SiL-Test |
| NFA-09 | Wirtschaftlichkeit und Ressourceneffizienz | QS-19, QS-20 | SR-14 | Kostenanalyse, Ressourcenmonitoring |

## 7. Rückverfolgbarkeit der Constraints

| Constraint | Bezeichnung | Quelle | Systembezug | Verifikation |
|---|---|---|---|---|
| C-01 | Hardwareplattform | Grundaufgabe, SH-02 | Gesamtsystem | Inspektion, Demonstration |
| C-02 | Datenquelle | Grundaufgabe, SH-02 | UC-03, FA-05 | Schnittstellentest |
| C-03 | KI-Technologie | Grundaufgabe, SH-02 | UC-04, FA-07 | Schnittstellentest |
| C-04 | Kommunikation | Grundaufgabe, SH-02 | UC-05, UC-06, FA-09–11 | End-to-End-Test |
| C-05 | Hardwarebedienung | Grundaufgabe, SH-02 | UC-03, UC-07, FA-04, FA-12 | Hardwaretest |
| C-06 | Aktive Kühlung | Schwerpunktthema, SH-02 | UC-08, FA-14, FA-15, NFA-05 | Inspektion, HiL-Test |

## 8. Schwerpunktthema – Thermische Traceability

```mermaid
flowchart TD

    SH01["SH-01: NutzerIn / BetreiberIn"]
    SH02["SH-02: Auftraggeber"]
    SH08["SH-08: Betriebsinfrastruktur"]

    V05["V-05: Zuverlässigkeit"]
    Z052["Z-05.2: Thermisch stabiler Dauerbetrieb"]

    SH01 --> V05
    SH02 --> V05
    SH08 --> V05

    V05 --> Z052

    Z052 --> SR09["SR-09: Thermische Funktionsfähigkeit"]
    Z052 --> SR10["SR-10: Thermische Fehlerfolgen begrenzen"]
    Z052 --> SR14["SR-14: Betriebliche Rahmenbedingungen"]

    SR09 --> UC08["UC-08: Thermischen Dauerbetrieb sicherstellen"]
    SR10 --> UC08
    SR14 --> UC08

    UC08 --> FA13["FA-13: Fehlerbehandlung"]
    UC08 --> FA14["FA-14: Temperaturerfassung"]
    UC08 --> FA15["FA-15: Aktive Kühlung"]
    UC08 --> NFA05["NFA-05: Thermische Stabilität"]

    SH02 --> C06["C-06: Temperaturabhängiger Lüfter"]
    C06 --> UC08

    NFA05 --> QS05["QS-05: Maximaltemperatur"]
    NFA05 --> QS06["QS-06: Reaktionszeit"]
    NFA05 --> QS07["QS-07: Funktionsverträglichkeit"]

    FA15 --> QS06
    FA15 --> QS07

    FA13 --> T01["Fehlerinjektion"]
    FA14 --> T02["Grenzwertanalyse und Zeitmessung"]

    QS05 --> T03["Thermischer Lasttest"]
    QS06 --> T04["HiL-Test"]
    QS07 --> T05["Integrations- und Fehlertest"]

    classDef analysis fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef test fill:#F1F5F9,stroke:#94A3B8,color:#334155

    class SH01,SH02,SH08,V05 analysis
    class Z052,SR09,SR10,SR14,UC08,FA13,FA14,FA15,NFA05,C06,QS05,QS06,QS07 thermal
    class T01,T02,T03,T04,T05 test
```

### 8.1 Thermische Detailanforderungen

| Detailanforderung | Inhalt | Annahmen / offene Entscheidungen | Vorgesehene Verifikation |
|---|---|---|---|
| FA-14.1 | Regelmäßige Temperaturerfassung | AL-19, AL-20 | Zeitmessung, Logprüfung |
| FA-14.2 | Erkennung ungültiger Messwerte | OE-03 | Äquivalenzklassen, Fehlerinjektion |
| FA-15.1 | Erhöhung der Kühlleistung | AL-21, OE-02 | Grenzwertanalyse, HiL-Test |
| FA-15.2 | Reduzierung der Kühlleistung | AL-21, OE-02 | Grenzwertanalyse, HiL-Test |
| FA-15.3 | Unabhängigkeit von Suchlauf und Netzwerk | AL-28 | Integrationstest, Fehlerinjektion |
| FA-13.1 | Schutzreaktion bei Sensorausfall | AL-25, OE-03 | Fehlerinjektion |
| FA-13.2 | Behandlung unzureichender Kühlwirkung | OE-03 | Fehlerinjektion, HiL-Test |
| NFA-05.1 | Einhaltung der maximalen Betriebstemperatur | AL-22, AL-24, AL-26, OE-08 | Thermischer Lasttest |
| NFA-05.2 | Einhaltung der maximalen Reaktionszeit | AL-20, AL-23 | Zeitmessung, HiL-Test |
| NFA-05.3 | Keine Beeinträchtigung übriger Funktionen | AL-28 | Integrations- und Systemtest |

## 9. Rückverfolgbarkeit der Validierungsziele

| Validierungsziel | Value | Systemziel | Requirements | Vorgesehener Nachweis |
|---|---|---|---|---|
| VAL-01 | V-02, V-03 | Z-02, Z-03.2 | FA-07, FA-08, FA-10, FA-11 | Vergleichsstudie mit und ohne Feedback mittels Precision@10 |
| VAL-02 | V-01 | Z-01 | FA-04, FA-05, FA-09 | Vergleich des manuellen Suchaufwands |
| VAL-03 | V-05 | Z-05.2 | FA-14, FA-15, NFA-05, C-06 | Vergleich der Temperaturverläufe mit und ohne aktive Kühlung unter kontrollierten Bedingungen |

Die Validierungsziele stellen geplante Untersuchungen
dar. Ergebnisse werden erst nach Durchführung
der Untersuchungen dokumentiert.

Thermische Vergleichsversuche sind unter Beachtung
der zulässigen Hardwaretemperaturen und geeigneter
Abbruchkriterien durchzuführen.

## 10. Prüfung der Rückverfolgbarkeit

| Kategorie | Gesamt | Zugeordnet | Zuordnungsgrad |
|---|---:|---:|---:|
| Funktionale Anforderungen | 16 | 16 | 100 % |
| Nicht-funktionale Anforderungen | 9 | 9 | 100 % |
| Constraints | 6 | 6 | 100 % |
| Systemanforderungen gesamt | 31 | 31 | 100 % |
| Thermische Detailanforderungen | 10 | 10 | 100 % |
| Qualitätsszenarien | 20 | 20 | 100 % |
| Stakeholderanforderungen | 14 | 14 | 100 % |

```mermaid
pie showData
    title Zuordnung der Systemanforderungen
    "Funktionale Anforderungen" : 16
    "Nicht-funktionale Anforderungen" : 9
    "Constraints" : 6
```

Der Zuordnungsgrad beschreibt ausschließlich
die dokumentierte Rückverfolgbarkeit.

Eine vollständige Zuordnung bedeutet nicht,
dass sämtliche Anforderungen bereits vollständig
spezifiziert, implementiert, verifiziert oder
validiert wurden.

## 11. Offene Punkte und Weiterentwicklung

| Offener Punkt | Maßnahme |
|---|---|
| Unbestätigte Annahmen | Abstimmung anhand des Annahmen-Logs |
| Offene Nutzungsbedingungen | Konkrete Anforderungen nach Prüfung ergänzen |
| Architekturzuordnung | Requirements den Architekturkomponenten zuordnen |
| Testfallzuordnung | Eindeutige Testfall-IDs vergeben |
| Testabdeckung | Requirements-Testfall-Traceability erstellen |
| Teststatus | Ergebnisse und Nachweise dokumentieren |
| Baseline-Freigabe | Gemeinsames Review durchführen |

## 12. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Sicherstellung der durchgängigen Rückverfolgbarkeit und Identifikation fehlender Zuordnungen |
| Ergebnis | Verknüpfung aller 31 übergeordneten Systemanforderungen mit ihren jeweiligen Ursprüngen und vorgesehenen Verifikationsmethoden |
| Konsequenz | Grundlage für Architekturzuordnung, Änderungsmanagement, Testfallspezifikation und Bewertung der Testabdeckung |

## 13. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.1 | Erstellung der konsolidierten Traceability-Matrix auf Basis der aktuellen Systemanalyse einschließlich SH-08, AK-05, UC-09 und FA-16 |

Die Traceability-Matrix wird im weiteren Projektverlauf
fortgeschrieben. Konkrete Testfälle und Testergebnisse
werden im Rahmen des Test Engineerings ergänzt.

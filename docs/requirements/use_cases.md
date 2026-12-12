# Use-Case-Modell

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.4 |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Das Use-Case-Modell beschreibt das Systemverhalten
und die Interaktionen zwischen dem RPi-JUS und
seinen externen Akteuren.

Grundlagen:
- [Vision, Mission und Value](vision_mission_value.md)
- [Ziele-Mittel-Hierarchie](goal_hierarchy.md)
- [Stakeholderanalyse](stakeholder_analysis.md)

## 2. Identifikation der Akteure

| ID | Akteur | Typ | Interaktion | Stakeholder |
|---|---|---|---|---|
| AK-01 | NutzerIn / BetreiberIn | Primär | Profilverwaltung, Stellensuche, Feedback und Statusabfrage | SH-01 |
| AK-02 | BA-Jobsuche-API | Sekundär | Bereitstellung der Stellenangebote | SH-04 |
| AK-03 | LLM-Dienst | Sekundär | Bewertung der Stellenangebote | SH-05 |
| AK-04 | E-Mail-Dienst | Sekundär | Übertragung von Benachrichtigungen und Feedback | SH-06 |
| AK-05 | Betriebsinfrastruktur | Sekundär | Bereitstellung von Netzwerkzugang und elektrischer Energie | SH-08 |

AK-05 repräsentiert die technische Betriebsinfrastruktur,
während SH-08 die dafür verantwortliche Person oder
Organisation repräsentiert.

## 3. Identifikation der Use Cases

| ID | Use Case | Beschreibung | Typ |
|---|---|---|---|
| UC-01 | Suchprofil verwalten | Individuelle Suchkriterien anlegen und ändern | Hauptanwendungsfall |
| UC-02 | Suchintervall konfigurieren | Häufigkeit der automatisierten Stellensuche festlegen | Hauptanwendungsfall |
| UC-03 | Stellensuche durchführen | Neue Stellen automatisch oder manuell identifizieren | Hauptanwendungsfall |
| UC-04 | Stellenangebote bewerten | Stellen hinsichtlich ihrer Passung bewerten, sortieren und filtern | Unterstützender Anwendungsfall |
| UC-05 | Stellenangebote bereitstellen | Relevante Stellenangebote per E-Mail übermitteln | Unterstützender Anwendungsfall |
| UC-06 | Feedback geben und berücksichtigen | Positive Rückmeldungen erfassen und für zukünftige Bewertungen bereitstellen | Hauptanwendungsfall |
| UC-07 | Systemstatus abrufen | Aktuellen Betriebszustand erkennen | Hauptanwendungsfall |
| UC-08 | Thermischen Dauerbetrieb sicherstellen | System temperaturabhängig aktiv kühlen | Autonomer Betriebsanwendungsfall |
| UC-09 | Systembetrieb aufnehmen und wiederherstellen | Betriebsbereitschaft bei Inbetriebnahme und nach Stromunterbrechungen herstellen | Betriebsanwendungsfall |

## 4. Use-Case-Diagramm

```mermaid
flowchart LR

    AK01["AK-01<br/>NutzerIn / BetreiberIn"]

    subgraph SYS["RPi-JUS – Systemgrenze"]

        direction TB

        UC01(["UC-01<br/>Suchprofil verwalten"])
        UC02(["UC-02<br/>Suchintervall konfigurieren"])
        UC03(["UC-03<br/>Stellensuche durchführen"])
        UC04(["UC-04<br/>Stellenangebote bewerten"])
        UC05(["UC-05<br/>Stellenangebote bereitstellen"])
        UC06(["UC-06<br/>Feedback geben und berücksichtigen"])
        UC07(["UC-07<br/>Systemstatus abrufen"])
        UC08(["UC-08<br/>Thermischen Dauerbetrieb sicherstellen"])
        UC09(["UC-09<br/>Systembetrieb aufnehmen und wiederherstellen"])

    end

    AK02["AK-02<br/>BA-Jobsuche-API"]
    AK03["AK-03<br/>LLM-Dienst"]
    AK04["AK-04<br/>E-Mail-Dienst"]
    AK05["AK-05<br/>Betriebsinfrastruktur"]

    AK01 --- UC01
    AK01 --- UC02
    AK01 --- UC03
    AK01 --- UC05
    AK01 --- UC06
    AK01 --- UC07
    AK01 --- UC09

    UC03 --- AK02
    UC04 --- AK03
    UC05 --- AK04
    UC06 --- AK04

    UC03 --- AK05
    UC04 --- AK05
    UC05 --- AK05
    UC06 --- AK05
    UC08 --- AK05
    UC09 --- AK05

    UC04 -.->|"«extend» – neue Stellen"| UC03
    UC05 -.->|"«extend» – meldbare Stellen"| UC03

    classDef actor fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef usecase fill:#F1F5F9,stroke:#64748B,color:#334155
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B

    class AK01,AK02,AK03,AK04 actor
    class UC01,UC02,UC03,UC04,UC05,UC06,UC07 usecase
    class AK05,UC08,UC09 thermal

    linkStyle 11,12,13,14,15,16 stroke:#059669,stroke-width:2px
```

Der automatische und der manuelle Suchlauf werden
aufgrund ihres gemeinsamen Ziels als ein Use Case
mit zwei unterschiedlichen Auslösern modelliert.

Die Betriebsinfrastruktur wird bewusst als technischer
Versorgungsakteur berücksichtigt. Reine
Versorgungsabhängigkeiten können ergänzend im
Systemkontextdiagramm dargestellt werden.

Das Diagramm verwendet eine angenäherte
UML-Use-Case-Notation mittels Mermaid.

## 5. Akteur-Use-Case-Zuordnung

| Use Case | AK-01 | AK-02 | AK-03 | AK-04 | AK-05 |
|---|---|---|---|---|---|
| UC-01 | X | – | – | – | – |
| UC-02 | X | – | – | – | – |
| UC-03 | X | X | – | – | X |
| UC-04 | – | – | X | – | X |
| UC-05 | X | – | – | X | X |
| UC-06 | X | – | – | X | X |
| UC-07 | X | – | – | – | – |
| UC-08 | – | – | – | – | X |
| UC-09 | X | – | – | – | X |

## 6. Beziehungen zwischen den Use Cases

| Erweiternder Use Case | Basis-Use-Case | Beziehung | Bedingung |
|---|---|---|---|
| UC-04 | UC-03 | extend | Neue Stellenangebote vorhanden |
| UC-05 | UC-03 | extend | Meldbare Stellenangebote vorhanden |

UC-08 wird unabhängig von der Ausführung eines
Suchlaufs autonom durchgeführt.

## 7. Use-Case-Spezifikationen

| ID | Use Case | Akteure | Auslöser | Vorbedingung | Ergebnis / Nachbedingung |
|---|---|---|---|---|---|
| UC-01 | Suchprofil verwalten | AK-01 | Profil anlegen oder ändern | Profilverwaltung verfügbar | Gültiges Suchprofil gespeichert |
| UC-02 | Suchintervall konfigurieren | AK-01 | Suchhäufigkeit ändern | System konfigurierbar | Gültiges Suchintervall gespeichert |
| UC-03 | Stellensuche durchführen | AK-01, AK-02, AK-05 | Suchintervall oder Tastendruck | Gültiges Suchprofil, System betriebsbereit | Neue Stellen verarbeitet oder Fehler behandelt |
| UC-04 | Stellenangebote bewerten | AK-03, AK-05 | Neue Stellen vorhanden | Suchprofil und Stellendaten verfügbar | Stellen bewertet, sortiert und gefiltert oder Fehler behandelt |
| UC-05 | Stellenangebote bereitstellen | AK-01, AK-04, AK-05 | Meldbare Stellen vorhanden | Gültige Empfängeradresse | Benachrichtigung an E-Mail-Dienst übergeben oder Fehler behandelt |
| UC-06 | Feedback geben und berücksichtigen | AK-01, AK-04, AK-05 | Antwortmail mit Stellen-IDs | Zuvor gemeldete Stellen | Positive Referenzen gespeichert oder ungültiges Feedback behandelt |
| UC-07 | Systemstatus abrufen | AK-01 | Betrachtung der Status-LED | System eingeschaltet | Betriebszustand erkennbar |
| UC-08 | Thermischen Dauerbetrieb sicherstellen | AK-05 | Systembetrieb und temperaturabhängiger Kühlbedarf | Geeignete Stromversorgung | Temperaturabhängige aktive Kühlung bzw. definierte Schutzreaktion |
| UC-09 | Systembetrieb aufnehmen und wiederherstellen | AK-01, AK-05 | Inbetriebnahme oder Stromwiederkehr | Geeignete Stromversorgung | Betriebsbereitschaft oder definierter Fehlerzustand |

## 8. Detaillierte Spezifikation – UC-03

| Merkmal | Beschreibung |
|---|---|
| ID | UC-03 |
| Bezeichnung | Stellensuche durchführen |
| Ziel | Automatisierte und bedarfsgerechte Identifikation neuer Stellenangebote |
| Akteure | AK-01, AK-02, AK-05 |
| Auslöser A | Suchintervall abgelaufen |
| Auslöser B | Taster betätigt |
| Vorbedingung | System betriebsbereit und gültiges Suchprofil vorhanden |
| Nachbedingung | Suchlauf abgeschlossen oder Fehler behandelt |
| Zielbezug | Z-01.1, Z-04.1, Z-04.2 |
| Stakeholderanforderungen | SR-01, SR-05, SR-06, SR-14 |

### 8.1 Aktivitätsdiagramm – Stellensuche

```mermaid
flowchart TD

    A["Suchintervall abgelaufen"] --> C
    B["Taster betätigt"] --> C

    C{"Suchlauf bereits aktiv?"}

    C -->|Ja| E["Keinen weiteren Suchlauf starten"]
    C -->|Nein| D["Suchlauf starten"]

    D --> S["Status-LED aktualisieren"]
    S --> F["Stellenangebote über BA-API abrufen"]

    F --> G{"Abruf erfolgreich?"}

    G -->|Nein| ERR["Fehler behandeln und protokollieren"]
    G -->|Ja| H{"Neue Stellen vorhanden?"}

    H -->|Nein| ENDE["Suchlauf abschließen"]
    H -->|Ja| I["UC-04: Stellenangebote bewerten"]

    I --> J{"Bewertung erfolgreich?"}
    J -->|Nein| ERR
    J -->|Ja| K{"Meldbare Stellen vorhanden?"}

    K -->|Nein| ENDE
    K -->|Ja| L["UC-05: Angebote bereitstellen"]

    L --> M{"Übergabe erfolgreich?"}
    M -->|Nein| ERR
    M -->|Ja| N["Erfolgreich gemeldete Stellen speichern"]

    N --> ENDE
    ENDE --> READY["Status: Bereit"]

    ERR --> ERROR["Definierter Fehlerzustand"]

    E --> STOP(["Ende"])
    READY --> STOP
    ERROR --> STOP

    classDef action fill:#F1F5F9,stroke:#64748B,color:#334155
    classDef decision fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef error fill:#FEE2E2,stroke:#DC2626,color:#991B1B

    class C,G,H,J,K,M decision
    class ERR,ERROR error
    class A,B,D,E,S,F,I,L,N,ENDE,READY action
```

Die Behandlung paralleler Suchläufe und das
konkrete Fehlerverhalten sind vor der Freigabe
abzustimmen.

## 9. Detaillierte Spezifikation – UC-08

| Merkmal | Beschreibung |
|---|---|
| ID | UC-08 |
| Bezeichnung | Thermischen Dauerbetrieb sicherstellen |
| Typ | Autonomer Betriebsanwendungsfall |
| Unterstützender Akteur | AK-05 |
| Nutznießer | AK-01 |
| Ziel | Thermisch bedingte Funktionsbeeinträchtigungen vermeiden |
| Auslöser | Inbetriebnahme des Systems |
| Vorbedingung | Geeignete Stromversorgung |
| Hauptablauf | Temperatur erfassen, Kühlbedarf bestimmen und Kühlung bedarfsgerecht anpassen |
| Fehlerablauf | Ungültige Temperaturwerte und erkannte unzureichende Kühlwirkung behandeln |
| Endbedingung | Systembetrieb beendet |
| Zielbezug | Z-05.2, Z-05.2.1–3 |
| Stakeholderanforderungen | SR-07, SR-09, SR-10, SR-14 |
| Constraint | C-06 |
| Systemanforderungen | FA-13–15, NFA-05 |

### 9.1 Aktivitätsdiagramm – Aktive Kühlung

```mermaid
flowchart TD

    START(["Systemstart"]) --> A["Temperatur erfassen"]

    A --> B{"Temperaturwert gültig?"}

    B -->|Nein| ERR["Definierte Schutzreaktion auslösen"]
    B -->|Ja| C["Kühlbedarf bestimmen"]

    C --> D["Lüfter bedarfsgerecht ansteuern"]

    D --> E["Thermischen Zustand überwachen"]

    E --> F{"Thermischer Fehler erkannt?"}

    F -->|Ja| ERR
    F -->|Nein| G["Betriebszustand protokollieren"]

    ERR --> G

    G --> H{"System weiterhin in Betrieb?"}

    H -->|Ja| W["Bis zur nächsten Messung warten"]
    W --> A

    H -->|Nein| STOP(["Ende"])

    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef decision fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef error fill:#FEE2E2,stroke:#DC2626,color:#991B1B

    class A,C,D,E,G,W thermal
    class B,F,H decision
    class ERR error
```

Die Kühlfunktion muss unabhängig von der
Netzwerkverfügbarkeit und der Ausführung eines
Suchlaufs verfügbar sein, solange eine geeignete
Stromversorgung besteht.

Die konkrete Regelstrategie, thermischen Grenzwerte,
Fehlererkennung und Schutzreaktionen werden im
Requirements Engineering und Architekturentwurf
konkretisiert.

## 10. Detaillierte Spezifikation – UC-09

| Merkmal | Beschreibung |
|---|---|
| ID | UC-09 |
| Bezeichnung | Systembetrieb aufnehmen und wiederherstellen |
| Beteiligte Akteure | AK-01, AK-05 |
| Ziel | Betriebsbereitschaft selbstständig herstellen |
| Auslöser | Inbetriebnahme oder Wiederherstellung der Stromversorgung |
| Vorbedingung | Geeignete Stromversorgung vorhanden |
| Hauptablauf | System starten, Konfiguration laden, Systemfunktionen initialisieren und Betriebszustand anzeigen |
| Fehlerablauf | Fehlende Konfiguration oder Netzwerkverbindung erkennen und gemäß Fehlerstrategie behandeln |
| Nachbedingung | Betriebsbereitschaft oder definierter Fehlerzustand |
| Zielbezug | Z-05.1 |
| Stakeholderanforderungen | SR-07, SR-14 |
| Systemanforderungen | FA-12–16, NFA-01–03 |

## 11. Rückverfolgbarkeit

| Use Case | Systemziel | Stakeholderanforderungen | Systemanforderungen |
|---|---|---|---|
| UC-01 | Z-03.1 | SR-03 | FA-01, FA-02 |
| UC-02 | Z-04.1 | SR-05 | FA-02, FA-03 |
| UC-03 | Z-01.1, Z-04.1, Z-04.2 | SR-01, SR-05, SR-06, SR-14 | FA-04–06, FA-13, NFA-02, NFA-04, C-02, C-05 |
| UC-04 | Z-02.1, Z-02.2, Z-03.2 | SR-02, SR-04, SR-14 | FA-07, FA-08, FA-13, NFA-02, C-03 |
| UC-05 | Z-01.2, Z-04 | SR-01, SR-05, SR-14 | FA-09, FA-13, NFA-02, C-04 |
| UC-06 | Z-03.2 | SR-04, SR-14 | FA-10, FA-11, FA-13, NFA-02, NFA-03, C-04 |
| UC-07 | Z-05.1 | SR-08 | FA-12, NFA-07, C-05 |
| UC-08 | Z-05.2 | SR-07, SR-09, SR-10, SR-14 | FA-13–15, NFA-05, C-06 |
| UC-09 | Z-05.1 | SR-07, SR-14 | FA-12–16, NFA-01–03 |

Die Zuordnungen beziehen sich auf die aktualisierte
Requirements-Baseline v0.3.

## 12. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Strukturierte Beschreibung des Systemverhaltens und der Interaktionen mit externen Akteuren |
| Ergebnis | Fünf Akteure, neun Use Cases und ergänzende Aktivitätsdiagramme |
| Konsequenz | Ableitung und Überprüfung der Systemanforderungen sowie Vorbereitung der Architektur und Verifikation |

## 13. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.3 | Ergänzung von AK-05 und UC-09 |
| v0.4 | Ergänzung der Verbindung zwischen AK-05 und UC-08 sowie Aktualisierung der Spezifikationen und Traceability |

Offene Annahmen und technische Festlegungen sind
vor der Requirements-Freigabe abzustimmen.

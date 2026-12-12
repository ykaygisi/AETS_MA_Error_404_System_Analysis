# Ziele-Mittel-Hierarchie

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.2 |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Die Ziele-Mittel-Hierarchie dient der systematischen
Zerlegung des übergeordneten Systemziels in Teilziele
und geeignete Mittel zur Zielerreichung.

Grundlage: [Vision, Mission und Value](vision_mission_value.md)

## 2. Ziele-Mittel-Hierarchie des Gesamtsystems

```mermaid
flowchart TD

    Z00["Z-00: Effiziente, personalisierte und zuverlässige Stellensuche ermöglichen"]

    Z00 --> Z01["Z-01: Manuellen Suchaufwand reduzieren"]
    Z00 --> Z02["Z-02: Relevanz der Stellenangebote erhöhen"]
    Z00 --> Z03["Z-03: Individuelle Präferenzen berücksichtigen"]
    Z00 --> Z04["Z-04: Stellenangebote rechtzeitig bereitstellen"]
    Z00 --> Z05["Z-05: Zuverlässige Informationsversorgung gewährleisten"]

    Z01 --> Z011["Z-01.1: Stellen automatisch identifizieren"]
    Z01 --> Z012["Z-01.2: Stellen automatisch bereitstellen"]

    Z02 --> Z021["Z-02.1: Passung bewerten"]
    Z02 --> Z022["Z-02.2: Irrelevante Angebote reduzieren"]

    Z03 --> Z031["Z-03.1: Suchkriterien verwalten"]
    Z03 --> Z032["Z-03.2: Rückmeldungen berücksichtigen"]

    Z04 --> Z041["Z-04.1: Regelmäßig neue Stellen erkennen"]
    Z04 --> Z042["Z-04.2: Bedarfsgerechte Suche ermöglichen"]

    Z05 --> Z051["Z-05.1: Funktionsfähigkeit und Statuserkennbarkeit"]
    Z05 --> Z052["Z-05.2: Thermisch stabiler Dauerbetrieb"]

    Z011 --> M011["Automatisierter BA-API-Abruf"]
    Z012 --> M012["E-Mail-Benachrichtigung"]
    Z021 --> M021["LLM-gestütztes Matching"]
    Z022 --> M022["Sortierung und Filterung"]
    Z031 --> M031["Individuelles Suchprofil"]
    Z032 --> M032["Feedback und positive Referenzen"]
    Z041 --> M041["Konfigurierbares Suchintervall"]
    Z042 --> M042["Manuelle Auslösung per Taster"]

    Z051 --> M051["Fehlerbehandlung, Datenpersistenz, Status-LED und Wiederanlauf"]
    Z052 --> M052["Temperaturerfassung und aktive Kühlung"]

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef goal fill:#E2E8F0,stroke:#64748B,color:#1E293B
    classDef means fill:#F8FAFC,stroke:#94A3B8,color:#334155
    classDef thermal fill:#D1FAE5,stroke:#059669,color:#064E3B

    class Z00 root
    class Z01,Z02,Z03,Z04,Z05 goal
    class Z011,Z012,Z021,Z022,Z031,Z032,Z041,Z042,Z051 goal
    class M011,M012,M021,M022,M031,M032,M041,M042,M051 means
    class Z052,M052 thermal
```

## 3. Zuordnung zu den Value-Dimensionen

| Ziel-ID | Systemziel | Value |
|---|---|---|
| Z-01 | Manuellen Suchaufwand reduzieren | V-01 |
| Z-02 | Relevanz der Stellenangebote erhöhen | V-02 |
| Z-03 | Individuelle Präferenzen berücksichtigen | V-03 |
| Z-04 | Stellenangebote rechtzeitig bereitstellen | V-04 |
| Z-05 | Zuverlässige Informationsversorgung gewährleisten | V-05 |

## 4. Schwerpunktthema – Aktive Kühlung

```mermaid
flowchart TD

    V05["V-05: Zuverlässigkeit"]

    V05 --> Z05["Z-05: Zuverlässige Informationsversorgung gewährleisten"]

    Z05 --> Z052["Z-05.2: Thermisch stabilen Dauerbetrieb ermöglichen"]

    Z052 --> Z0521["Z-05.2.1: Temperaturzustand erfassen"]
    Z052 --> Z0522["Z-05.2.2: Thermische Grenzwerte einhalten"]
    Z052 --> Z0523["Z-05.2.3: Thermische Fehlerfolgen begrenzen"]

    Z0521 --> M1["Regelmäßige Temperaturmessung"]
    Z0522 --> M2["Temperaturabhängige aktive Kühlung mittels Lüfter"]
    Z0523 --> M3["Fehlererkennung und definierte Schutzreaktionen"]

    classDef root fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef goal fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef means fill:#F8FAFC,stroke:#94A3B8,color:#334155

    class V05,Z05 root
    class Z052,Z0521,Z0522,Z0523 goal
    class M1,M2,M3 means
```

Konkrete Temperaturgrenzwerte, Messintervalle und
Regelstrategien werden im Requirements Engineering
und im Architekturentwurf festgelegt.

## 5. Rückverfolgbarkeit zu den Use Cases

| Ziel-ID | Teilziel | Use Case |
|---|---|---|
| Z-01.1 | Stellen automatisch identifizieren | UC-03 |
| Z-01.2 | Stellen automatisch bereitstellen | UC-05 |
| Z-02.1 | Passung bewerten | UC-04 |
| Z-02.2 | Irrelevante Angebote reduzieren | UC-04 |
| Z-03.1 | Suchkriterien verwalten | UC-01 |
| Z-03.2 | Rückmeldungen berücksichtigen | UC-04, UC-06 |
| Z-04.1 | Regelmäßig neue Stellen erkennen | UC-02, UC-03 |
| Z-04.2 | Bedarfsgerechte Suche ermöglichen | UC-03 |
| Z-05.1 | Funktionsfähigkeit und Statuserkennbarkeit | UC-07, UC-09 |
| Z-05.2 | Thermisch stabiler Dauerbetrieb | UC-08 |

## 6. Potenzielle Zielkonflikte

| ID | Zielkonflikt | Möglicher Lösungsansatz |
|---|---|---|
| ZK-01 | Aktualität vs. Betriebskosten | Konfigurierbare Suchintervalle |
| ZK-02 | Trefferqualität vs. Vollständigkeit | Geeignete Relevanzkriterien |
| ZK-03 | Personalisierung vs. Datenschutz | Datenminimierung |
| ZK-04 | Thermische Stabilität vs. Energieverbrauch | Bedarfsgerechte Kühlung |
| ZK-05 | Thermische Stabilität vs. Geräuschentwicklung | Geeignete Lüfterregelstrategie |
| ZK-06 | Schnelle Kühlreaktion vs. Schalthäufigkeit | Geeignete Regelcharakteristik |

Die Zielkonflikte stellen vorläufige qualitative
Einschätzungen dar.

## 7. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Systematische Zerlegung des übergeordneten Systemziels in Teilziele und Mittel. |
| Ergebnis | Fünf übergeordnete Teilziele sowie eine detaillierte Betrachtung der aktiven Kühlung. |
| Konsequenz | Grundlage für Stakeholderanalyse, Use-Case-Modell und Requirements Engineering. |

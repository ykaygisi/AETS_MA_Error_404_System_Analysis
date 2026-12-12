# Stakeholderanalyse

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.4 |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Die Stakeholderanalyse dient der systematischen
Identifikation relevanter Interessengruppen,
der Erfassung ihrer Bedürfnisse sowie der
Bewertung ihres Einflusses und Interesses.

Grundlage: [Ziele-Mittel-Hierarchie](goal_hierarchy.md)

## 2. Stakeholderidentifikation

| ID | Stakeholder | Rolle | Bezug |
|---|---|---|---|
| SH-01 | NutzerIn / BetreiberIn | Nutzung und Betrieb | System |
| SH-02 | Auftraggeber / Modulverantwortlicher | Anforderungsgeber und Bewertung | System und Projekt |
| SH-04 | Bundesagentur für Arbeit | Stellendatenanbieter | System |
| SH-05 | LLM-Anbieter | KI-Dienstanbieter | System |
| SH-06 | E-Mail-Provider | Kommunikationsdienstanbieter | System |
| SH-07 | Projektteam (I, Y, P) | Entwicklung und Test | Projekt |
| SH-08 | Verantwortliche der Betriebsinfrastruktur | Bereitstellung der Betriebsumgebung | System |

### 2.1 Stakeholderübersicht

```mermaid
flowchart TD

    SYS["RPi-JUS<br/>Entwicklung und Betrieb"]

    SH01["SH-01<br/>NutzerIn / BetreiberIn"]
    SH02["SH-02<br/>Auftraggeber / Modulverantwortlicher"]
    SH04["SH-04<br/>Bundesagentur für Arbeit"]
    SH05["SH-05<br/>LLM-Anbieter"]
    SH06["SH-06<br/>E-Mail-Provider"]
    SH07["SH-07<br/>Projektteam"]
    SH08["SH-08<br/>Betriebsinfrastruktur"]

    SH01 --- SYS
    SH02 --- SYS
    SH07 --- SYS

    SYS --- SH04
    SYS --- SH05
    SYS --- SH06
    SYS --- SH08

    classDef system fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef primary fill:#EFF6FF,stroke:#2563EB,color:#172554
    classDef external fill:#F1F5F9,stroke:#64748B,color:#334155
    classDef project fill:#D1FAE5,stroke:#059669,color:#064E3B

    class SYS system
    class SH01,SH02 primary
    class SH04,SH05,SH06,SH08 external
    class SH07 project
```

Die Nutzer- und Betreiberrolle sowie die Auftraggeber-
und Prüferrolle werden unter der Annahme gemeinsamer
Rollenwahrnehmung zusammengefasst.

SH-08 bezeichnet die Verantwortlichen der
Betriebsinfrastruktur und nicht die technischen
Infrastrukturkomponenten selbst.

## 3. Interessen- und Bedürfnisanalyse

| ID | Interessen und Erwartungen | Risiken und Befürchtungen |
|---|---|---|
| SH-01 | Zeitersparnis, relevante Stellenangebote, Personalisierung, einfache Bedienung, zuverlässiger Dauerbetrieb, Datenschutz | Irrelevante Angebote, verpasste Stellen, Überhitzung, Systemausfälle |
| SH-02 | Erfüllung der Aufgabenstellung, aktive Kühlung, methodisch fundierte Entwicklung | Nichterfüllung der Anforderungen, fehlende Nachvollziehbarkeit |
| SH-04 | Regelkonforme API-Nutzung | Übermäßige Abfragen, Verletzung der Nutzungsbedingungen |
| SH-05 | Regelkonforme API-Nutzung und Abrechnung | Überschreitung der Nutzungslimits, missbräuchliche Nutzung |
| SH-06 | Sicherer und regelkonformer E-Mail-Verkehr | Spam, unsichere Authentifizierung |
| SH-07 | Eindeutige Anforderungen, Realisierbarkeit, Testbarkeit, Einhaltung des Zeitplans | Unklare Anforderungen, Nacharbeit, technische Komplexität |
| SH-08 | Sicherer und störungsfreier Gerätebetrieb, Einhaltung der Netzwerk- und Aufstellbedingungen | Netzwerkstörungen, unzulässige Zugriffe, ungeeignete Aufstellbedingungen |

Die Interessen stellen teilweise abgeleitete Annahmen dar.
Konkrete Vorgaben der externen Dienstanbieter und
Infrastrukturverantwortlichen sind noch zu überprüfen.

## 4. Stakeholderbewertung

### 4.1 Bewertungsskala

| Wert | Einfluss | Interesse |
|---|---|---|
| 1 | Sehr gering | Sehr gering |
| 2 | Gering | Gering |
| 3 | Mittel | Mittel |
| 4 | Hoch | Hoch |
| 5 | Sehr hoch | Sehr hoch |

### 4.2 Bewertung der Stakeholder

| ID | Stakeholder | Einfluss | Interesse | Begründung |
|---|---|---|---|---|
| SH-01 | NutzerIn / BetreiberIn | 4 | 5 | Bestimmt Nutzerbedarf und Systemnutzen |
| SH-02 | Auftraggeber | 5 | 5 | Definiert die verbindliche Aufgabenstellung |
| SH-04 | Bundesagentur für Arbeit | 5 | 1 | Zentrale Abhängigkeit von der Datenquelle |
| SH-05 | LLM-Anbieter | 4 | 1 | Beeinflusst die Verfügbarkeit des KI-Matchings |
| SH-06 | E-Mail-Provider | 4 | 1 | Beeinflusst die Kommunikationsfunktionen |
| SH-07 | Projektteam | 5 | 5 | Verantwortlich für Realisierung und Projekterfolg |
| SH-08 | Betriebsinfrastruktur | 4 | 2 | Kann den Systembetrieb durch betriebliche Rahmenbedingungen ermöglichen oder einschränken |

Werte von 1 bis 3 werden als geringe bis mittlere
Ausprägung und Werte von 4 bis 5 als hohe
Ausprägung betrachtet.

Der Einfluss externer Dienstanbieter ergibt sich
insbesondere aus der technischen Abhängigkeit und
nicht aus einer direkten Entscheidungsbefugnis
innerhalb des Entwicklungsprojekts.

### 4.3 Einfluss-Interesse-Matrix

```mermaid
quadrantChart

    title Einfluss-Interesse-Matrix

    x-axis Geringes Interesse --> Hohes Interesse
    y-axis Geringer Einfluss --> Hoher Einfluss

    quadrant-1 Eng einbinden
    quadrant-2 Zufriedenstellen
    quadrant-3 Beobachten
    quadrant-4 Informieren

    SH-01 NutzerIn: [0.85, 0.75]
    SH-02 Auftraggeber: [0.90, 0.95]
    SH-04 BA: [0.10, 0.95]
    SH-05 LLM-Anbieter: [0.10, 0.75]
    SH-06 E-Mail-Provider: [0.10, 0.75]
    SH-07 Projektteam: [0.90, 0.95]
    SH-08 Infrastruktur: [0.30, 0.75]
```

Stakeholder mit identischen Bewertungen können sich
in der grafischen Darstellung überlagern.
Die Bewertungstabelle ist maßgeblich; die Matrix
dient der qualitativen Visualisierung.

## 5. Abgeleitete Stakeholderanforderungen

| ID | Stakeholder | Stakeholderanforderung | Zielbezug |
|---|---|---|---|
| SR-01 | SH-01 | Manuellen Rechercheaufwand reduzieren | Z-01 |
| SR-02 | SH-01 | Relevante Stellenangebote erhalten | Z-02 |
| SR-03 | SH-01 | Individuelle Suchkriterien festlegen und ändern | Z-03.1 |
| SR-04 | SH-01 | Durch Rückmeldungen zukünftige Empfehlungen verbessern | Z-03.2 |
| SR-05 | SH-01 | Neue Stellenangebote regelmäßig und rechtzeitig erhalten | Z-04.1 |
| SR-06 | SH-01 | Bei Bedarf einen zusätzlichen Suchlauf auslösen | Z-04.2 |
| SR-07 | SH-01, SH-02 | Zuverlässigen und weitgehend selbstständigen Dauerbetrieb einschließlich Wiederherstellung der Betriebsbereitschaft nach Unterbrechungen gewährleisten | Z-05.1 |
| SR-08 | SH-01 | Aktuellen Betriebszustand erkennen | Z-05.1 |
| SR-09 | SH-01, SH-02 | Thermische Funktionsfähigkeit im Dauerbetrieb gewährleisten | Z-05.2 |
| SR-10 | SH-01 | Thermische Störungen erkennen und deren Folgen begrenzen | Z-05.2.3 |
| SR-11 | SH-01 | Personenbezogene Daten und Zugangsdaten schützen | Übergreifend |
| SR-12 | SH-04, SH-05, SH-06 | Nutzungsbedingungen externer Dienste einhalten | Übergreifend |
| SR-13 | SH-01 | Wartungsaufwand gering halten | Z-05.1 |
| SR-14 | SH-01, SH-08 | Zuverlässigen Systembetrieb unter verfügbaren Netzwerk-, Stromversorgungs- und Aufstellbedingungen ermöglichen, ohne die Betriebsinfrastruktur unzulässig zu beeinträchtigen | Z-05 |

### 5.1 Technische Vorgaben des Auftraggebers

| ID | Technische Vorgabe | Quelle |
|---|---|---|
| C-01 | Betrieb auf einem Raspberry Pi | Grundaufgabe |
| C-02 | Nutzung der BA-Jobsuche-API | Grundaufgabe |
| C-03 | LLM-gestütztes Matching mittels API | Grundaufgabe |
| C-04 | Benachrichtigung und Feedback per E-Mail | Grundaufgabe |
| C-05 | Statusanzeige mittels LED und manuelle Suchlaufauslösung mittels Taster | Grundaufgabe |
| C-06 | Temperaturabhängige aktive Kühlung mittels Lüfter | Schwerpunktthema |

Die Constraint-IDs entsprechen der aktuellen
Requirements-Baseline.

### 5.2 Projekt- und Prozessanforderungen

| ID | Stakeholder | Prozessanforderung |
|---|---|---|
| PA-01 | SH-02, SH-07 | Methodisch fundiertes und nachvollziehbares Vorgehen |
| PA-02 | SH-07 | Rückverfolgbarkeit und Testbarkeit der Systemanforderungen |
| PA-03 | SH-02, SH-07 | Dokumentation und Abstimmung von Annahmen |
| PA-04 | SH-02 | Nachvollziehbarkeit der rollenspezifischen Einzelleistungen |
| PA-05 | SH-02, SH-07 | Einhaltung der Termine und formellen Abgabevorgaben |
| PA-06 | SH-07 | Versionierte und reproduzierbare Entwicklungsdokumentation |

## 6. Potenzielle Stakeholder- und Zielkonflikte

| ID | Beteiligte Stakeholder | Potenzieller Konflikt | Maßnahme |
|---|---|---|---|
| SK-01 | SH-01, SH-04, SH-05 | Aktualität vs. API-Limits und Betriebskosten | Konfigurierbare Suchintervalle |
| SK-02 | SH-01, SH-05 | Personalisierung vs. Datenschutz | Datenminimierung |
| SK-03 | SH-02, SH-07 | Funktionsumfang vs. Entwicklungsaufwand | Priorisierung der Anforderungen |
| SK-04 | SH-01, SH-02 | Thermische Stabilität vs. Energieverbrauch und Geräuschentwicklung | Bedarfsgerechte Kühlung |
| SK-05 | SH-01, SH-06 | Regelmäßige Benachrichtigung vs. übermäßiger E-Mail-Verkehr | Relevanzfilter und Duplikatvermeidung |
| SK-06 | SH-02, SH-07 | Implementierungsaufwand vs. wissenschaftliche Dokumentation | Fortlaufende Dokumentation |
| SK-07 | SH-01, SH-08 | Internetverfügbarkeit vs. Netzwerkbeschränkungen | Netzwerkbedingungen abstimmen |
| SK-08 | SH-01, SH-08 | Dauerbetrieb vs. Einschränkungen am Aufstellort | Aufstellbedingungen abstimmen |

Die aufgeführten Konflikte sind potenzielle
Konflikte und keine empirisch bestätigten
Interessengegensätze.

## 7. Maßnahmen zur Stakeholdereinbindung

| ID | Strategie | Maßnahme | Verantwortlich |
|---|---|---|---|
| SH-01 | Eng einbinden | Nutzerbedarf und Validierungskriterien abstimmen | Y |
| SH-02 | Eng einbinden | Aufgabenstellung und Anforderungen abstimmen | Alle |
| SH-04 | Zufriedenstellen | API-Dokumentation und Nutzungsbedingungen prüfen | P, Y |
| SH-05 | Zufriedenstellen | Kosten, Nutzungslimits und Datenverarbeitung prüfen | P, I |
| SH-06 | Zufriedenstellen | Schnittstellen und Kommunikationsbedingungen prüfen | P |
| SH-07 | Eng einbinden | Reviews und gemeinsame Freigaben durchführen | Alle |
| SH-08 | Zufriedenstellen | Netzwerkzugang, Stromversorgung und Aufstellbedingungen klären | I, P |

## 8. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Systematische Identifikation und Bewertung relevanter Stakeholder und ihrer Bedürfnisse |
| Ergebnis | Sieben Stakeholder, 14 Stakeholderanforderungen, sechs technische Constraints, sechs Prozessanforderungen und acht potenzielle Konflikte |
| Konsequenz | Grundlage für Use-Case-Modell, Requirements-Baseline und Validierung |

## 9. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.1 | Initiale Identifikation von neun Stakeholdern |
| v0.2 | Konsolidierung auf sechs Stakeholder |
| v0.3 | Wiederaufnahme der Betriebsinfrastruktur als SH-09 |
| v0.4 | Umbenennung der Betriebsinfrastruktur in SH-08 und Konkretisierung von SR-07 und SR-14 |

Die Stakeholderbewertungen und abgeleiteten
Annahmen sind vor der Baseline-Freigabe
gemeinsam abzustimmen.

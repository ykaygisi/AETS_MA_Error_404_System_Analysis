# Annahmen-Log

| Merkmal | Beschreibung |
|---|---|
| Projekt | RPi-JUS |
| Verantwortlich | Yigit – System Analyst |
| Version | v0.3 |
| Meilenstein | M2 – Requirements-Baseline |
| Status | Entwurf zur Abstimmung |

## 1. Zielsetzung

Das Annahmen-Log dokumentiert unbestätigte Annahmen,
vorläufige Festlegungen und offene Entscheidungen
der Systemanalyse.

Dadurch werden die Nachvollziehbarkeit der
Anforderungsableitung und die kontrollierte
Weiterentwicklung der Requirements-Baseline
sichergestellt.

Grundlagen:
- [Ziele-Mittel-Hierarchie](goal_hierarchy.md)
- [Stakeholderanalyse](stakeholder_analysis.md)
- [Use-Case-Modell](use_cases.md)
- [Requirements-Baseline](system_requirements.md)
- [Utility Tree](utility_tree.md)

## 2. Statusdefinition

| Status | Bedeutung |
|---|---|
| Offen | Annahme wurde noch nicht bestätigt |
| Bestätigt | Annahme wurde geprüft und abgestimmt |
| Geändert | Annahme wurde durch eine neue Festlegung ersetzt |
| Verworfen | Annahme wird nicht weiter berücksichtigt |

## 3. Allgemeine Annahmen

| ID | Kategorie | Annahme / vorgeschlagene Festlegung | Begründung | Requirement-Bezug | Status |
|---|---|---|---|---|---|
| AL-01 | Nutzung | Eine private NutzerIn, die gleichzeitig BetreiberIn ist | Begrenzung des Systemumfangs | FA-01, SH-01 | Offen |
| AL-02 | Rollen | Auftraggeber und Prüfer werden gemeinsam betrachtet | Vermeidung redundanter Stakeholder | SH-02 | Offen |
| AL-03 | Profilverwaltung | Profilpflege über eine Konfigurationsdatei | Geringer Implementierungsaufwand | FA-01, FA-02 | Offen |
| AL-04 | Suchintervall | Standard einmal täglich; konfigurierbar zwischen 1 h und 7 Tagen | Aktualität und Betriebskosten | FA-03 | Offen |
| AL-05 | Parallelität | Keine gleichzeitig ausgeführten Suchläufe | Vermeidung redundanter Benachrichtigungen | FA-04 | Offen |
| AL-06 | Duplikate | Bereits gemeldete Stellen werden 90 Tage gespeichert und innerhalb dieser Frist nicht erneut gemeldet | Vermeidung redundanter Angebote | FA-06 | Offen |
| AL-07 | KI-Matching | Passungsbewertung zwischen 0 und 100 Punkten; Schwellwert bei 50 Punkten | Vergleichbarkeit und Filterbarkeit | FA-07, FA-08 | Offen |
| AL-08 | Benachrichtigung | Ohne meldbare neue Stellen erfolgt keine E-Mail | Vermeidung unnötiger Benachrichtigungen | FA-09 | Offen |
| AL-09 | Kommunikation | Eigenes Systempostfach mit SMTP und IMAP | Trennung vom privaten Postfach | C-04 | Offen |
| AL-10 | Feedback | Nur bekannte Stellen-IDs aus autorisierten Antwortmails werden berücksichtigt | Datenintegrität | FA-10 | Offen |
| AL-11 | Lernfähigkeit | Maximal zehn aktuelle positive Referenzen werden bei der LLM-Bewertung berücksichtigt | Begrenzung von Aufwand und API-Kosten | FA-07, FA-11 | Offen |
| AL-12 | Statusanzeige | Drei unterscheidbare Zustände: Bereit, Suchlauf aktiv und Fehler | Verständliche Bedienung | FA-12 | Offen |
| AL-13 | Fehlerbehandlung | Dienst- und Netzwerkfehler werden protokolliert; fehlgeschlagene Suchläufe werden beim nächsten regulären Intervall erneut versucht; lokale Kühlfunktionen bleiben verfügbar | Fehlertoleranz | FA-13, FA-15, NFA-02 | Offen |
| AL-14 | Zuverlässigkeit | Mindestens 14 Tage Dauerbetrieb ohne ungeplanten manuellen Eingriff | Messbarkeit der Zuverlässigkeit | NFA-01, QS-01 | Offen |
| AL-15 | Leistung | Maximal fünf Minuten Bearbeitungszeit bei bis zu 50 neuen Stellen; LED-Reaktion innerhalb einer Sekunde | Messbare Leistungsanforderungen | NFA-04, NFA-07 | Offen |
| AL-16 | Wirtschaftlichkeit | LLM-Kosten maximal 5 EUR pro Monat im vereinbarten Nutzungsprofil | Begrenzung der Betriebskosten | NFA-09, QS-19 | Offen |
| AL-17 | Ressourcen | Mittlere CPU-Auslastung unter 50 Prozent und keine Swap-Nutzung im definierten Normalbetrieb | Ressourcenschonender Betrieb | NFA-09, QS-20 | Offen |
| AL-18 | Datenschutz | Datenminimierung bei LLM-Aufrufen und geschützte lokale Speicherung von Zugangsdaten | Schutz personenbezogener Daten | NFA-06 | Offen |

Die Begrenzung auf zehn Referenzen in AL-11
betrifft deren Verwendung bei der Bewertung,
nicht die dauerhafte Speicherung positiver
Referenzen gemäß FA-11.

## 4. Annahmen zum Schwerpunktthema Lüfter

| ID | Annahme / vorgeschlagene Festlegung | Begründung | Requirement-Bezug | Status |
|---|---|---|---|---|
| AL-19 | CPU-Temperatur dient als Regelgröße | Nutzung vorhandener Sensorik | FA-14 | Offen |
| AL-20 | Temperaturmessintervall beträgt 1 s | Regelmäßige Temperaturüberwachung | FA-14 | Offen |
| AL-21 | Zweipunktregelung als mögliche Architekturvariante mit Einschaltung bei 60 °C und Ausschaltung bei 50 °C | Bedarfsgerechte Kühlung mit 10 °C Hysterese | FA-15 | Offen |
| AL-22 | Vorgeschlagene Maximaltemperatur beträgt 75 °C | Messbare thermische Betriebsgrenze | NFA-05.1, QS-05 | Offen |
| AL-23 | Maximale Reaktionszeit der Kühlung beträgt 2 s | Rechtzeitige Kühlreaktion | NFA-05.2, QS-06 | Offen |
| AL-24 | Umgebungstemperatur beim Lasttest beträgt 20–25 °C | Vergleichbare Messbedingungen | NFA-05.1 | Offen |
| AL-25 | Bei Sensorausfall wird der Lüfter nach Möglichkeit aktiviert und ein Fehler gemeldet | Begrenzung thermischer Fehlerfolgen | FA-13.1 | Offen |

Die thermischen Zielwerte stellen keine bestätigten
Hardwaregrenzwerte dar. Sie müssen anhand der
ausgewählten Hardware und thermischer Vorversuche
überprüft werden.

## 5. Ergänzende Annahmen zur Betriebsinfrastruktur

| ID | Kategorie | Annahme | Begründung | Requirement-Bezug | Status |
|---|---|---|---|---|---|
| AL-26 | Betriebsinfrastruktur | Geeignete Stromversorgung, zulässiger Netzwerkzugang und geeignete Aufstellbedingungen stehen zur Verfügung | Sicherstellung der Betriebsbedingungen | SH-08, SR-14, NFA-01, NFA-05 | Offen |
| AL-27 | Wiederanlauf | Automatischer Systemstart nach Stromwiederkehr ist mit der ausgewählten Hardware und Software realisierbar | Autonomer Dauerbetrieb | UC-09, FA-16, NFA-01, QS-02 | Offen |
| AL-28 | Kühlfunktion | Die Kühlung kann unabhängig von einer Netzwerkverbindung realisiert werden | Thermische Stabilität bei Netzwerkausfällen | UC-08, FA-15.3, QS-07 | Offen |

## 6. Offene Entscheidungen

| ID | Offene Entscheidung | Verantwortlich | Status |
|---|---|---|---|
| OE-01 | Raspberry-Pi-Modell und Lüfterbauart | I, P | Offen |
| OE-02 | Eigene Lüftersteuerung oder Firmware-Regelung | Alle | Offen |
| OE-03 | Lüfterausfallerkennung und thermische Schutzreaktionen | I, P, Y | Offen |
| OE-04 | Auswahl des LLM-Anbieters und E-Mail-Providers | P | Offen |
| OE-05 | API-Nutzungsbedingungen, Nutzungslimits und Netzwerkvorgaben | P, Y | Offen |
| OE-06 | Nutzerpersona, Testdatensatz und Erfolgskriterien der Validierungsstudie | Y | Offen |
| OE-07 | Netzwerkzugang, Stromversorgung, Aufstellbedingungen und Zuständigkeit SH-08 | I, P | Offen |
| OE-08 | Bestätigung der thermischen Grenzwerte und Lastbedingungen durch Vorversuche | P, Y | Offen |
| OE-09 | Zulässige Eingabebereiche und LLM-Ausgabeformat | Y, P | Offen |
| OE-10 | Maximal zulässige Wiederanlaufzeit | Y, I, P | Offen |
| OE-11 | Speicherfrist gemeldeter Stellen und Umgang mit dauerhaften positiven Referenzen | Y, P | Offen |
| OE-12 | Detaillierte Fehlerstrategie bei Dienst- und Netzwerkausfällen | Y, I, P | Offen |
| OE-13 | Bestätigung des Kosten- und Ressourcenbudgets | Y, P | Offen |
| OE-14 | Festlegung der Testbedingungen für Leistungs- und Dauerbetriebstests | Y, I, P | Offen |

## 7. Umgang mit Annahmen

```mermaid
flowchart TD

    A["Annahme identifizieren"]
    B["Im Annahmen-Log dokumentieren"]
    C["Mit Auftraggeber oder Projektteam abstimmen"]
    D{"Annahme bestätigt?"}
    E["Status: Bestätigt"]
    F{"Alternative Festlegung möglich?"}
    G["Annahme überarbeiten"]
    H["Status: Verworfen"]
    I["Auswirkungen auf Entwicklungsartefakte prüfen"]
    J["Requirements und abhängige Modelle aktualisieren"]

    A --> B
    B --> C
    C --> D

    D -->|Ja| E
    D -->|Nein| F

    F -->|Ja| G
    G --> B

    F -->|Nein| H

    E --> I
    H --> I
    I --> J

    classDef action fill:#F1F5F9,stroke:#64748B,color:#334155
    classDef decision fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef confirmed fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef rejected fill:#FEE2E2,stroke:#DC2626,color:#991B1B

    class A,B,C,G,I,J action
    class D,F decision
    class E confirmed
    class H rejected
```

Bestätigte Annahmen werden in die betroffenen
Entwicklungsartefakte übernommen.

Änderungen sind hinsichtlich ihrer Auswirkungen
auf Systemanforderungen, Architekturentscheidungen
und Testfälle zu bewerten.

## 8. Methodenbegründung

| Aspekt | Beschreibung |
|---|---|
| Warum? | Transparenz und Nachvollziehbarkeit unbestätigter Festlegungen |
| Ergebnis | 28 konsolidierte Annahmen und 14 offene Entscheidungen |
| Konsequenz | Gemeinsame Abstimmung, Konkretisierung der Requirements und Vorbereitung der Baseline-Freigabe |

## 9. Änderungsverlauf

| Version | Änderung |
|---|---|
| v0.2 | Konsolidierung der allgemeinen und thermischen Annahmen |
| v0.3 | Ergänzung der Betriebsinfrastruktur, des Wiederanlaufs, der Netzwerkunabhängigkeit, der offenen Entscheidungen und der Statusverwaltung |

Alle Annahmen und offenen Entscheidungen sind
vor der verbindlichen Freigabe zu prüfen.

Die AL-IDs beziehen sich auf den konsolidierten
Neuentwurf der Systemanalyse und ersetzen nicht
automatisch die A-IDs der ursprünglichen
Systemanalyse v0.1.


# 03 – Group Management

## Projektinformationen

- Zeitraum: 09.12.2026 – 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Status: Grundlagen erfolgreich umgesetzt

## Zielsetzung

Aufbau einer strukturierten Gruppenverwaltung innerhalb von Microsoft Entra ID zur zentralen Verwaltung von Benutzern, Geräten und zukünftigen Richtlinienzuweisungen.

Der Schwerpunkt liegt auf statischen und dynamischen Sicherheitsgruppen sowie der Vorbereitung einer kontrollierten Intune-Geräteverwaltung.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Microsoft Entra ID | Zentrale Gruppenverwaltung |
| Microsoft Entra ID P2 | Dynamische Gruppenmitgliedschaften |
| Microsoft Intune | Gruppenbasierte Richtlinienzuweisung |
| Dynamic Membership Rules | Automatisierte Gruppenmitgliedschaften |

## Implementierte Sicherheitsgruppen

| Gruppenname | Mitgliedschaftstyp | Verwendungszweck |
|---|---|---|
| SG-Intune-Test-Users | Zugewiesen | Intune-Testbenutzer |
| SG-Intune-Test-Devices | Zugewiesen | Kontrollierte Pilotgeräteverwaltung |
| SG-DYN-Users-IT | Dynamischer Benutzer | Automatische Zuordnung von IT-Mitarbeitern |
| SG-DYN-Devices-Windows | Dynamisches Gerät | Automatische Zuordnung von Windows-Geräten |

## Namenskonvention

Zur besseren Übersicht und administrativen Nachvollziehbarkeit wurde eine einheitliche Namenskonvention verwendet.

| Bezeichnung | Bedeutung |
|---|---|
| SG | Security Group |
| DYN | Dynamische Mitgliedschaft |
| Users | Benutzergruppe |
| Devices | Gerätegruppe |
| Test | Kontrollierte Testumgebung |

## Statische Sicherheitsgruppen

Statische Sicherheitsgruppen ermöglichen die gezielte administrative Zuweisung von Benutzern und Geräten.

Durchgeführte Implementierungen:

- Erstellung einer statischen Benutzergruppe
- Erstellung einer statischen Gerätegruppe
- Manuelle Zuweisung von Gruppenmitgliedern
- Konfiguration von Gruppenbesitzern
- Überprüfung der Gruppenmitgliedschaften
- Vorbereitung einer Pilotgruppe für Intune-Richtlinien

## Dynamische Sicherheitsgruppen

Dynamische Sicherheitsgruppen ermöglichen die automatische Aufnahme und Entfernung von Mitgliedern anhand definierter Attribute.

### Dynamische Benutzergruppe

Gruppenname: `SG-DYN-Users-IT`

Mitgliedschaftsregel:

```text
(user.department -eq "IT")
```

Alle Benutzer mit dem Abteilungsattribut IT werden automatisch der Gruppe zugeordnet.

### Dynamische Gerätegruppe

Gruppenname: `SG-DYN-Devices-Windows`

Mitgliedschaftsregel:

```text
(device.deviceOSType -eq "Windows")
```

Windows-Geräte werden anhand ihres Betriebssystemattributs automatisch der Gruppe zugeordnet.

## Praktischer Funktionstest

Zur Überprüfung der dynamischen Benutzergruppen wurde ein simulierter Abteilungswechsel durchgeführt.

Testbenutzer: Max Mustermann

| Testschritt | Abteilung | Dynamische Mitgliedschaft |
|---|---|---|
| Ausgangszustand | IT | Mitglied |
| Abteilungswechsel | HR | Kein Mitglied |
| Wiederherstellung | IT | Mitglied |

Die statische Gruppenmitgliedschaft blieb während des gesamten Tests unverändert.

### Testergebnis

Die dynamische Gruppenmitgliedschaft wurde entsprechend der definierten Mitgliedschaftsregel automatisch aktualisiert.

Damit wurde der Unterschied zwischen statischen und dynamischen Sicherheitsgruppen praktisch nachgewiesen.

## Gruppenarchitektur

```mermaid
flowchart TD
    A["Microsoft Entra ID"]
    A --> B["Statische Sicherheitsgruppen"]
    A --> C["Dynamische Sicherheitsgruppen"]
    B --> D["Intune-Test-Users"]
    B --> E["Intune-Test-Devices"]
    C --> F["IT-Mitarbeiter"]
    C --> G["Windows-Geräte"]
    D --> H["Microsoft Intune"]
    E --> H
```

## Troubleshooting und Fehleranalyse

Im Rahmen der Konfiguration der automatischen MDM-Registrierung wurde zunächst versehentlich eine Gerätegruppe anstelle einer Benutzergruppe ausgewählt.

### Fehlerursache

Der MDM User Scope definiert, welche Benutzer für die automatische MDM-Registrierung vorgesehen sind.

### Fehlerbehebung

- Überprüfung der ausgewählten Sicherheitsgruppe
- Entfernung der fälschlicherweise ausgewählten Gerätegruppe
- Zuweisung der korrekten Benutzergruppe
- Speicherung und Überprüfung der Konfiguration

### Erkenntnis

Eine korrekte Unterscheidung zwischen Benutzer- und Gerätegruppen ist für die erfolgreiche Implementierung von Microsoft Intune entscheidend.

## Einsatzmöglichkeiten

Die erstellten Sicherheitsgruppen bilden die Grundlage für zukünftige Implementierungen:

- Configuration Profiles
- Compliance Policies
- Application Deployment
- Endpoint Security
- Windows Update Management
- Windows LAPS
- BitLocker
- Kontrollierte Pilotbereitstellungen

## Erworbene Kenntnisse

- Statische und dynamische Sicherheitsgruppen
- Benutzer- und Geräteattribute
- Dynamische Mitgliedschaftsregeln
- Automatisierte Gruppenmitgliedschaften
- Gruppenbasierte Administration
- Benutzer- und gerätebezogene Richtlinienzuweisungen
- Pilotgruppen und kontrollierte Bereitstellungen
- Strukturierte Fehleranalyse

## Projektfortschritt

- [x] Statische Benutzergruppe erstellt
- [x] Statische Gerätegruppe erstellt
- [x] Dynamische Benutzergruppe erstellt
- [x] Dynamische Gerätegruppe erstellt
- [x] Dynamische Mitgliedschaftsregeln konfiguriert
- [x] Automatische Benutzerzuordnung getestet
- [x] Simulierten Abteilungswechsel durchgeführt
- [x] Dynamische Gerätezuordnung überprüft
- [x] Pilotgerät einer statischen Gerätegruppe zugewiesen
- [x] MDM User Scope korrigiert
- [ ] Erste Intune-Konfigurationsrichtlinie zuweisen
- [ ] Gruppenbasierte Anwendungsbereitstellung testen

## Sicherheit und Datenschutz

Alle Implementierungen erfolgen innerhalb einer isolierten privaten Testumgebung. Vertrauliche Informationen, Zugangsdaten und eindeutige Microsoft-Identifikatoren werden nicht veröffentlicht.

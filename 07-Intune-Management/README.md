
# 07 – Microsoft Intune Management

## Projektinformationen

- Projektbeginn: 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Testgerät: LAB-WIN11-01
- Status: In aktiver Entwicklung

## Zielsetzung

Aufbau einer zentralen Endgeräteverwaltung mit Microsoft Intune zur Administration, Konfiguration und Absicherung von Windows-Endgeräten.

Der Schwerpunkt liegt auf der praxisorientierten Umsetzung moderner Endpoint-Management-Konzepte unter Berücksichtigung von Sicherheitsanforderungen und unternehmenstypischen Administrationsprozessen.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Microsoft Intune | Zentrale Endgeräteverwaltung |
| Microsoft Intune Plan 1 | Lizenzierung der Geräteverwaltung |
| Microsoft Entra ID | Identitäts- und Zugriffsverwaltung |
| Microsoft Entra ID P2 | Erweiterte Identitätsfunktionen |
| Windows 11 Pro | Verwaltetes Client-Betriebssystem |
| Microsoft Hyper-V | Virtuelle Testumgebung |
| MDM | Mobile Device Management |
| PowerShell | Geplante Administration und Automatisierung |

## Bisherige Implementierungen

### Automatische Geräteregistrierung

Die automatische MDM-Registrierung wurde für eine definierte Benutzergruppe konfiguriert.

| Einstellung | Konfiguration |
|---|---|
| MDM User Scope | Some (Einige) |
| Zielgruppe | SG-Intune-Test-Users |
| Registrierungsart | Automatische MDM-Registrierung |
| Geräteidentität | Microsoft Entra Joined |
| Betriebssystem | Windows 11 Pro |

Durch die gruppenbasierte Konfiguration wird die automatische Registrierung auf ausgewählte Testbenutzer begrenzt.

### Verwaltetes Testgerät

| Eigenschaft | Konfiguration |
|---|---|
| Gerätename | LAB-WIN11-01 |
| Betriebssystem | Windows 11 Pro |
| Bereitstellung | Virtuelle Maschine |
| Hypervisor | Microsoft Hyper-V |
| Geräteidentität | Microsoft Entra Joined |
| Geräteverwaltung | Microsoft Intune |
| Authentifizierung | Windows Hello for Business |
| Benutzerberechtigungen | Standardbenutzer |
| TPM | Virtual TPM 2.0 |

### Gruppenbasierte Geräteverwaltung

Für die kontrollierte Zuweisung zukünftiger Richtlinien und Anwendungen wurden dedizierte Sicherheitsgruppen eingerichtet.

| Gruppe | Verwendungszweck |
|---|---|
| SG-Intune-Test-Users | Benutzerbasierte Zuweisungen |
| SG-Intune-Test-Devices | Kontrollierte Pilotgeräteverwaltung |
| SG-DYN-Users-IT | Dynamische Zuordnung von IT-Mitarbeitern |
| SG-DYN-Devices-Windows | Dynamische Zuordnung von Windows-Geräten |

Die Verwendung einer dedizierten Pilotgerätegruppe ermöglicht die kontrollierte Überprüfung neuer Konfigurationen vor einer möglichen breiteren Bereitstellung.

## Sicherheitskonzept

Die Testumgebung orientiert sich am Least-Privilege-Prinzip.

- Trennung administrativer und regulärer Benutzerkonten
- Verwendung von Standardbenutzern auf verwalteten Endgeräten
- Gruppenbasierte Zuweisung von Richtlinien
- Kontrollierte Bereitstellung neuer Konfigurationen
- TPM-gestützte Geräteauthentifizierung
- Trennung privater Hostsysteme von verwalteten Testgeräten

Die Unterstützung von Windows LAPS wurde auf Tenant-Ebene aktiviert. Die eigentliche LAPS-Richtlinie und deren praktische Überprüfung erfolgen in einem späteren Projektabschnitt.

## Geplante Implementierungen

### Device Configuration

- [ ] Configuration Profiles
- [ ] Settings Catalog
- [ ] Administrative Templates
- [ ] Geräteeinschränkungen
- [ ] Microsoft Edge-Konfiguration
- [ ] Verwaltung lokaler Gruppenmitgliedschaften

### Device Compliance

- [ ] Compliance Policies
- [ ] Überprüfung von Sicherheitsanforderungen
- [ ] Bewertung des Gerätekonformitätsstatus
- [ ] Maßnahmen bei nicht konformen Geräten
- [ ] Integration mit Conditional Access

### Application Management

- [ ] Microsoft Store Apps
- [ ] Win32 Application Deployment
- [ ] MSI-Anwendungsbereitstellung
- [ ] Required und Available Applications
- [ ] Detection Rules
- [ ] Company Portal
- [ ] Anwendungsbezogenes Troubleshooting

### Endpoint Security

- [ ] Windows LAPS
- [ ] BitLocker Management
- [ ] Microsoft Defender Antivirus
- [ ] Windows Firewall
- [ ] Attack Surface Reduction
- [ ] Endpoint Security Baselines

### Windows Update Management

- [ ] Windows Update Rings
- [ ] Feature Updates
- [ ] Quality Updates
- [ ] Update-Zuweisungen
- [ ] Überwachung des Update-Status

### Device Lifecycle Management

- [ ] Gerätesynchronisierung
- [ ] Remote Actions
- [ ] Remote Restart
- [ ] Retire
- [ ] Wipe
- [ ] Windows Autopilot

### Monitoring und Troubleshooting

- [ ] Intune-Geräteeigenschaften analysieren
- [ ] Richtlinienstatus überprüfen
- [ ] Zuweisungsfehler analysieren
- [ ] MDM-Ereignisprotokolle auswerten
- [ ] Intune Management Extension analysieren
- [ ] Anwendungsinstallationen überprüfen
- [ ] PowerShell-basierte Fehleranalyse

## Implementierungsstrategie

Neue Richtlinien und Konfigurationen werden nach einem strukturierten Verfahren umgesetzt:

1. Anforderungen definieren
2. Technische Voraussetzungen überprüfen
3. Geeignete Konfiguration erstellen
4. Richtlinie einer Pilotgruppe zuweisen
5. Gerätesynchronisierung überprüfen
6. Funktion am Testgerät validieren
7. Fehler und Abweichungen analysieren
8. Ergebnisse dokumentieren

## Bisher erworbene Kenntnisse

- Grundlagen von Microsoft Intune
- Zusammenhang zwischen Microsoft Entra ID und Intune
- Voraussetzungen der automatischen MDM-Registrierung
- Benutzer- und gerätebasierte Sicherheitsgruppen
- Gruppenbasierte Geräteregistrierung
- Grundlagen zentraler Endgeräteverwaltung
- Least-Privilege-Prinzip
- Kontrollierte Pilotgeräteverwaltung

## Projektfortschritt

- [x] Microsoft Intune bereitgestellt
- [x] Erforderliche Testlizenzen zugewiesen
- [x] Automatische MDM-Registrierung konfiguriert
- [x] Windows-11-Testgerät bereitgestellt
- [x] Microsoft Entra Join durchgeführt
- [x] Intune-Geräteregistrierung überprüft
- [x] Pilotgerätegruppe eingerichtet
- [x] Testgerät der Pilotgerätegruppe zugewiesen
- [ ] Intune-Geräteeigenschaften im Detail analysiert
- [ ] Gerätesynchronisierung praktisch getestet
- [ ] Erstes Konfigurationsprofil implementiert
- [ ] Erste Compliance Policy implementiert
- [ ] Erste Anwendung bereitgestellt
- [ ] Endpoint-Sicherheitsrichtlinien implementiert
- [ ] Windows Update Management eingerichtet
- [ ] Administrative Prozesse automatisiert

## Aktueller Projektstatus

Die grundlegende Infrastruktur für die zentrale Verwaltung von Windows-Endgeräten wurde erfolgreich aufgebaut.

Die weitere Entwicklung konzentriert sich auf die praktische Implementierung, Überprüfung und Fehleranalyse von Intune-Richtlinien, Sicherheitskonfigurationen und Anwendungsbereitstellungen.

Diese Dokumentation wird mit jeder erfolgreich durchgeführten Implementierung kontinuierlich erweitert.

## Sicherheit und Datenschutz

Alle Implementierungen erfolgen ausschließlich innerhalb einer privaten Testumgebung.

Vertrauliche Informationen, Zugangsdaten, Tenant-IDs, Geräte-IDs und sicherheitsrelevante Schlüssel werden nicht veröffentlicht.

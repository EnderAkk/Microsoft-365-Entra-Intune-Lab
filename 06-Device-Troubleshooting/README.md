
# 06 – Device Troubleshooting

## Projektinformationen

- Zeitraum: 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Testgerät: LAB-WIN11-01
- Status: Grundlagen erfolgreich umgesetzt

## Zielsetzung

Analyse und Überprüfung eines Microsoft Entra Joined Windows-11-Endgeräts hinsichtlich Geräteidentität, Authentifizierung, Cloud-Anbindung und zentraler Geräteverwaltung.

Der Schwerpunkt liegt auf der strukturierten Fehleranalyse und dem Verständnis technischer Zusammenhänge zwischen Windows, Microsoft Entra ID und Microsoft Intune.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Windows 11 Pro | Client-Betriebssystem |
| Microsoft Entra ID | Geräteidentität und Authentifizierung |
| Microsoft Intune | Zentrale Geräteverwaltung |
| Windows CMD | Technische Systemdiagnose |
| dsregcmd | Analyse des Geräteregistrierungsstatus |
| Windows Hello for Business | Kennwortlose Authentifizierung |
| Virtual TPM 2.0 | Schutz kryptografischer Schlüssel |
| Microsoft Hyper-V | Virtuelle Testumgebung |

## Durchgeführte Gerätediagnose

Zur Überprüfung des Registrierungs- und Authentifizierungsstatus wurde folgender Windows-Diagnosebefehl verwendet:

```cmd
dsregcmd /status
```

Der Befehl ermöglicht eine detaillierte Analyse der Geräteidentität, der Tenant-Zugehörigkeit und des Authentifizierungsstatus.

### Device State

| Parameter | Ergebnis | Bedeutung |
|---|---|---|
| AzureAdJoined | YES | Gerät ist Microsoft Entra Joined |
| DomainJoined | NO | Keine lokale Active-Directory-Domänenmitgliedschaft |
| EnterpriseJoined | NO | Keine Registrierung bei einem lokalen Device Registration Service |
| Device Name | LAB-WIN11-01 | Name des Testgeräts |

Die Ergebnisse bestätigen eine rein cloudbasierte Geräteidentität ohne lokale Active-Directory-Domänenmitgliedschaft.

### Vergleich der Join-Typen

| Join-Typ | AzureAdJoined | DomainJoined |
|---|---|---|
| Microsoft Entra Join | YES | NO |
| Active Directory Domain Join | NO | YES |
| Microsoft Entra Hybrid Join | YES | YES |

### Device Details

| Parameter | Bedeutung |
|---|---|
| DeviceId | Eindeutige Geräteidentität |
| Thumbprint | Fingerabdruck des Gerätezertifikats |
| DeviceCertificateValidity | Gültigkeitszeitraum des Gerätezertifikats |
| KeyContainerId | Identifikation des Schlüsselcontainers |
| KeyProvider | Anbieter für die kryptografische Schlüsselverwaltung |
| TpmProtected | Schutz des Geräteschlüssels durch TPM |
| DeviceAuthStatus | Authentifizierungsstatus des Geräts |

### Überprüfte Ergebnisse

- Geräteidentität erfolgreich bereitgestellt
- Gerätezertifikat vorhanden
- Kryptografischer Schlüssel durch TPM geschützt
- Geräteauthentifizierung erfolgreich
- Tenant-Zugehörigkeit überprüft

## Benutzer- und Authentifizierungsstatus

Im Rahmen der Diagnose wurden folgende Komponenten betrachtet:

- Windows Hello for Business
- Primary Refresh Token (PRT)
- Single Sign-on (SSO)
- Benutzeridentität
- Gerätebasierte Authentifizierung

Der Primary Refresh Token dient als Grundlage für die integrierte Anmeldung und den Zugriff auf unterstützte Microsoft-Cloud-Ressourcen.

## Troubleshooting – Hyper-V Enhanced Session Mode

### Fehlerbild

Bei der Anmeldung mit einem Standardbenutzer über den erweiterten Hyper-V-Sitzungsmodus wurde die Anmeldung aufgrund fehlender Remotedesktop-Anmelderechte verweigert.

### Ursachenanalyse

Der erweiterte Hyper-V-Sitzungsmodus verwendet Remotedesktop-Technologien.

Der verwendete Testbenutzer besitzt bewusst keine lokalen Administratorrechte und verfügte nicht über die erforderlichen Remotedesktop-Anmelderechte.

### Durchgeführte Maßnahme

- Erweiterten Sitzungsmodus deaktiviert
- Standardmäßige Hyper-V-Konsolenverbindung verwendet
- Benutzeranmeldung erneut durchgeführt
- Bildschirmauflösung innerhalb des Gastbetriebssystems angepasst

### Ergebnis

Die Anmeldung am virtuellen Windows-11-Testgerät war erfolgreich möglich.

Eine unnötige Erweiterung der Benutzerberechtigungen wurde vermieden.

### Geplante Optimierung

Gezielte Verwaltung lokaler Gruppenmitgliedschaften über Microsoft Intune unter Berücksichtigung des Least-Privilege-Prinzips.

## Troubleshooting-Methodik

Bei technischen Störungen wird folgende strukturierte Vorgehensweise angewendet:

1. Fehlerbild erfassen
2. Betroffene Komponenten identifizieren
3. System- und Registrierungsstatus überprüfen
4. Mögliche Ursachen eingrenzen
5. Geeignete Maßnahmen durchführen
6. Funktion überprüfen
7. Ergebnisse dokumentieren

## Erworbene Kenntnisse

- Analyse von Microsoft Entra Joined Geräten
- Verwendung von dsregcmd zur Systemdiagnose
- Unterscheidung verschiedener Geräteidentitätstypen
- Grundlagen der Geräteauthentifizierung
- Bedeutung von Gerätezertifikaten
- TPM-gestützte Schlüsselverwaltung
- Grundlagen von PRT und Single Sign-on
- Analyse lokaler Benutzerberechtigungen
- Troubleshooting virtueller Windows-Endgeräte
- Anwendung des Least-Privilege-Prinzips

## Projektfortschritt

- [x] Gerätestatus mit dsregcmd analysiert
- [x] Microsoft Entra Join überprüft
- [x] Geräteidentität überprüft
- [x] Gerätezertifikat analysiert
- [x] TPM-Schutz überprüft
- [x] Geräteauthentifizierung überprüft
- [x] Hyper-V-Anmeldeproblem analysiert
- [x] Alternative Konsolenanmeldung erfolgreich getestet
- [ ] Erweiterte Analyse von MDM-Ereignisprotokollen
- [ ] Troubleshooting von Intune-Richtlinien
- [ ] Troubleshooting von Anwendungsbereitstellungen
- [ ] Automatisierte Gerätediagnose mit PowerShell

## Ergebnis

Die grundlegende Diagnose eines cloudbasiert verwalteten Windows-Endgeräts wurde erfolgreich durchgeführt.

Die gewonnenen Erkenntnisse bilden die Grundlage für weiterführende Fehleranalysen im Bereich Microsoft Intune, Endpoint Management und Identity Management.

## Sicherheit und Datenschutz

Tenant-IDs, Geräte-IDs, Zertifikatsfingerabdrücke, kryptografische Schlüssel und Zugangsdaten werden in dieser öffentlichen Dokumentation bewusst nicht veröffentlicht.

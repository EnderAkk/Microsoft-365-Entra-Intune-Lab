# Microsoft-365-Entra-Intune-Lab
Hands-on Microsoft IT-Lab zur praxisorientierten Weiterbildung in Microsoft 365, Entra ID, Intune, Endpoint Management, Identity Management und Hybrid Infrastructure. Dokumentation von Implementierungen, Konfigurationen und Troubleshooting.

# Microsoft 365 - Entra ID & Intune Home Lab

## Projektübersicht

Dieses Projekt dokumentiert den Aufbau und die kontinuierliche Erweiterung einer eigenständigen Microsoft-IT-Testumgebung.

Der Schwerpunkt liegt auf der praxisorientierten Weiterbildung in den Bereichen Microsoft 365, Identity Management, Modern Workplace, Endpoint Management und IT-Systemadministration.

- Projektbeginn: 09.12.2026
- Projektverantwortlicher: Ender Akkaya
- Projektstatus: In aktiver Entwicklung
- Umgebung: Privates IT-Lab


## Projektdokumentation

| Nr. | Dokumentation | Status |
|---|---|---|
| 01 | [Tenant Setup](./01-Tenant-Setup/README.md) | Abgeschlossen |
| 02 | [Identity Management](./02-Identity-Management/README.md) | Grundlagen umgesetzt |
| 03 | [Group Management](./03-Group-Management/README.md) | Grundlagen umgesetzt |
| 04 | [Hyper-V Environment](./04-Hyper-V-Environment/README.md) | Abgeschlossen |
| 05 | [Device Enrollment](./05-Device-Enrollment/README.md) | Abgeschlossen |
| 06 | [Device Troubleshooting](./06-Device-Troubleshooting/README.md) | Wird erweitert |
| 07 | [Intune Management](./07-Intune-Management/README.md) | In aktiver Entwicklung |


## Projektziele

- Aufbau und Administration einer Microsoft-Cloud-Umgebung
- Verwaltung von Benutzern, Gruppen und Identitäten
- Zentrale Verwaltung von Windows-Endgeräten
- Implementierung von Konfigurations- und Sicherheitsrichtlinien
- Systematische Fehleranalyse und Troubleshooting
- Aufbau einer hybriden IT-Infrastruktur
- Automatisierung administrativer Aufgaben
- Erstellung nachvollziehbarer technischer Dokumentationen

## Eingesetzte Technologien

| Technologie | Einsatzzweck |
|---|---|
| Microsoft 365 Admin Center | Benutzer- und Lizenzverwaltung |
| Microsoft Entra ID | Identitäts- und Geräteverwaltung |
| Microsoft Entra ID P2 | Erweiterte Identitätsverwaltung |
| Microsoft Intune Plan 1 | Zentrale Endgeräteverwaltung |
| Microsoft Hyper-V | Virtualisierung |
| Windows 11 Pro | Testbetriebssystem |
| Windows Hello for Business | Kennwortlose Anmeldung |
| Microsoft Authenticator | Multi-Faktor-Authentifizierung |
| Windows CMD | Systemdiagnose |
| PowerShell | Geplante Administration und Automatisierung |

## Lab-Architektur

```mermaid
flowchart TD
    A[Microsoft Cloud Tenant]
    A --> B[Microsoft Entra ID]
    A --> C[Microsoft Intune]
    A --> D[Microsoft 365 Admin Center]
    B --> E[Benutzer und Sicherheitsgruppen]
    B --> F[Geräteidentität]
    C --> G[MDM-Geräteverwaltung]
    D --> H[Lizenzverwaltung]
    F --> I[LAB-WIN11-01]
    G --> I
    J[Hyper-V Host] --> I
```

## Virtuelle Testumgebung

| Komponente | Konfiguration |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Virtuelle Maschine | LAB-WIN11-01 |
| VM-Generation | Generation 2 |
| Betriebssystem | Windows 11 Pro |
| Virtuelle Prozessoren | 4 |
| Arbeitsspeicher | 4–8 GB dynamisch |
| Virtuelle Festplatte | 127 GB VHDX |
| Secure Boot | Aktiviert |
| Virtuelles TPM | Aktiviert |
| Netzwerk | Hyper-V Default Switch |
| Join-Typ | Microsoft Entra Joined |
| Geräteverwaltung | Microsoft Intune |

## Projektfortschritt

### Phase 1 – Tenant und Identitätsverwaltung

- [x] Eigenständigen Microsoft-Tenant eingerichtet
- [x] Microsoft Intune Plan 1 bereitgestellt
- [x] Microsoft Entra ID P2 bereitgestellt
- [x] Testbenutzer erstellt
- [x] Benutzerattribute konfiguriert
- [x] Lizenzen zugewiesen
- [x] Statische Sicherheitsgruppen erstellt
- [x] Dynamische Benutzergruppen erstellt
- [x] Dynamische Gerätegruppen erstellt
- [x] Dynamische Gruppenmitgliedschaften getestet

### Phase 2 – Virtualisierung und Gerätebereitstellung

- [x] Hyper-V eingerichtet
- [x] Virtuelle Windows-11-Testmaschine erstellt
- [x] Secure Boot und virtuelles TPM aktiviert
- [x] Windows 11 Pro installiert
- [x] Entra-Geräteeinstellungen konfiguriert
- [x] Automatische MDM-Registrierung konfiguriert
- [x] Microsoft Entra Join durchgeführt
- [x] Windows Hello for Business eingerichtet
- [x] Automatische Intune-Registrierung überprüft

### Phase 3 – Gerätediagnose und Verwaltung

- [x] Gerätestatus mit dsregcmd analysiert
- [x] Geräteidentität und Gerätezertifikat überprüft
- [x] Primary Refresh Token überprüft
- [x] Single-Sign-on-Status analysiert
- [x] Geräte-ID zwischen Client und Entra ID abgeglichen
- [x] Dynamische Gerätegruppenmitgliedschaft überprüft
- [x] Statische Pilotgerätegruppe zugewiesen
- [x] Gerät in Microsoft Intune überprüft
- [ ] Intune-Geräteeigenschaften im Detail analysieren
- [ ] Gerätesynchronisierung testen
- [ ] Lokale Benutzerberechtigungen überprüfen

### Phase 4 – Intune-Konfiguration und Sicherheit

- [ ] Configuration Profiles
- [ ] Settings Catalog
- [ ] Compliance Policies
- [ ] Endpoint Security
- [ ] Windows LAPS
- [ ] BitLocker
- [ ] Windows Update Management
- [ ] Application Deployment
- [ ] Conditional Access

### Phase 5 – Hybride IT-Infrastruktur

- [ ] Windows Server bereitstellen
- [ ] Active Directory Domain Services
- [ ] DNS und Domänencontroller
- [ ] Organisationseinheiten (OU)
- [ ] Gruppenrichtlinien (GPO)
- [ ] Klassischer Active Directory Domain Join
- [ ] Microsoft Entra Connect Sync
- [ ] Microsoft Entra Hybrid Join

### Phase 6 – Automatisierung

- [ ] PowerShell-Administration
- [ ] Automatisierte Benutzerverwaltung
- [ ] Automatisierte Geräteabfragen
- [ ] Administrative Skripte
- [ ] Microsoft Graph Grundlagen

## Praktische Übungen

Neben der technischen Implementierung werden eigenständige administrative Aufgaben durchgeführt.

Dazu gehören:

- Benutzer-Onboarding
- Lizenzzuweisung
- Gruppenverwaltung
- Gerätebereitstellung
- Überprüfung von Benutzerberechtigungen
- Fehlerdiagnose
- Überprüfung von Konfigurationen

## Troubleshooting

Auftretende technische Probleme werden systematisch dokumentiert.

Die Dokumentation umfasst:

1. Fehlerbeschreibung
2. Technische Ausgangssituation
3. Mögliche Ursachen
4. Durchgeführte Diagnose
5. Lösungsmaßnahmen
6. Überprüfung des Ergebnisses
7. Gewonnene Erkenntnisse

## Dokumentation

Die einzelnen Implementierungen werden schrittweise in separaten Projektverzeichnissen dokumentiert.

Die Dokumentation wird mit jeder weiteren praktischen Lerneinheit erweitert.

## Datenschutz und Sicherheit

Alle Implementierungen erfolgen ausschließlich in einer privaten, von produktiven Unternehmensumgebungen getrennten Testumgebung.

Es werden keine vertraulichen Unternehmensinformationen, Zugangsdaten, Kennwörter, Wiederherstellungsschlüssel oder personenbezogenen Kundendaten veröffentlicht.

## Autor

Ender Akkaya

Fachinformatiker für Systemintegration (IHK)

Schwerpunkte: Microsoft 365, Identity Management, Modern Workplace und IT-Systemadministration.

---

Learning by Doing - Continuous Learning & Practical IT Administration

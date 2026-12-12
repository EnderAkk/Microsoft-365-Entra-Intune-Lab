
# 04 – Hyper-V Environment

## Projektinformationen

- Zeitraum: 11.12.2026 – 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Status: Abgeschlossen

## Zielsetzung

Aufbau einer eigenständigen virtuellen Testumgebung zur praktischen Implementierung und Verwaltung von Windows-Endgeräten mit Microsoft Entra ID und Microsoft Intune.

Durch die Verwendung virtueller Maschinen können administrative Konfigurationen, Sicherheitsrichtlinien und Fehleranalysen durchgeführt werden, ohne das private Hostsystem direkt in die Microsoft-Cloud-Geräteverwaltung aufzunehmen.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Microsoft Hyper-V | Virtualisierung |
| Windows 11 Pro | Client-Betriebssystem |
| UEFI | Moderne Firmware-Architektur |
| Secure Boot | Absicherung des Startvorgangs |
| Virtual TPM 2.0 | Hardwaregestützte Sicherheitsfunktionen |
| VHDX | Virtuelle Festplatte |
| Dynamic Memory | Dynamische Arbeitsspeicherverwaltung |
| Hyper-V Default Switch | Netzwerk- und Internetanbindung |

## Physisches Hostsystem

| Komponente | Konfiguration |
|---|---|
| Betriebssystem | Windows 11 Pro |
| Prozessor | AMD Ryzen 7 5800X3D |
| CPU-Kerne | 8 Kerne / 16 Threads |
| Arbeitsspeicher | 32 GB DDR4 |
| Datenträger | NVMe SSD |
| Hardwarevirtualisierung | Aktiviert |
| Hypervisor | Microsoft Hyper-V |

## Virtuelle Testmaschine

| Komponente | Konfiguration |
|---|---|
| Gerätename | LAB-WIN11-01 |
| VM-Generation | Generation 2 |
| Betriebssystem | Windows 11 Pro |
| Virtuelle Prozessoren | 4 vCPU |
| Startarbeitsspeicher | 8192 MB |
| Minimaler Arbeitsspeicher | 4096 MB |
| Maximaler Arbeitsspeicher | 8192 MB |
| Dynamischer Arbeitsspeicher | Aktiviert |
| Arbeitsspeicherpuffer | 20 % |
| Virtuelle Festplatte | 127 GB VHDX |
| Festplattentyp | Dynamisch erweiterbar |
| Netzwerk | Hyper-V Default Switch |
| Secure Boot | Aktiviert |
| Virtuelles TPM | Aktiviert |
| Installationsmedium | Windows 11 ISO |

## Lab-Architektur

```mermaid
flowchart TD
    A["Physisches Hostsystem"]
    A --> B["Windows 11 Pro"]
    B --> C["Microsoft Hyper-V"]
    C --> D["LAB-WIN11-01"]
    D --> E["Windows 11 Pro Client"]
    D --> F["Virtuelles TPM 2.0"]
    D --> G["Secure Boot"]
    D --> H["127 GB VHDX"]
    D --> I["Default Switch"]
    I --> J["Microsoft Cloud"]
    J --> K["Microsoft Entra ID"]
    J --> L["Microsoft Intune"]
```

## Durchgeführte Implementierungen

### Hyper-V Installation

- Hardwarevirtualisierung überprüft
- Microsoft Hyper-V über die Windows-Features aktiviert
- Hostsystem neu gestartet
- Hyper-V-Manager eingerichtet
- Virtuelle Infrastruktur vorbereitet

### Erstellung der virtuellen Maschine

- Virtuelle Maschine der Generation 2 erstellt
- Virtuelle Prozessoren konfiguriert
- Dynamischen Arbeitsspeicher eingerichtet
- Virtuelle VHDX-Festplatte erstellt
- Netzwerkverbindung konfiguriert
- Secure Boot aktiviert
- Virtuelles TPM aktiviert
- Windows-Installationsmedium eingebunden

### Windows 11 Deployment

- Windows 11 Pro installiert
- Windows-Ersteinrichtung durchgeführt
- Einrichtung für Geschäfts- oder Schulkonten ausgewählt
- Anmeldung mit einem Microsoft-Entra-Testbenutzer durchgeführt
- Windows Hello for Business eingerichtet
- Cloudbasierte Geräteintegration vorbereitet und durchgeführt

## Sicherheitsfunktionen

### Secure Boot

Secure Boot schützt den Startvorgang des Betriebssystems durch die Überprüfung vertrauenswürdiger Boot-Komponenten.

### Virtual Trusted Platform Module (vTPM)

Das virtuelle TPM stellt der virtuellen Maschine hardwaregestützte Sicherheitsfunktionen bereit.

Relevante Einsatzbereiche:

- Windows Hello for Business
- BitLocker
- Schutz kryptografischer Schlüssel
- Geräteauthentifizierung

### Trennung von Host- und Testsystem

Das physische Hostsystem wird nicht direkt in Microsoft Intune registriert.

Sämtliche administrativen Tests und zukünftigen Richtlinienzuweisungen erfolgen auf der virtuellen Testmaschine.

## Troubleshooting

### Problem 01 – Anmeldung über den erweiterten Sitzungsmodus

#### Fehlerbild

Die Anmeldung mit einem Microsoft-Entra-Standardbenutzer über den erweiterten Hyper-V-Sitzungsmodus war aufgrund fehlender Anmelderechte nicht möglich.

#### Fehlerursache

Der erweiterte Hyper-V-Sitzungsmodus verwendet Remote-Desktop-Technologien. Der verwendete Standardbenutzer verfügte nicht über die erforderlichen Remote-Desktop-Anmelderechte.

#### Fehlerbehebung

- Erweiterten Sitzungsmodus deaktiviert
- Einfachen Hyper-V-Sitzungsmodus verwendet
- Anmeldung mit dem Standardbenutzer erfolgreich durchgeführt
- Keine unnötigen Administratorrechte vergeben

#### Erkenntnis

Fehlende Remote-Desktop-Anmelderechte müssen von allgemeinen Windows-Anmeldeproblemen unterschieden werden.

Das Least-Privilege-Prinzip wurde beibehalten.

### Problem 02 – Bildschirmauflösung

#### Fehlerbild

Die virtuelle Maschine wurde im einfachen Sitzungsmodus mit einer zu kleinen Bildschirmauflösung dargestellt.

#### Fehlerbehebung

- Windows-Anzeigeeinstellungen geöffnet
- Bildschirmauflösung angepasst
- Darstellung der virtuellen Testumgebung verbessert

## Erworbene Kenntnisse

- Installation und Administration von Microsoft Hyper-V
- Virtuelle Maschinen der Generation 2
- Virtuelle Prozessoren und Ressourcenverwaltung
- Dynamische Arbeitsspeicherverwaltung
- Virtuelle Festplatten im VHDX-Format
- Virtuelle Netzwerkverbindungen
- UEFI und Secure Boot
- Trusted Platform Module
- Windows 11 Deployment
- Windows-Ersteinrichtung (OOBE)
- Hyper-V-Sitzungsmodi
- Remote-Desktop-Anmelderechte
- Least-Privilege-Prinzip
- Strukturierte Fehleranalyse

## Ergebnis

Die virtuelle Windows-11-Testumgebung wurde erfolgreich aufgebaut und bildet die technische Grundlage für die weitere Administration mit Microsoft Entra ID und Microsoft Intune.

## Projektfortschritt

- [x] Hardwarevirtualisierung überprüft
- [x] Hyper-V installiert
- [x] Virtuelle Maschine erstellt
- [x] Virtuelle Ressourcen konfiguriert
- [x] Virtuelle Festplatte erstellt
- [x] Netzwerkverbindung eingerichtet
- [x] Secure Boot aktiviert
- [x] Virtuelles TPM aktiviert
- [x] Windows 11 Pro installiert
- [x] Windows-Ersteinrichtung abgeschlossen
- [x] Anmeldeproblem analysiert und umgangen
- [x] Bildschirmauflösung angepasst

## Geplante Erweiterungen

- Weitere virtuelle Windows-Clients
- Windows Server
- Active Directory Domain Services (AD DS)
- Domain Controller
- DNS-Infrastruktur
- Group Policy Objects (GPO)
- Microsoft Entra Hybrid Join
- Hybride Identitätsverwaltung

## Sicherheit und Datenschutz

Die virtuelle Testumgebung ist vollständig von produktiven Unternehmensumgebungen getrennt. Zugangsdaten, Wiederherstellungsschlüssel und vertrauliche Identifikatoren werden nicht veröffentlicht.

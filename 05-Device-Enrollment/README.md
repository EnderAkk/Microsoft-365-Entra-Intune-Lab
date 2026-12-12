
# 05 – Device Enrollment

## Projektinformationen

- Zeitraum: 11.12.2026 – 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Testgerät: LAB-WIN11-01
- Status: Erfolgreich umgesetzt

## Zielsetzung

Integration eines Windows-11-Endgeräts in eine cloudbasierte Microsoft-Infrastruktur mit zentraler Identitätsverwaltung und automatisierter Geräteverwaltung.

Der Schwerpunkt liegt auf Microsoft Entra Join, automatischer MDM-Registrierung, Geräteauthentifizierung und kennwortloser Anmeldung.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Microsoft Entra ID | Geräteidentität und Authentifizierung |
| Microsoft Intune | Zentrale Endgeräteverwaltung |
| Microsoft Intune Plan 1 | Lizenzierung der Geräteverwaltung |
| Microsoft Entra ID P2 | Erweiterte Identitätsverwaltung |
| Windows 11 Pro | Client-Betriebssystem |
| Windows Hello for Business | Kennwortlose Anmeldung |
| Microsoft Authenticator | Multi-Faktor-Authentifizierung |
| Virtual TPM 2.0 | Schutz kryptografischer Schlüssel |
| MDM | Mobile Device Management |

## Voraussetzungen

Vor der Geräteregistrierung wurden folgende Voraussetzungen geschaffen:

- Eigenständiger Microsoft-Tenant
- Verfügbare Microsoft-Intune-Lizenzen
- Lizenzierter Microsoft-Entra-Testbenutzer
- Konfigurierte Sicherheitsgruppen
- Berechtigung zum Microsoft Entra Join
- Konfigurierter MDM User Scope
- Virtuelle Windows-11-Pro-Testmaschine
- Aktive Internetverbindung
- Aktiviertes virtuelles TPM

## Microsoft Entra-Geräteeinstellungen

Die zentralen Geräteeinstellungen wurden im Microsoft Entra Admin Center überprüft und für die Testumgebung konfiguriert.

| Einstellung | Konfiguration |
|---|---|
| Benutzer dürfen Geräte mit Microsoft Entra verbinden | Alle |
| Maximale Anzahl von Geräten pro Benutzer | 50 |
| Globale Administratoren als lokale Administratoren | Ja |
| Registrierender Benutzer als lokaler Administrator | Keine |
| Microsoft Entra LAPS | Aktiviert |
| BitLocker-Wiederherstellung durch Benutzer | Erlaubt |
| Separate MFA-Anforderung beim Gerätebeitritt | Nicht aktiviert |

### Least-Privilege-Prinzip

Der registrierende Benutzer erhält keine automatischen lokalen Administratorrechte.

Dadurch wird eine klare Trennung zwischen administrativen Aufgaben und der täglichen Nutzung des Endgeräts geschaffen.

Anwendungen und Konfigurationen können später über Microsoft Intune im SYSTEM-Kontext bereitgestellt werden.

### Windows LAPS

Die mandantenweite Unterstützung für Windows Local Administrator Password Solution (LAPS) wurde aktiviert.

Die eigentliche Konfiguration der Kennwortverwaltung über eine Intune-Richtlinie ist Bestandteil einer späteren Implementierung.

### BitLocker

Die Einstellungen zur Wiederherstellung von BitLocker-Schlüsseln wurden überprüft.

Die zentrale Konfiguration und Überprüfung der Laufwerksverschlüsselung erfolgt in einem späteren Projektabschnitt.

### Sicherheitskonzept

Die Geräteeinstellungen dienen zunächst einer kontrollierten Lern- und Testumgebung.

Eine weiterführende Absicherung durch Conditional Access und zusätzliche Sicherheitsrichtlinien ist geplant.

## Automatische MDM-Registrierung

Die automatische Geräteregistrierung wurde für eine definierte Benutzergruppe eingerichtet.

| Einstellung | Konfiguration |
|---|---|
| MDM User Scope | Einige (Some) |
| Zugewiesene Sicherheitsgruppe | SG-Intune-Test-Users |
| MDM Discovery URL | Microsoft-Standardwert |
| MDM Terms of Use URL | Microsoft-Standardwert |
| MDM Compliance URL | Microsoft-Standardwert |
| WIP User Scope | Keine |

Durch die Einschränkung auf eine ausgewählte Benutzergruppe wird eine kontrollierte automatische Intune-Registrierung ermöglicht.

## Microsoft Entra Join

Die virtuelle Testmaschine wurde während der Windows-Ersteinrichtung (OOBE) mit Microsoft Entra ID verbunden.

### Durchgeführte Schritte

1. Windows 11 Pro installiert.
2. Windows-Ersteinrichtung gestartet.
3. Einrichtung für Geschäfts- oder Schulkonten ausgewählt.
4. Anmeldung mit einem lizenzierten Testbenutzer durchgeführt.
5. Authentifizierungsanforderungen bearbeitet.
6. Microsoft Entra Join durchgeführt.
7. Automatische MDM-Registrierung ausgelöst.
8. Windows Hello for Business eingerichtet.
9. Windows-Desktop erfolgreich erreicht.
10. Geräteintegration überprüft.

## Enrollment-Architektur

```mermaid
flowchart TD
    A["Windows 11 Pro - OOBE"]
    A --> B["Anmeldung mit Entra-Testbenutzer"]
    B --> C["Microsoft Entra Join"]
    C --> D["Geräteidentität in Entra ID"]
    C --> E["Automatische MDM-Registrierung"]
    F["Intune-Lizenz"] --> E
    G["MDM User Scope"] --> E
    E --> H["Microsoft Intune"]
    H --> I["Zentrale Geräteverwaltung"]
    D --> J["LAB-WIN11-01"]
    I --> J
```

## Vergleich der Geräteidentitäten

| Geräteidentität | Beschreibung | Typischer Einsatzbereich |
|---|---|---|
| Microsoft Entra Registered | Registrierung eines Geräts mit einem Organisationskonto | BYOD und private Endgeräte |
| Microsoft Entra Joined | Direkter Beitritt zu Microsoft Entra ID | Cloudbasierte Unternehmensgeräte |
| Microsoft Entra Hybrid Joined | Lokaler AD-Domänenbeitritt mit zusätzlicher Entra-Integration | Hybride Unternehmensinfrastruktur |
| Active Directory Domain Joined | Beitritt zu einer lokalen AD-Domäne | Klassische Unternehmensinfrastruktur |

Für LAB-WIN11-01 wurde bewusst Microsoft Entra Joined gewählt.

Eine zusätzliche lokale Active-Directory-Infrastruktur ist für eine spätere Erweiterung des IT-Labs vorgesehen.

## Windows Hello for Business

Windows Hello for Business wurde während der Windows-Ersteinrichtung eingerichtet.

Dabei wurden folgende technische Zusammenhänge behandelt:

- Gerätegebundene PIN
- Kennwortlose Authentifizierung
- Kryptografische Schlüsselpaare
- Schutz privater Schlüssel durch TPM
- Unterschied zwischen Benutzerkennwort und Windows-Hello-PIN
- Gerätebezogene Authentifizierung

Die Einrichtung wurde anschließend anhand des Gerätestatus überprüft.

## Troubleshooting

### Problem 01 – Falsche Gruppenzuweisung im MDM User Scope

#### Fehlerbild

Bei der Konfiguration der automatischen MDM-Registrierung wurde zunächst eine Gerätegruppe anstelle einer Benutzergruppe ausgewählt.

#### Fehlerursache

Der MDM User Scope bezieht sich auf Benutzer, die für die automatische MDM-Registrierung vorgesehen sind.

#### Fehlerbehebung

- Falsche Gerätegruppe entfernt
- SG-Intune-Test-Users ausgewählt
- Gruppenmitgliedschaft des Testbenutzers überprüft
- Konfiguration gespeichert

#### Erkenntnis

Microsoft Entra Join und Microsoft Intune Enrollment sind unterschiedliche Prozesse.

Ein erfolgreicher Entra Join bedeutet nicht automatisch, dass ein Gerät auch durch Intune verwaltet wird.

### Problem 02 – Authentifizierungsfehler während der Ersteinrichtung

#### Fehlerbild

Während der Anmeldung und Kontosicherheitsregistrierung wurde eine BadRequest-Fehlermeldung angezeigt.

#### Fehlerbehebung

- Authentifizierung erneut durchgeführt
- Einrichtung erfolgreich fortgesetzt
- Keine Sicherheitsfunktionen zur Fehlerumgehung deaktiviert

#### Erkenntnis

Authentifizierungsfehler während der Ersteinrichtung müssen von Lizenzierungs-, Berechtigungs- und Registrierungsproblemen unterschieden werden.

Die genaue technische Ursache des temporären Fehlers konnte nicht abschließend festgestellt werden.

## Überprüfung der Geräteregistrierung

Die erfolgreiche Geräteintegration wurde anhand mehrerer Verwaltungsebenen überprüft.

| Prüfebene | Ergebnis |
|---|---|
| Windows-Client | Erfolgreich eingerichtet |
| Microsoft Entra Join | Erfolgreich |
| Geräteauthentifizierung | Erfolgreich |
| Windows Hello for Business | Eingerichtet |
| Microsoft Entra Admin Center | Gerät vorhanden |
| Microsoft Intune Admin Center | Gerät vorhanden |
| Dynamische Windows-Gerätegruppe | Mitgliedschaft überprüft |
| Statische Pilotgerätegruppe | Gerät zugewiesen |

Die detaillierte technische Analyse mit dsregcmd wird im separaten Abschnitt Device Troubleshooting dokumentiert.

## Erworbene Kenntnisse

- Microsoft Entra-Geräteeinstellungen
- Microsoft Entra Join
- Microsoft Entra Registered
- Microsoft Entra Hybrid Join
- Mobile Device Management (MDM)
- Mobile Application Management (MAM)
- Automatische MDM-Registrierung
- MDM User Scope
- Benutzer- und Geräteberechtigungen
- Windows-Ersteinrichtung (OOBE)
- Windows Hello for Business
- Grundlagen von Windows LAPS
- Grundlagen von BitLocker
- Least-Privilege-Prinzip
- Geräteauthentifizierung
- Enrollment-Troubleshooting

## Ergebnis

Die virtuelle Testmaschine LAB-WIN11-01 wurde erfolgreich in Microsoft Entra ID und Microsoft Intune integriert.

Damit wurde die Grundlage für die zentrale Bereitstellung von Anwendungen, Konfigurationsprofilen und Sicherheitsrichtlinien geschaffen.

## Projektfortschritt

- [x] Enrollment-Voraussetzungen überprüft
- [x] Microsoft Entra-Geräteeinstellungen konfiguriert
- [x] Lokale Administratorrechte eingeschränkt
- [x] Mandantenweite LAPS-Unterstützung aktiviert
- [x] MDM User Scope konfiguriert
- [x] Fehlerhafte Gruppenzuweisung korrigiert
- [x] Windows-Ersteinrichtung durchgeführt
- [x] Microsoft Entra Join abgeschlossen
- [x] Windows Hello for Business eingerichtet
- [x] Automatische Intune-Registrierung überprüft
- [x] Dynamische Gerätezuordnung überprüft
- [x] Statische Pilotgerätegruppe zugewiesen
- [ ] Windows-LAPS-Richtlinie implementieren
- [ ] BitLocker-Richtlinie implementieren
- [ ] Conditional Access implementieren
- [ ] Microsoft Entra Hybrid Join implementieren
- [ ] Windows Autopilot implementieren

## Sicherheit und Datenschutz

Alle Implementierungen erfolgen innerhalb einer privaten Testumgebung.

Benutzerkennwörter, PINs, Tenant-IDs, Geräte-IDs, Zertifikatdetails, Authentifizierungstoken und Wiederherstellungsschlüssel werden nicht veröffentlicht.

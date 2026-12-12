# 02 – Identity Management

## Projektinformationen

- Zeitraum: 09.12.2026 – 12.12.2026
- Umgebung: Privates Microsoft IT-Lab
- Status: Grundlagen erfolgreich umgesetzt

## Zielsetzung

Aufbau und Administration einer zentralen
Identitätsverwaltung mit Microsoft Entra ID.

Der Schwerpunkt liegt auf der Benutzerverwaltung,
Lizenzierung, Authentifizierung und dem
praxisorientierten Mitarbeiter-Onboarding.

## Verwendete Technologien

| Technologie | Verwendungszweck |
|---|---|
| Microsoft Entra ID | Zentrale Identitätsverwaltung |
| Microsoft Entra ID P2 | Erweiterte Identitätsfunktionen |
| Microsoft 365 Admin Center | Lizenzverwaltung |
| Microsoft Intune Plan 1 | Lizenzierung der Geräteverwaltung |
| Microsoft Authenticator | Multi-Faktor-Authentifizierung |

## Durchgeführte Implementierungen

### Benutzerverwaltung

Zwei fiktive Mitarbeiter wurden innerhalb der
Testorganisation angelegt und konfiguriert.

| Attribut | Benutzer 1 | Benutzer 2 |
|---|---|---|
| Name | Max Mustermann | Anna Weber |
| Position | IT Support | IT System Administrator |
| Abteilung | IT | IT |
| Mitarbeitertyp | Employee | Employee |
| Mitarbeiter-ID | 10001 | 10002 |
| Büro | Nürnberg | Nürnberg |
| Nutzungsstandort | Deutschland | Deutschland |
| Benutzertyp | Member | Member |

### Lizenzverwaltung

Den Testbenutzern wurden folgende Lizenzen zugewiesen:

- Microsoft Intune Plan 1
- Microsoft Entra ID P2

Die Lizenzzuweisung erfolgte über das
Microsoft 365 Admin Center.

Anschließend wurde der Lizenzstatus überprüft.

### Benutzerattribute

Folgende Benutzerattribute wurden konfiguriert
und hinsichtlich ihrer Bedeutung untersucht:

- User Principal Name (UPN)
- Display Name
- Job Title
- Department
- Employee ID
- Employee Type
- Employee Hire Date
- Office Location
- Usage Location
- Country / Region

### Authentifizierung und Berechtigungen

- Initiale Kennwortvergabe
- Kennwortzurücksetzung
- Kennwortänderung bei der ersten Anmeldung
- Grundlagen der Multi-Faktor-Authentifizierung
- Unterscheidung zwischen Standardbenutzern
  und administrativen Konten
- Grundlagen des Least-Privilege-Prinzips

## Praktische Übung – Mitarbeiter-Onboarding

### Aufgabenstellung

Eigenständiges Onboarding einer neuen fiktiven
Mitarbeiterin innerhalb der Testorganisation.

Die Umsetzung erfolgte anhand einer technischen
Aufgabenbeschreibung ohne vorgegebene Klickanleitung.

### Durchgeführte Arbeiten

- Benutzerkonto für Anna Weber erstellt
- Benutzerattribute konfiguriert
- Nutzungsstandort festgelegt
- Microsoft-Lizenzen zugewiesen
- Statische Benutzergruppe zugewiesen
- Dynamische Gruppenmitgliedschaft überprüft
- Administrative Rollen überprüft

### Fehleranalyse und Korrektur

Bei der abschließenden Qualitätskontrolle wurden
zwei Abweichungen festgestellt.

| Abweichung | Korrektur |
|---|---|
| Bürostandort nicht hinterlegt | Bürostandort ergänzt |
| Falsche statische Sicherheitsgruppe | Korrekte Benutzergruppe zugewiesen |

Die Abweichungen wurden erfolgreich korrigiert
und die Konfiguration erneut überprüft.

Der tatsächliche Erstlogin von Anna Weber
steht noch als separater Funktionstest aus.

## Erworbene Kenntnisse

- Benutzerverwaltung in Microsoft Entra ID
- Bedeutung und Verwendung von Benutzerattributen
- Direkte Lizenzzuweisung
- Identitäts- und Berechtigungsverwaltung
- Grundlagen der Multi-Faktor-Authentifizierung
- Least Privilege
- Strukturiertes Mitarbeiter-Onboarding
- Qualitätskontrolle und Fehlerkorrektur

## Ergebnis

Die Benutzer- und Lizenzverwaltung wurde
erfolgreich eingerichtet.

Die Testbenutzer stehen für weitere Übungen
in Microsoft Intune und Microsoft Entra ID
zur Verfügung.

## Projektfortschritt

- [x] Testbenutzer erstellt
- [x] Benutzerattribute konfiguriert
- [x] Lizenzen zugewiesen
- [x] Benutzergruppen zugewiesen
- [x] Mitarbeiter-Onboarding durchgeführt
- [x] Konfigurationsfehler korrigiert
- [x] Administrative Rollen überprüft
- [ ] Erstlogin von Anna Weber testen

## Sicherheit und Datenschutz

Alle verwendeten Mitarbeiteridentitäten sind fiktiv.
Kennwörter, vollständige Anmeldenamen und interne
Identifikationsnummern des Tenants werden nicht
veröffentlicht.

# Funktionstests und technische Validierung

## Zielsetzung

Nach der Installation und Konfiguration von PacketFence wurden gezielte Funktionstests innerhalb der isolierten virtuellen Testumgebung durchgeführt.

Ziel war es, die implementierte Netzwerkzugriffskontrolle anhand unterschiedlicher Benutzergruppen und Zugriffsszenarien zu überprüfen.

Die Tests konzentrierten sich insbesondere auf:

- Automatische IP-Adressvergabe
- Einbindung von Clients in die Windows-Domäne
- Weiterleitung zum Captive Portal
- Benutzerauthentifizierung
- Rollenbasierte Zuordnung
- Geräteregistrierung
- Zentrale Geräteverwaltung
- Dynamische VLAN-Zuweisung

## 1. Testmethodik

Für die technische Validierung wurden unterschiedliche Benutzer- und Geräteszenarien innerhalb der virtuellen Testumgebung nachgebildet.

Die beobachteten Ergebnisse wurden mit dem zuvor definierten Sicherheits- und Zugriffskonzept verglichen.

Die nachfolgenden Testfallnummern dienen der nachträglichen strukturierten Darstellung der ursprünglich dokumentierten Funktionstests.

## 2. Testfallübersicht

| Testfall | Prüfszenario | Ergebnis |
|---|---|---|
| TC-01 | IP-Adressvergabe im internen Netzwerk | Bestanden |
| TC-02 | Einbindung in die Windows-Domäne | Bestanden |
| TC-03 | Interner Netzwerkzugang ohne Captive Portal | Bestanden |
| TC-04 | Captive-Portal-Weiterleitung | Bestanden |
| TC-05 | Authentifizierung der Testkonten | Bestanden |
| TC-06 | Rollenbasierte Zuordnung | Bestanden |
| TC-07 | Registrierung und Aktivierung der Geräte | Bestanden |
| TC-08 | Zentrale Geräteübersicht | Bestanden |
| TC-09 | Automatische VLAN-Umschaltung | Nicht abschließend getestet |
| TC-10 | Zugriff auf produktive interne Ressourcen | Nicht abschließend getestet |

## 3. Testszenario: Firmeneigene Endgeräte

### Ausgangssituation

Ein virtueller Testclient simulierte ein firmeneigenes Endgerät eines Mitarbeitenden innerhalb des internen Netzwerks.

### Erwartetes Verhalten

- Verbindung mit VLAN 10
- IP-Adressvergabe aus dem definierten Adressbereich
- Keine Weiterleitung zum Captive Portal
- Erfolgreiche Einbindung in die Windows-Domäne

### Tatsächliches Ergebnis

| Prüfkriterium | Ergebnis |
|---|---|
| IP-Adressvergabe | Erfolgreich |
| Einbindung in die Domäne | Erfolgreich |
| Keine Captive-Portal-Weiterleitung | Bestätigt |
| Zugriff auf produktive Ressourcen | Nicht abschließend geprüft |

Das Verhalten des Testclients entsprach innerhalb der verfügbaren Testumgebung der vorgesehenen Konfiguration.

## 4. Testszenario: Private Mitarbeitergeräte (BYOD)

BYOD steht für Bring Your Own Device und bezeichnet die Nutzung privater Endgeräte.

### Erwartetes Verhalten

- Initiale Verbindung mit VLAN 20
- Weiterleitung zum Captive Portal
- Authentifizierung mit einem Testkonto
- Zuordnung der Mitarbeiterrolle
- Registrierung des Endgeräts
- Vorgesehene Umschaltung in das interne VLAN

### Tatsächliches Ergebnis

| Prüfkriterium | Ergebnis |
|---|---|
| Captive-Portal-Weiterleitung | Erfolgreich |
| Benutzerauthentifizierung | Erfolgreich |
| Rollenzuweisung | Erfolgreich |
| Geräteregistrierung | Erfolgreich |
| Automatische VLAN-Umschaltung | Nicht abschließend getestet |

## 5. Testszenario: Teilnehmende

### Erwartetes Verhalten

- Initiale Verbindung mit VLAN 20
- Authentifizierung über das Captive Portal
- Zuweisung der Teilnehmerrolle
- Registrierung des Endgeräts
- Vorgesehener Zugriff auf Schulungsressourcen über VLAN 10

### Tatsächliches Ergebnis

| Prüfkriterium | Ergebnis |
|---|---|
| Captive-Portal-Weiterleitung | Erfolgreich |
| Benutzerauthentifizierung | Erfolgreich |
| Rollenzuweisung | Erfolgreich |
| Geräteregistrierung | Erfolgreich |
| Automatische VLAN-Umschaltung | Nicht abschließend getestet |
| Zugriff auf produktive Schulungsressourcen | Nicht abschließend getestet |

## 6. Testszenario: Gäste

### Erwartetes Verhalten

- Initiale Verbindung mit VLAN 20
- Authentifizierung über das Captive Portal
- Zuweisung der Gastrolle
- Registrierung des Endgeräts
- Vorgesehene Umschaltung in VLAN 30
- Ausschließlicher Internetzugang

### Tatsächliches Ergebnis

| Prüfkriterium | Ergebnis |
|---|---|
| Captive-Portal-Weiterleitung | Erfolgreich |
| Benutzerauthentifizierung | Erfolgreich |
| Zuweisung der Gastrolle | Erfolgreich |
| Geräteregistrierung | Erfolgreich |
| Automatische VLAN-Umschaltung | Nicht abschließend getestet |
| Ausschließlicher Internetzugang im Ziel-VLAN | Nicht abschließend validiert |

## 7. Validierung der zentralen Geräteverwaltung

Nach erfolgreicher Authentifizierung wurden die registrierten Geräte über die PacketFence-Administrationsoberfläche überprüft.

Dabei wurden insbesondere folgende Informationen kontrolliert:

- Gerätestatus
- Zugeordneter Benutzername
- Zugewiesene Benutzerrolle
- IP-Adresse
- Registrierungsstatus

Die angemeldeten Testgeräte wurden als aktiv angezeigt und den entsprechenden Benutzern und Rollen zugeordnet.

Dadurch konnte die grundlegende Funktion der zentralen Geräteverwaltung erfolgreich bestätigt werden.

## 8. Übersicht der Testergebnisse

```mermaid
flowchart TD
    A["Technische Funktionstests"] --> B["Interner Netzwerkzugang"]
    A --> C["Captive Portal"]
    A --> D["Rollenbasierte Zugriffskontrolle"]
    A --> E["Zentrale Geraeteverwaltung"]
    A --> F["Dynamische VLAN-Umschaltung"]
    A --> G["Produktive Netzwerkressourcen"]

    B --> H["Bestanden"]
    C --> I["Bestanden"]
    D --> J["Rollenzuweisung bestaetigt"]
    E --> K["Bestanden"]
    F --> L["Nicht abschliessend getestet"]
    G --> M["Nicht abschliessend getestet"]

    classDef success fill:#2e7d32,color:#fff
    classDef pending fill:#ef6c00,color:#fff

    class H,I,J,K success
    class L,M pending
```

## 9. Einschränkungen der Validierung

Die automatische VLAN-Umschaltung wurde innerhalb von PacketFence technisch vorbereitet, konnte jedoch aufgrund infrastruktureller und sicherheitsrelevanter Einschränkungen nicht abschließend getestet werden.

Darüber hinaus standen innerhalb der isolierten Testumgebung keine produktiven Server, Daten oder Netzwerkfreigaben zur Verfügung.

Eine vollständige Überprüfung der rollenabhängigen Zugriffsrechte auf produktive Ressourcen war deshalb nicht möglich.

Die erfolgreiche Authentifizierung und Rollenzuweisung allein stellen noch keinen vollständigen Nachweis der tatsächlichen Netzwerkisolation dar.

## 10. Erforderliche weiterführende Tests

Vor einer möglichen produktiven Einführung wären zusätzliche Prüfungen erforderlich:

- Vollständige Validierung der dynamischen VLAN-Umschaltung
- Überprüfung der IP-Adressvergabe nach einem VLAN-Wechsel
- Überprüfung der rollenabhängigen Netzwerkberechtigungen
- Validierung der Isolation des Gästenetzwerks
- Überprüfung des Zugriffs auf freigegebene interne Ressourcen
- Tests unter realen Betriebsbedingungen

Diese Prüfungen stellen weiterführende Maßnahmen dar und wurden im Rahmen des ursprünglichen Abschlussprojekts nicht abschließend durchgeführt.

## 11. Bewertung der Testergebnisse

Die grundlegenden Funktionen der Netzwerkzugriffskontrolle konnten innerhalb der virtuellen Testumgebung erfolgreich validiert werden.

Insbesondere die Authentifizierung über das Captive Portal, die Zuordnung der Benutzerrollen und die zentrale Verwaltung registrierter Geräte funktionierten wie vorgesehen.

Die verbleibenden Einschränkungen wurden transparent dokumentiert und im abschließenden Soll-Ist-Vergleich berücksichtigt.

Eine vollständige Freigabe für den produktiven Einsatz lässt sich aus den durchgeführten Tests nicht ableiten.

## Angewandte Kompetenzen

- Technische Funktionstests
- Strukturierte Testfallbeschreibung
- Soll-Ist-Vergleich
- Qualitätssicherung
- Netzwerkdiagnose
- Überprüfung von Authentifizierungsprozessen
- Validierung der Benutzer- und Rollenverwaltung
- Analyse technischer Einschränkungen
- Bewertung der Produktivreife

---

## Originalscreenshots der Funktionstests

### Captive Portal – Anmeldung

![Captive Portal Login](../assets/captive-portal-login.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Anmeldeoberfläche des PacketFence Captive Portals zur Benutzerauthentifizierung.*

### Captive Portal – Erfolgreiche Authentifizierung

![Captive Portal Success](../assets/captive-portal-success.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Erfolgreiche Benutzerauthentifizierung und rollenbasierte Zuordnung innerhalb der Testumgebung.*

Die erfolgreiche Authentifizierung und Rollenzuordnung wurden überprüft. Die automatische VLAN-Umschaltung und die vollständige Durchsetzung der vorgesehenen Netzwerkberechtigungen wurden hingegen nicht abschließend validiert.

[Zurück zur Projektübersicht](../README.md)

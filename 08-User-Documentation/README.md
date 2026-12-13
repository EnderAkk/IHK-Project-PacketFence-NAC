# Anwenderdokumentation – PacketFence

## Einleitung

Diese Anwenderdokumentation beschreibt die grundlegende Administration der im Rahmen meines IHK-Abschlussprojekts implementierten Netzwerkzugriffskontrolle mit PacketFence.

Sie richtet sich an IT-Administratoren und technische Fachkräfte, die für die Verwaltung von Netzwerkzugriffen, Benutzern, Endgeräten und Benutzerrollen verantwortlich sind.

Die Anleitung basiert auf der im April 2025 eingesetzten Testumgebung.

## 1. Zugriff auf die Administrationsoberfläche

Die Administration von PacketFence erfolgt über eine webbasierte Benutzeroberfläche.

### Anmeldung

1. Einen Webbrowser öffnen.
2. Die HTTPS-Adresse des PacketFence-Servers aufrufen.
3. Das vorgesehene Administratorkonto verwenden.
4. Mit den autorisierten Zugangsdaten anmelden.
5. Das Dashboard öffnen.

Beispiel für die Adressstruktur:

`https://<packetfence-server>:1443`

### Sicherheitshinweise

- Standardkennwörter nach der Ersteinrichtung ändern.
- Ausschließlich autorisierte Administratorkonten verwenden.
- Zugangsdaten nicht unverschlüsselt dokumentieren.
- TLS-Zertifikate und deren Vertrauenswürdigkeit überprüfen.
- Administrative Zugriffe auf berechtigte Personen beschränken.

Die ursprüngliche interne Serveradresse und die Zugangsdaten wurden für diese öffentliche Dokumentation entfernt.

## 2. Dashboard

Nach erfolgreicher Anmeldung steht die zentrale Administrationsoberfläche zur Verfügung.

Über diese können unter anderem folgende Bereiche verwaltet werden:

| Bereich | Funktion |
|---|---|
| Nodes | Verwaltung registrierter Endgeräte |
| Users | Benutzerverwaltung |
| Roles | Verwaltung von Benutzerrollen |
| Configuration | Konfiguration der NAC-Lösung |

## 3. Geräteverwaltung (Nodes)

Der Bereich Nodes ermöglicht die zentrale Verwaltung und Überwachung registrierter Endgeräte.

### Verfügbare Geräteinformationen

| Information | Beschreibung |
|---|---|
| Status | Zustand des Endgeräts |
| IP Address | Zugewiesene IP-Adresse |
| MAC Address | Hardwareadresse des Netzwerkadapters |
| Role | Zugewiesene Benutzerrolle |
| Owner | Zugeordnetes Benutzerkonto |

### Geräte überprüfen

1. Den Menüpunkt Nodes öffnen.
2. Das betreffende Endgerät suchen.
3. Die Geräteinformationen überprüfen.
4. Die zugewiesene Rolle kontrollieren.
5. Bei Bedarf die Gerätekonfiguration bearbeiten.

Nicht mehr benötigte Geräte können nach entsprechender Prüfung aus der Geräteverwaltung entfernt werden.

## 4. Benutzerverwaltung (Users)

Über die Benutzerverwaltung können Benutzerkonten erstellt, bearbeitet und gelöscht werden.

### 4.1 Benutzerübersicht

Die Benutzerübersicht ermöglicht die Suche und Filterung vorhandener Benutzerkonten anhand unterschiedlicher Attribute.

Dazu gehören beispielsweise:

- Benutzername
- Name
- E-Mail-Adresse
- Zugewiesene Rolle

### 4.2 Neuen Benutzer erstellen

1. Den Menüpunkt Users öffnen.
2. Create auswählen.
3. Die erforderlichen Benutzerinformationen eingeben.
4. Das vorgesehene Access Level auswählen.
5. Die entsprechende Benutzerrolle zuweisen.
6. Die Konfiguration speichern.

### Benutzerattribute

| Feld | Beschreibung |
|---|---|
| Username (PID) | Eindeutiger Benutzername |
| Password | Kennwort für die Anmeldung |
| E-Mail | Kontaktadresse |
| Login remaining | Anzahl verbleibender Anmeldungen |
| Access Level | Zugriffsberechtigung innerhalb der Anwendung |
| Role | Zugewiesene Netzwerkrolle |

Access Level und Role sind getrennt zu betrachten. Administrative Anwendungsberechtigungen und Netzwerkrollen erfüllen unterschiedliche Aufgaben.

### 4.3 Benutzerrollen

Innerhalb des Abschlussprojekts wurden folgende Netzwerkrollen verwendet:

| Rolle | Benutzergruppe | Vorgesehenes Zugriffskonzept |
|---|---|---|
| ma | Mitarbeitende | Interne Ressourcen |
| ta | Teilnehmende | Schulungsressourcen |
| guest | Gäste | Internetzugang |

Die Tabelle beschreibt das geplante Zugriffskonzept. Die tatsächliche Durchsetzung sämtlicher Netzwerkberechtigungen wurde nicht abschließend validiert.

### 4.4 Benutzer löschen

1. Die Benutzerübersicht öffnen.
2. Das betreffende Benutzerkonto auswählen.
3. Die Identität und Notwendigkeit der Löschung überprüfen.
4. Delete auswählen.
5. Den Löschvorgang bestätigen.

Vor einer Löschung sind mögliche Auswirkungen auf zugehörige Geräteregistrierungen zu berücksichtigen.

## 5. Rollenverwaltung (Roles)

Die Rollenverwaltung dient der zentralen Definition unterschiedlicher Benutzer- und Gerätegruppen.

### 5.1 Rollenübersicht

Die Rollenübersicht enthält unter anderem folgende Informationen:

- Rollenname
- Beschreibung
- Maximale Anzahl zugeordneter Geräte

Bestehende Rollen können verwaltet, kopiert oder gelöscht werden.

### 5.2 Neue Rolle erstellen

1. Die Rollenverwaltung öffnen.
2. New Role auswählen.
3. Einen eindeutigen Rollennamen vergeben.
4. Eine aussagekräftige Beschreibung hinzufügen.
5. Bei Bedarf eine übergeordnete Rolle auswählen.
6. Die Konfiguration mit Save speichern.

### 5.3 Bestehende Rollen verwalten

| Funktion | Beschreibung |
|---|---|
| Bearbeiten | Vorhandene Rollenkonfiguration anpassen |
| Clone | Bestehende Rolle als Vorlage kopieren |
| Delete | Nicht mehr benötigte Rolle entfernen |

Vor Änderungen oder Löschungen sind bestehende Benutzer- und Gerätezuordnungen zu überprüfen.

## 6. Administrativer Arbeitsablauf

```mermaid
flowchart TD
    A["Administrator meldet sich an"] --> B["PacketFence Dashboard"]

    B --> C["Nodes"]
    B --> D["Users"]
    B --> E["Roles"]

    C --> F["Geraete verwalten"]
    D --> G["Benutzer verwalten"]
    E --> H["Rollen verwalten"]

    F --> I["Zuordnungen kontrollieren"]
    G --> I
    H --> I

    I --> J["Konfiguration ueberpruefen"]

    classDef admin fill:#1565c0,color:#fff
    classDef management fill:#6a1b9a,color:#fff
    classDef validation fill:#2e7d32,color:#fff

    class A,B admin
    class C,D,E management
    class I,J validation
```

## 7. Hinweise zum Projektumfang

Diese Anwenderdokumentation beschreibt die grundlegenden administrativen Funktionen der im Abschlussprojekt verwendeten PacketFence-Umgebung.

Die automatische VLAN-Umschaltung wurde vorbereitet, jedoch nicht abschließend getestet.

Die Anleitung stellt daher keine vollständige Betriebsdokumentation für eine produktive NAC-Infrastruktur dar.

## Weiterführende Dokumentation

- [PacketFence-Implementierung](../04-PacketFence-Implementation/README.md)
- [Funktionstests und Validierung](../05-Testing-and-Validation/README.md)
- [Troubleshooting](../06-Troubleshooting/README.md)
- [Offizielle PacketFence-Dokumentation](https://www.packetfence.org/documentation/)

---

**Autor:** Ender Akkaya

**Grundlage:** Anwenderdokumentation des IHK-Abschlussprojekts 2025

## Originalscreenshots der Administrationsoberfläche

### Zentrale Rollenverwaltung

![PacketFence Role Management](../assets/role-management.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Zentrale Verwaltung der Benutzerrollen innerhalb der PacketFence-Administrationsoberfläche.*

Die Rollenverwaltung ermöglicht es IT-Administratoren, unterschiedliche Netzwerkrollen zentral zu erstellen, zu bearbeiten und zu verwalten.

[Zurück zur Projektübersicht](../README.md)

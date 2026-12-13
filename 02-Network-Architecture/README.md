# Netzwerkarchitektur und Sicherheitskonzept

## Architekturübersicht

Für die Implementierung der Netzwerkzugriffskontrolle wurde eine isolierte virtuelle Testumgebung auf Basis von Microsoft Hyper-V und System Center Virtual Machine Manager (SCVMM) aufgebaut.

Die Umgebung diente der Simulation unterschiedlicher Benutzergruppen, Endgeräte und Netzwerkzugriffsszenarien, ohne produktive Systeme zu beeinträchtigen.

## Infrastrukturkomponenten

| Komponente | Funktion |
|---|---|
| Microsoft Hyper-V | Virtualisierungsplattform |
| Microsoft SCVMM | Zentrale Verwaltung virtueller Maschinen |
| PacketFence | Zentrale Netzwerkzugriffskontrolle |
| Debian Linux | Betriebssystembasis des NAC-Servers |
| Windows Server 2022 | Windows-Server-Infrastruktur |
| Active Directory | Domänenverwaltung |
| Virtuelle Clients | Simulation unterschiedlicher Zugriffsszenarien |
| DHCP | Dynamische IP-Adressvergabe |
| DNS | Namensauflösung |

## Logische Netzwerkarchitektur

```mermaid
flowchart TD
    A["Microsoft Hyper-V / SCVMM"] --> B["Isolierte virtuelle Testumgebung"]

    B --> C["Windows Server 2022"]
    B --> D["PacketFence NAC Server"]
    B --> E["Virtuelle Testclients"]

    C --> F["Active Directory / DNS"]

    D --> G["Management"]
    D --> H["VLAN 10 - Intern"]
    D --> I["VLAN 20 - Quarantaene"]
    D --> J["VLAN 30 - Gaeste"]

    D --> K["Captive Portal"]
    D --> L["DHCP"]
    D --> M["Benutzer- und Rollenverwaltung"]

    E --> I
    I --> K
    K -.->|"Geplante VLAN-Umschaltung"| H
    K -.->|"Geplante VLAN-Umschaltung"| J

    classDef server fill:#1565c0,color:#fff,stroke:#0d47a1
    classDef nac fill:#6a1b9a,color:#fff,stroke:#4a148c
    classDef internal fill:#2e7d32,color:#fff,stroke:#1b5e20
    classDef quarantine fill:#ef6c00,color:#fff,stroke:#e65100
    classDef guest fill:#0277bd,color:#fff,stroke:#01579b

    class A,B,C,F server
    class D,K,L,M nac
    class H internal
    class I quarantine
    class J guest
```

Die gestrichelten Verbindungen stellen die vorbereitete, jedoch nicht abschließend getestete automatische VLAN-Umschaltung dar.

## VLAN-Segmentierung

Die Netzwerkarchitektur basiert auf drei logischen Netzwerksegmenten.

| VLAN | Bezeichnung | Vorgesehene Funktion |
|---|---|---|
| VLAN 10 | Internal Network | Zugriff auf interne Ressourcen |
| VLAN 20 | Quarantine Network | Registrierung und Authentifizierung unbekannter Geräte |
| VLAN 30 | Guest Network | Ausschließlicher Internetzugang für Gäste |

### VLAN 10 – Internes Netzwerk

Dieses Netzwerksegment ist für berechtigte interne Benutzer vorgesehen.

Der Zugriff auf interne Ressourcen richtet sich nach dem jeweiligen Benutzertyp und den vorhandenen Berechtigungen.

### VLAN 20 – Quarantänenetzwerk

Nicht authentifizierte Geräte werden zunächst dem Quarantänenetzwerk zugeordnet.

Das Sicherheitskonzept sieht ausschließlich den Zugriff auf das Captive Portal zur Authentifizierung vor.

### VLAN 30 – Gästenetzwerk

Das Gästenetzwerk ist für externe Benutzer vorgesehen.

Gäste sollen ausschließlich Internetzugang erhalten, ohne auf interne Ressourcen zugreifen zu können.

## Netzwerkschnittstellen des PacketFence-Servers

Der PacketFence-Server wurde mit vier virtuellen Netzwerkschnittstellen ausgestattet.

| Schnittstelle | Funktion |
|---|---|
| Management | Administration des NAC-Servers |
| Internal | Anbindung des internen Netzwerks |
| Quarantine | Registrierung und Authentifizierung |
| Guest | Anbindung des Gästenetzwerks |

Durch die getrennten Netzwerkschnittstellen konnten die verschiedenen Netzwerkbereiche logisch abgebildet und zentral verwaltet werden.

## DHCP-Konzept

Für die dynamische IP-Adressvergabe wurde der integrierte DHCP-Dienst von PacketFence verwendet.

Die VLANs erhielten individuell konfigurierte IP-Adressbereiche.

Die ursprünglichen IP-Adressen und internen Netzwerkparameter werden in dieser öffentlichen Dokumentation nicht veröffentlicht.

## Rollenbasierte Zugriffskontrolle

| Benutzergruppe | Vorgesehenes Zielnetzwerk | Zugriffskonzept |
|---|---|---|
| Mitarbeitende mit Firmengeräten | VLAN 10 | Interne Ressourcen |
| Mitarbeitende mit privaten Geräten | VLAN 10 | Eingeschränkter interner Zugriff |
| Teilnehmende | VLAN 10 | Schulungsressourcen |
| Gäste | VLAN 30 | Internetzugang |
| Nicht authentifizierte Geräte | VLAN 20 | Captive Portal |

## Authentifizierungsprozess – Soll-Konzept

```mermaid
flowchart TD
    A["Endgeraet verbindet sich"] --> B{"Authentifiziert?"}

    B -->|Nein| C["VLAN 20 - Quarantaene"]
    C --> D["Captive Portal"]
    D --> E{"Anmeldung erfolgreich?"}

    E -->|Nein| C
    E -->|Ja| F["Benutzerrolle ermitteln"]
    B -->|Ja| F

    F --> G{"Zugewiesene Rolle"}
    G -->|Mitarbeitende / Teilnehmende| H["VLAN 10 - Intern"]
    G -->|Gast| I["VLAN 30 - Gaeste"]

    classDef internal fill:#2e7d32,color:#fff
    classDef quarantine fill:#ef6c00,color:#fff
    classDef guest fill:#0277bd,color:#fff

    class H internal
    class C quarantine
    class I guest
```

Dieses Diagramm stellt den vorgesehenen Authentifizierungs- und VLAN-Zuweisungsprozess dar.

## Technischer Umsetzungsstand

| Funktion | Ergebnis |
|---|---|
| Virtuelle Testumgebung | Implementiert |
| PacketFence-Server | Installiert und konfiguriert |
| VLAN-Struktur | Konfiguriert |
| Netzwerkschnittstellen | Konfiguriert |
| DHCP | Konfiguriert |
| Captive Portal | Erfolgreich getestet |
| Benutzerrollen | Erfolgreich zugewiesen |
| Geräteerkennung | Erfolgreich getestet |
| Automatische VLAN-Umschaltung | Vorbereitet, nicht abschließend getestet |
| Produktiver Einsatz | Nicht durchgeführt |

## Erweiterungsmöglichkeiten

Für eine spätere produktive Implementierung wurden folgende Erweiterungsmöglichkeiten berücksichtigt:

- Abschließende Validierung der dynamischen VLAN-Umschaltung
- Erweiterung um zusätzliche Benutzerrollen
- Integration weiterer VLANs
- Ergänzung von Firewall-Regeln
- Einsatz von Access Control Lists (ACLs)
- Gezielte Freigabe einzelner Netzwerkdienste

Diese Erweiterungen stellen mögliche zukünftige Maßnahmen dar und waren nicht Bestandteil der vollständig getesteten Implementierung.

## Angewandte Kompetenzen

- Netzwerkarchitektur
- VLAN-Segmentierung
- Netzwerkvirtualisierung
- Microsoft Hyper-V und SCVMM
- Network Access Control
- DHCP-Konfiguration
- Rollenbasierte Zugriffskontrolle
- Sicherheitskonzeption
- Analyse infrastruktureller Abhängigkeiten

---

[Zurück zur Projektübersicht](../README.md)

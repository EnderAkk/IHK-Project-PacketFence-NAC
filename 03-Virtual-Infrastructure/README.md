# Virtuelle Infrastruktur und Testumgebung

## Zielsetzung

Für die technische Umsetzung der Netzwerkzugriffskontrolle wurde eine isolierte virtuelle Testumgebung eingerichtet.

Ziel war es, unterschiedliche Netzwerkzugriffsszenarien unter kontrollierten und praxisnahen Bedingungen zu simulieren, ohne bestehende produktive Systeme zu beeinträchtigen.

## Virtualisierungsplattform

Die virtuelle Infrastruktur basierte auf Microsoft Hyper-V und wurde zentral über den System Center Virtual Machine Manager (SCVMM) verwaltet.

| Technologie | Funktion |
|---|---|
| Microsoft Hyper-V | Virtualisierung von Servern und Clients |
| Microsoft SCVMM | Zentrale Verwaltung der virtuellen Infrastruktur |
| Virtuelle Netzwerkschnittstellen | Anbindung der unterschiedlichen Netzwerksegmente |
| VLAN | Logische Trennung der Netzwerkbereiche |

## Virtuelle Systeme

Die Testumgebung umfasste insgesamt sechs virtuelle Systeme.

| System | Anzahl | Funktion |
|---|---:|---|
| Windows Server 2022 | 1 | Active Directory und DNS |
| PacketFence Server | 1 | Zentrale Netzwerkzugriffskontrolle |
| Administrationsclient | 1 | Dedizierte Verwaltung von PacketFence |
| Virtuelle Testclients | 3 | Simulation unterschiedlicher Benutzerrollen |
| Gesamt | 6 | Virtuelle Testumgebung |

## Infrastrukturdiagramm

```mermaid
flowchart TD
    A["Microsoft SCVMM"] --> B["Microsoft Hyper-V"]

    B --> C["Windows Server 2022"]
    B --> D["PacketFence Server"]
    B --> E["Administrationsclient"]
    B --> F["Testclient 1"]
    B --> G["Testclient 2"]
    B --> H["Testclient 3"]

    C --> I["Active Directory"]
    C --> J["DNS"]

    D --> K["NAC"]
    D --> L["Captive Portal"]
    D --> M["DHCP"]

    classDef platform fill:#1565c0,color:#fff
    classDef server fill:#6a1b9a,color:#fff
    classDef admin fill:#2e7d32,color:#fff
    classDef client fill:#455a64,color:#fff

    class A,B platform
    class C,D server
    class E admin
    class F,G,H client
```

Die Darstellung zeigt die logische Organisation der virtuellen Systeme und keine physischen Netzwerkverbindungen.

## Windows Server 2022

Der Windows Server wurde als Domänencontroller und DNS-Server eingerichtet.

### Aufgaben

- Zentrale Domänenverwaltung
- Verwaltung firmeneigener Endgeräte
- Bereitstellung der Namensauflösung
- Abbildung einer klassischen Windows-Domänenumgebung

Die firmeneigenen Domänenclients wurden ausschließlich dem internen VLAN 10 zugeordnet.

Für diese Geräte war innerhalb des Testkonzepts kein Internetzugang vorgesehen.

## PacketFence Server

Die zentrale NAC-Lösung wurde auf einem Debian-basierten virtuellen Server installiert.

Die Bereitstellung erfolgte über ein vorgefertigtes ISO-Image innerhalb der SCVMM-verwalteten Virtualisierungsumgebung.

### Aufgaben

- Zentrale Netzwerkzugriffskontrolle
- Geräteverwaltung
- Benutzer- und Rollenverwaltung
- Bereitstellung des Captive Portals
- DHCP-Konfiguration
- Vorbereitung der dynamischen VLAN-Zuweisung

Der Server wurde mit vier virtuellen Netzwerkschnittstellen ausgestattet, um die Management- und Netzwerksegmente abzubilden.

Die detaillierte Konfiguration von PacketFence wird in einem separaten Dokumentationsbereich beschrieben.

## Dedizierter Administrationsclient

Für die Verwaltung von PacketFence wurde ein separater virtueller Administrationsclient eingerichtet.

Dieser verfügte über einen Internetzugang und wurde ausschließlich für administrative Tätigkeiten im Zusammenhang mit PacketFence eingesetzt.

Dadurch konnten die administrativen Aufgaben von den eigentlichen Benutzer- und Zugriffstests getrennt werden.

## Virtuelle Testclients

Drei virtuelle Testclients dienten der Simulation unterschiedlicher Benutzerrollen und Zugriffsszenarien.

Die Testumgebung berücksichtigte folgende Benutzergruppen:

- Mitarbeitende mit Domänenzugriff
- Mitarbeitende mit privaten Endgeräten (BYOD)
- Teilnehmende
- Gäste

Die unterschiedlichen Szenarien dienten insbesondere der Überprüfung der Authentifizierung über das Captive Portal und der rollenbasierten Zuordnung.

## Netzwerksegmentierung

| Netzwerkbereich | Vorgesehene Funktion |
|---|---|
| Management | Administration von PacketFence |
| VLAN 10 | Internes Netzwerk |
| VLAN 20 | Quarantäne und Authentifizierung |
| VLAN 30 | Gästenetzwerk |

Die automatische Umschaltung zwischen den VLANs wurde vorbereitet, konnte jedoch nicht abschließend getestet werden.

## Einschränkungen der Testumgebung

Die virtuelle Testumgebung konnte die reale Produktivumgebung nicht vollständig abbilden.

Insbesondere fehlten:

- Produktive Daten
- Reale gleichzeitige Benutzerzugriffe
- Vollständige Abbildung produktiver Netzwerkbedingungen
- Abschließende Validierung der dynamischen VLAN-Umschaltung

Eine produktive Einführung hätte weitere Funktionstests und eine umfassende Validierung unter realen Betriebsbedingungen erfordert.

## Angewandte Kompetenzen

- Aufbau virtueller Testumgebungen
- Microsoft Hyper-V
- System Center Virtual Machine Manager
- Windows Server 2022
- Active Directory
- DNS
- Bereitstellung Linux-basierter Serversysteme
- Virtuelle Netzwerksegmentierung
- Planung technischer Testszenarien
- Trennung von Test- und Produktivumgebungen

---

## Originalscreenshots der Implementierung

### Installation der Active-Directory-Domänendienste

![Active Directory Installation](../assets/active-directory-installation.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Installation der Active-Directory-Domänendienste innerhalb der virtuellen Testumgebung.*

[Zurück zur Projektübersicht](../README.md)

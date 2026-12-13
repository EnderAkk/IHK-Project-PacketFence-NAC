# Installation und Konfiguration von PacketFence

## Zielsetzung

PacketFence wurde als zentrale Network Access Control (NAC)-Lösung innerhalb einer isolierten virtuellen Testumgebung implementiert.

Die Lösung sollte Netzwerkzugriffe zentral verwalten, unbekannte Geräte erkennen, Benutzer authentifizieren und Netzwerkberechtigungen anhand definierter Rollen zuweisen.

## 1. Installation von PacketFence

Die Installation erfolgte auf einem Debian-basierten virtuellen Server innerhalb der bestehenden Hyper-V- und SCVMM-Infrastruktur.

### Installationsablauf

1. Bereitstellung einer virtuellen Maschine über SCVMM
2. Einbindung des PacketFence-ISO-Images
3. Automatisierte Installation des Betriebssystems und der NAC-Lösung
4. Bereitstellung der webbasierten Administrationsoberfläche
5. Zugriff über den dedizierten Administrationsclient
6. Durchführung der Netzwerkkonfiguration

Die Installation erfolgte über das vorgefertigte ISO-Image ohne manuelle Eingriffe über die Linux-Kommandozeile.

## 2. Administrationsoberfläche

Die weitere Konfiguration wurde über die webbasierte Administrationsoberfläche von PacketFence durchgeführt.

Zu den zentralen Administrationsaufgaben gehörten:

- Konfiguration der Netzwerkschnittstellen
- Verwaltung der Netzwerksegmente
- Konfiguration des DHCP-Dienstes
- Definition von Benutzerrollen
- Verwaltung der Testkonten
- Konfiguration der Netzwerkzugriffskontrolle
- Überwachung registrierter Geräte
- Kontrolle der Authentifizierungsergebnisse

## 3. Netzwerkschnittstellen

Der PacketFence-Server wurde mit vier virtuellen Netzwerkschnittstellen (Network Interface Cards, NICs) ausgestattet.

| Netzwerkbereich | Funktion |
|---|---|
| Management | Administration von PacketFence |
| VLAN 10 | Internes Netzwerk |
| VLAN 20 | Quarantäne und Authentifizierung |
| VLAN 30 | Gästenetzwerk |

Die getrennten Netzwerkschnittstellen dienten der logischen Abbildung und Verwaltung der unterschiedlichen Netzwerksegmente.

## 4. DHCP-Konfiguration

Für die automatische IP-Adressvergabe wurde der integrierte DHCP-Dienst von PacketFence aktiviert.

Für die einzelnen VLANs wurden individuelle DHCP-Konfigurationen mit definierten IP-Adressbereichen eingerichtet.

Die Funktion der IP-Adressvergabe wurde im Rahmen der anschließenden Clienttests überprüft.

Interne IP-Adressen und ursprüngliche Netzwerkparameter werden aus Gründen der Vertraulichkeit nicht veröffentlicht.

## 5. Rollenbasierte Zugriffskontrolle

Innerhalb von PacketFence wurden drei spezifische Benutzerrollen eingerichtet.

| Rollenkennung | Benutzergruppe | Vorgesehenes Ziel-VLAN |
|---|---|---|
| ma | Mitarbeitende | VLAN 10 |
| ta | Teilnehmende | VLAN 10 |
| guest | Gäste | VLAN 30 |

Die Rollen wurden zentral über die Administrationsoberfläche definiert und mit den vorgesehenen Netzwerkberechtigungen verknüpft.

Die Rollenzuweisung nach erfolgreicher Authentifizierung konnte in der Testumgebung erfolgreich überprüft werden.

Die tatsächliche automatische Umschaltung in das jeweilige Ziel-VLAN konnte hingegen nicht abschließend getestet werden.

## 6. Captive Portal

Das Captive Portal wurde als zentrale Anmeldeschnittstelle für nicht authentifizierte Geräte eingesetzt.

Die Testclients für private Mitarbeitergeräte, Teilnehmende und Gäste wurden zunächst im Quarantänenetzwerk betrieben.

### Getesteter Authentifizierungsablauf

```mermaid
flowchart TD
    A["Testclient in VLAN 20"] --> B["Weiterleitung zum Captive Portal"]
    B --> C["Anmeldung mit Testkonto"]
    C --> D{"Authentifizierung erfolgreich?"}
    D -->|Nein| E["Keine erfolgreiche Registrierung"]
    D -->|Ja| F["Benutzerrolle zuweisen"]
    F --> G["Geraet als aktiv registrieren"]
    G --> H["Registrierungsdauer festlegen"]
    G -.-> I["Vorgesehene dynamische VLAN-Umschaltung"]

    classDef success fill:#2e7d32,color:#fff
    classDef pending fill:#ef6c00,color:#fff

    class F,G,H success
    class I pending
```

Die gestrichelte Verbindung kennzeichnet die vorbereitete, aber nicht abschließend getestete VLAN-Umschaltung.

## 7. Zeitlich begrenzte Geräteregistrierung

Nach erfolgreicher Authentifizierung wurde dem jeweiligen Gerät eine zeitlich begrenzte Registrierung zugewiesen.

Über das sogenannte Unregistration Date wurde festgelegt, wann die Registrierung des Geräts automatisch abläuft.

Dadurch lässt sich die Gültigkeitsdauer einer Registrierung zentral verwalten.

## 8. Zentrale Geräteverwaltung

Die registrierten Endgeräte konnten über die PacketFence-Administrationsoberfläche zentral eingesehen und verwaltet werden.

Dabei standen unter anderem folgende Informationen zur Verfügung:

| Information | Bedeutung |
|---|---|
| Gerätestatus | Aktueller Registrierungsstatus |
| Benutzername | Zugeordnetes Benutzerkonto |
| Rolle | Zugewiesene Benutzerrolle |
| IP-Adresse | Netzwerkadresse des Geräts |
| Unregistration Date | Ablaufzeitpunkt der Registrierung |

Nach erfolgreicher Anmeldung wurden die Testgeräte als aktiv angezeigt und den vorgesehenen Benutzerrollen zugeordnet.

## 9. Dynamische VLAN-Umschaltung

Die automatische VLAN-Umschaltung nach erfolgreicher Authentifizierung wurde innerhalb von PacketFence technisch vorbereitet.

Aufgrund infrastruktureller Einschränkungen der bestehenden Private-Cloud-Umgebung konnte diese Funktion jedoch nicht aktiviert und abschließend getestet werden.

Die bestehende Virtualisierungsinfrastruktur verwendete selbst VLANs zur Isolation virtueller Netzwerke.

Eine dynamische Änderung der VLAN-Tags hätte Auswirkungen auf diese bestehende Struktur haben können.

Aus Gründen der Sicherheit und Betriebsstabilität wurde die Funktion deshalb deaktiviert belassen.

Eine alternative Umsetzung über Private VLANs wurde theoretisch geprüft, jedoch aufgrund von Einschränkungen bei der Weiterleitung benötigter DHCP-Broadcasts nicht umgesetzt.

## 10. Implementierungsstatus

| Komponente | Ergebnis |
|---|---|
| PacketFence-Installation | Abgeschlossen |
| Administrationsoberfläche | Eingerichtet |
| Netzwerkschnittstellen | Konfiguriert |
| DHCP-Dienst | Konfiguriert |
| Benutzerrollen | Eingerichtet |
| Captive Portal | Erfolgreich getestet |
| Benutzerauthentifizierung | Erfolgreich getestet |
| Rollenzuweisung | Erfolgreich getestet |
| Zentrale Geräteverwaltung | Erfolgreich überprüft |
| Dynamische VLAN-Umschaltung | Vorbereitet, nicht abschließend getestet |
| Produktive Einführung | Nicht durchgeführt |

## 11. Angewandte Kompetenzen

- Installation einer Open-Source-NAC-Lösung
- Administration Linux-basierter Serversysteme über eine Weboberfläche
- Konfiguration virtueller Netzwerkschnittstellen
- DHCP-Konfiguration
- VLAN-Segmentierung
- Rollenbasierte Zugriffskontrolle
- Captive-Portal-Authentifizierung
- Zentrale Geräteverwaltung
- Analyse technischer Infrastrukturabhängigkeiten
- Risikobewertung und Sicherstellung der Betriebsstabilität

## Technische Referenzen

- [PacketFence – Offizielle Webseite](https://www.packetfence.org/)
- [PacketFence – Dokumentation](https://www.packetfence.org/documentation/)

---

## Originalscreenshots der Implementierung

### Konfiguration der Benutzerrollen

![PacketFence Role Assignment](../assets/role-assignment.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Konfiguration der rollenbasierten Netzwerkzugriffskontrolle innerhalb von PacketFence.*

[Zurück zur Projektübersicht](../README.md)

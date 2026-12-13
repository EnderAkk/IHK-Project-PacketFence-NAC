# IHK-Abschlussprojekt – Network Access Control mit PacketFence

![Project](https://img.shields.io/badge/Projekt-IHK%20Sommer%202025-blue)
![Status](https://img.shields.io/badge/Status-Abgeschlossen-brightgreen)
![PacketFence](https://img.shields.io/badge/NAC-PacketFence-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Hyper--V-blue)
![Security](https://img.shields.io/badge/Focus-Network%20Security-red)

## Projektübersicht

Im Rahmen meiner Abschlussprüfung zum Fachinformatiker für Systemintegration (IHK) habe ich eine Netzwerkzugriffskontrolle (Network Access Control, NAC) auf Basis der Open-Source-Lösung PacketFence geplant und implementiert.

Ziel des Projekts war die Verbesserung der Netzwerksicherheit durch eine zentrale Verwaltung von Netzwerkzugriffen, eine rollenbasierte Authentifizierung sowie die logische Segmentierung unterschiedlicher Benutzer- und Gerätegruppen.

Die Umsetzung erfolgte in einer isolierten virtuellen Testumgebung, um Auswirkungen auf produktive Systeme zu vermeiden.

| Projektdaten | Beschreibung |
|---|---|
| Projektverantwortlicher | Ender Akkaya |
| Qualifikation | Fachinformatiker für Systemintegration (IHK) |
| Abschlussprüfung | Sommer 2025 |
| Projektart | IHK-Abschlussprojekt |
| Schwerpunkt | Netzwerkinfrastruktur und IT-Sicherheit |
| Umgebung | Virtuelle Testumgebung |
| Projektstatus | Abgeschlossen |

## Projektdokumentation

Die vollständige Projektdokumentation ist in acht technische und organisatorische Teilbereiche gegliedert.

| Nr. | Dokumentationsbereich | Inhalt |
|---|---|---|
| 01 | [Project Planning](./01-Project-Planning/README.md) | Projektplanung, Anforderungsanalyse und Zeitplanung |
| 02 | [Network Architecture](./02-Network-Architecture/README.md) | Netzwerkarchitektur, VLAN-Segmentierung und Sicherheitskonzept |
| 03 | [Virtual Infrastructure](./03-Virtual-Infrastructure/README.md) | Hyper-V, SCVMM, Windows Server und virtuelle Testumgebung |
| 04 | [PacketFence Implementation](./04-PacketFence-Implementation/README.md) | Installation, Konfiguration, DHCP und rollenbasierte Zugriffskontrolle |
| 05 | [Testing and Validation](./05-Testing-and-Validation/README.md) | Funktionstests, Authentifizierung und Validierung |
| 06 | [Troubleshooting](./06-Troubleshooting/README.md) | Fehleranalyse, infrastrukturelle Einschränkungen und technische Entscheidungen |
| 07 | [Project Conclusion](./07-Project-Conclusion/README.md) | Soll-Ist-Vergleich, Projektabschluss und Lessons Learned |
| 08 | [User Documentation](./08-User-Documentation/README.md) | Anwenderdokumentation und administrative Arbeitsabläufe |

## Technische Nachweise

Die Projektdokumentation wird durch sechs ausgewählte Originalscreenshots aus der praktischen Projektumsetzung im April 2025 ergänzt.

Die Aufnahmen dokumentieren unter anderem:

- Installation der Active-Directory-Domänendienste
- Konfiguration der PacketFence-Benutzerrollen
- Captive-Portal-Authentifizierung
- Erfolgreiche Rollenzuweisung
- Aufgetretene Installationsprobleme
- Zentrale Rollenverwaltung

[Zum Bildmaterial und den technischen Nachweisen](./assets/)


## Projektziele

- Verbesserung der Netzwerksicherheit
- Zentrale Verwaltung von Netzwerkzugriffen
- Einführung einer rollenbasierten Zugriffskontrolle
- Trennung unterschiedlicher Benutzer- und Gerätegruppen
- Authentifizierung über ein Captive Portal
- Vorbereitung einer dynamischen VLAN-Zuweisung
- Durchführung und Dokumentation technischer Funktionstests
- Erstellung einer technischen Dokumentation und Anwenderdokumentation

## Eingesetzte Technologien

| Technologie | Einsatzbereich |
|---|---|
| PacketFence | Network Access Control (NAC) |
| Microsoft Hyper-V | Server- und Clientvirtualisierung |
| Microsoft SCVMM | Verwaltung der virtuellen Infrastruktur |
| Windows Server 2022 | Windows-Server-Infrastruktur |
| Active Directory | Domänen- und Identitätsverwaltung |
| Debian Linux | Betriebssystembasis der NAC-Lösung |
| VLAN | Logische Netzwerksegmentierung |
| DHCP | Automatische IP-Adressvergabe |
| DNS | Namensauflösung |
| Captive Portal | Authentifizierung von Netzwerkbenutzern |
| RBAC | Rollenbasierte Zugriffskontrolle |

## Netzwerkarchitektur

Die Netzwerkumgebung wurde in unterschiedliche logische Netzwerksegmente unterteilt.

| VLAN | Funktion |
|---|---|
| VLAN 10 | Internes Netzwerk |
| VLAN 20 | Quarantäne- und Registrierungsnetzwerk |
| VLAN 30 | Gästenetzwerk |

Die Netzwerkzugriffskontrolle unterscheidet zwischen Mitarbeitenden, Teilnehmenden und Gästen.

Nicht authentifizierte Geräte werden im vorgesehenen Quarantänenetzwerk über ein Captive Portal zur Authentifizierung aufgefordert.

## Projektphasen

1. Ist-Analyse und Anforderungsdefinition
2. Vergleich geeigneter NAC-Lösungen
3. Wirtschaftlichkeitsbetrachtung
4. Projekt- und Ressourcenplanung
5. Aufbau der virtuellen Testumgebung
6. Installation und Konfiguration von PacketFence
7. Einrichtung der Netzwerksegmente und Benutzerrollen
8. Durchführung technischer Funktionstests
9. Soll-Ist-Vergleich und Abweichungsanalyse
10. Projektdokumentation und Übergabe

## Implementierung und Projektergebnisse

- [x] Analyse der Ausgangssituation
- [x] Definition der technischen Anforderungen
- [x] Auswahl einer geeigneten NAC-Lösung
- [x] Planung der Netzwerkarchitektur
- [x] Aufbau der virtuellen Testumgebung
- [x] Installation und Konfiguration von PacketFence
- [x] Einrichtung der Benutzerrollen
- [x] Konfiguration des Captive Portals
- [x] Durchführung von Authentifizierungstests
- [x] Überprüfung der rollenbasierten Zuordnung
- [x] Vorbereitung der automatischen VLAN-Umschaltung
- [x] Erstellung der technischen Dokumentation
- [x] Erstellung der Anwenderdokumentation
- [ ] Abschließender Funktionstest der dynamischen VLAN-Umschaltung

## Technische Herausforderungen

Eine wesentliche Herausforderung bestand in den infrastrukturellen Abhängigkeiten zwischen PacketFence und der bestehenden virtualisierten Netzwerkumgebung.

Die automatische VLAN-Umschaltung wurde innerhalb von PacketFence vorbereitet, konnte jedoch aufgrund infrastruktureller Einschränkungen nicht abschließend getestet werden.

Um die Stabilität der bestehenden Umgebung nicht zu gefährden, wurde bewusst auf die Aktivierung dieser Funktion verzichtet.

Diese Abweichung wurde im Soll-Ist-Vergleich dokumentiert und bei der abschließenden Projektbewertung berücksichtigt.

## Erworbene und angewandte Kompetenzen

### Netzwerkinfrastruktur und IT-Sicherheit

- Network Access Control
- Netzwerksegmentierung
- Rollenbasierte Zugriffskontrolle
- Authentifizierungsmechanismen
- DHCP und DNS

### Systemadministration und Virtualisierung

- Microsoft Hyper-V
- Microsoft SCVMM
- Windows Server
- Active Directory
- Linux-Serveradministration
- Installation und Konfiguration von Serverdiensten

### Projektmanagement und Dokumentation

- Anforderungsanalyse
- Technischer Lösungsvergleich
- Nutzwertanalyse
- Wirtschaftlichkeitsbetrachtung
- Projektzeitplanung
- Qualitätssicherung
- Technisches Troubleshooting
- Soll-Ist-Vergleich
- Anwenderdokumentation

## Projektfazit

Die wesentlichen Projektziele wurden innerhalb der virtuellen Testumgebung erreicht.

Die Implementierung von PacketFence ermöglichte die zentrale Verwaltung von Geräten und Benutzerrollen sowie die erfolgreiche Überprüfung der Authentifizierung über das Captive Portal.

Das Projekt verdeutlicht insbesondere die Bedeutung einer sorgfältigen Infrastrukturplanung, der Berücksichtigung technischer Abhängigkeiten und der strukturierten Durchführung von Funktionstests.

## Über diese Dokumentation

Dieses Repository dient als technisches Referenzprojekt und Bestandteil meines persönlichen IT-Portfolios.

Die Inhalte basieren auf meinem IHK-Abschlussprojekt aus dem Jahr 2025 und werden für die öffentliche Darstellung aufbereitet. Vertrauliche Informationen, Zugangsdaten und interne Unternehmensdaten werden nicht veröffentlicht.

## Autor

**Ender Akkaya**

Fachinformatiker für Systemintegration (IHK)

Schwerpunkte: IT-Infrastruktur, Systemadministration, Netzwerksicherheit und Microsoft Cloud.

[GitHub-Profil](https://github.com/EnderAkk)

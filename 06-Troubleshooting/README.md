# Troubleshooting und technische Herausforderungen

## Übersicht

Während der Implementierung von PacketFence wurde eine infrastrukturelle Einschränkung identifiziert, welche die automatische VLAN-Umschaltung nach erfolgreicher Benutzerauthentifizierung betraf.

Die Herausforderung bestand darin, die geplante Netzwerkzugriffskontrolle mit der vorhandenen Private-Cloud-Infrastruktur zu vereinbaren, ohne die Stabilität bestehender Systeme zu gefährden.

## 1. Problemstellung

| Eigenschaft | Beschreibung |
|---|---|
| Betroffene Funktion | Automatische VLAN-Umschaltung |
| Betroffene Systeme | PacketFence und virtuelle Netzwerkinfrastruktur |
| Projektphase | Technische Implementierung |
| Ursache | Abhängigkeit von der bestehenden VLAN-Struktur |
| Ergebnis | Funktion vorbereitet, Aktivierung zurückgestellt |

Nach erfolgreicher Authentifizierung über das Captive Portal sollte ein Endgerät automatisch dem seiner Benutzerrolle entsprechenden VLAN zugeordnet werden.

Die hierfür erforderliche Konfiguration wurde innerhalb von PacketFence vorbereitet.

Eine Aktivierung innerhalb der vorhandenen Testumgebung war jedoch nicht ohne infrastrukturelle Risiken möglich.

## 2. Ursachenanalyse

Die bestehende Private-Cloud-Infrastruktur verwendete bereits VLANs zur Isolation virtueller Netzwerke (VM Networks).

Eine dynamische Änderung der VLAN-Tags durch die Netzwerkzugriffskontrolle hätte diese bestehende Netzwerkstruktur direkt beeinflussen können.

Dadurch entstand ein Konflikt zwischen zwei unterschiedlichen Anforderungen:

- Isolation virtueller Netzwerke durch die vorhandene Cloud-Infrastruktur
- Dynamische Netzwerkzuweisung durch PacketFence

### Technischer Zusammenhang

Ein VLAN-Tag kennzeichnet die Zugehörigkeit eines Ethernet-Frames zu einem bestimmten virtuellen Netzwerk.

Die geplante dynamische VLAN-Umschaltung sollte diese Netzwerkzugehörigkeit abhängig von der authentifizierten Benutzerrolle verändern.

Da die vorhandene Virtualisierungsumgebung VLANs bereits für ihre eigene Netzwerkisolation verwendete, konnte die geplante Änderung nicht unabhängig von der bestehenden Infrastruktur betrachtet werden.

## 3. Darstellung der technischen Abhängigkeit

```mermaid
flowchart TD
    A["Bestehende Private-Cloud-Infrastruktur"] --> B["VLAN-basierte Isolation virtueller Netzwerke"]

    C["PacketFence NAC"] --> D["Geplante dynamische VLAN-Umschaltung"]

    B --> E["Infrastrukturelle Abhaengigkeit"]
    D --> E

    E --> F["Risiko fuer bestehende Netzwerkstruktur"]
    F --> G["Alternative Loesungsansaetze pruefen"]

    G --> H["Private VLANs"]
    H --> I["Einschraenkungen bei DHCP-Broadcasts"]

    I --> J["Aktivierung zurueckstellen"]
    J --> K["Weitere Tests und IT-Freigabe erforderlich"]

    classDef infrastructure fill:#1565c0,color:#fff
    classDef nac fill:#6a1b9a,color:#fff
    classDef risk fill:#b71c1c,color:#fff
    classDef decision fill:#ef6c00,color:#fff

    class A,B infrastructure
    class C,D nac
    class E,F,I risk
    class J,K decision
```

## 4. Untersuchung einer alternativen Lösung

Als alternativer Lösungsansatz wurde der Einsatz von Private VLANs (PVLANs) theoretisch untersucht.

Private VLANs ermöglichen eine zusätzliche logische Isolation von Endgeräten innerhalb einer VLAN-Struktur.

Im Rahmen der Untersuchung wurde jedoch festgestellt, dass dieser Ansatz unter den gegebenen infrastrukturellen Bedingungen zu Einschränkungen bei der Weiterleitung von DHCP-Broadcasts geführt hätte.

### Bedeutung von DHCP-Broadcasts

DHCP steht für Dynamic Host Configuration Protocol.

Ein Endgerät verwendet unter anderem Broadcast-Nachrichten, um einen verfügbaren DHCP-Server zu finden und eine IP-Konfiguration anzufordern.

Die Weiterleitung dieser Nachrichten war für die vorgesehenen Unterrichtsumgebungen der Teilnehmenden erforderlich.

Aufgrund der erwarteten Funktionseinschränkungen wurde die untersuchte Private-VLAN-Alternative nicht umgesetzt.

Diese Bewertung bezieht sich auf die konkrete Projektumgebung und stellt keine allgemeine Einschränkung sämtlicher Private-VLAN-Implementierungen dar.

## 5. Bewertung der Lösungsansätze

| Lösungsansatz | Bewertung | Entscheidung |
|---|---|---|
| Dynamische VLAN-Umschaltung | Risiko für die bestehende Netzwerkstruktur | Aktivierung zurückgestellt |
| Private VLANs | Erwartete Einschränkungen bei benötigten DHCP-Broadcasts | Nicht umgesetzt |
| PacketFence ohne automatische VLAN-Umschaltung | Ermöglicht die Überprüfung der Authentifizierung und Rollenzuweisung | Umgesetzt |
| Weiterführende Validierung | Zusätzliche Tests und Freigabe erforderlich | Für ein Folgeprojekt vorgesehen |

## 6. Risikobewertung

Die Aktivierung der dynamischen VLAN-Umschaltung hätte die Stabilität der vorhandenen virtuellen Netzwerkinfrastruktur gefährden können.

Bei der technischen Entscheidung wurden insbesondere folgende Aspekte berücksichtigt:

- Stabilität bestehender Systeme
- Aufrechterhaltung der Netzwerkisolation
- Verfügbarkeit benötigter Netzwerkdienste
- Funktionsfähigkeit der Unterrichtsumgebungen
- Vermeidung unbeabsichtigter Auswirkungen auf die Produktivumgebung

Die Sicherheit und Stabilität der bestehenden Infrastruktur wurden gegenüber einer vollständigen Aktivierung der geplanten Funktion priorisiert.

## 7. Getroffene Entscheidung

Die automatische VLAN-Umschaltung wurde innerhalb der Testumgebung deaktiviert belassen.

Die hierfür erforderliche PacketFence-Konfiguration wurde vorbereitet.

Andere Projektbestandteile konnten unabhängig davon implementiert und überprüft werden.

Dazu gehörten insbesondere:

- Captive-Portal-Authentifizierung
- Benutzerverwaltung
- Rollenbasierte Zuordnung
- Geräteregistrierung
- Zentrale Geräteverwaltung

Die Entscheidung wurde in der ursprünglichen Projektdokumentation nachvollziehbar festgehalten.

## 8. Weiterführende Maßnahmen

Vor einer späteren Aktivierung wären zusätzliche technische Prüfungen erforderlich.

- Analyse der bestehenden virtuellen Netzwerkstruktur
- Validierung einer kompatiblen VLAN-Zuweisung
- Überprüfung der DHCP-Kommunikation
- Funktionstests nach einem dynamischen VLAN-Wechsel
- Überprüfung der tatsächlichen Netzwerkisolation
- Abschließende Freigabe durch die zuständige IT-Abteilung

Diese Maßnahmen wurden für ein mögliches Folgeprojekt vorgesehen und waren nicht Bestandteil der abgeschlossenen Validierung.

## 9. Lessons Learned

Aus der technischen Herausforderung ergeben sich folgende Erkenntnisse:

- Neue Systeme müssen im Zusammenhang mit der vorhandenen Infrastruktur betrachtet werden.
- Eine erfolgreiche Konfiguration innerhalb einer Anwendung garantiert noch keine vollständige Funktion auf Netzwerkebene.
- Technische Abhängigkeiten sollten frühzeitig untersucht werden.
- Alternative Lösungsansätze müssen hinsichtlich ihrer Auswirkungen bewertet werden.
- Die Stabilität bestehender Systeme hat Vorrang vor einer ungeprüften Aktivierung neuer Funktionen.
- Nicht vollständig umgesetzte Funktionen müssen transparent dokumentiert werden.

## Angewandte Kompetenzen

- Technische Ursachenanalyse
- Netzwerk-Troubleshooting
- VLAN- und Private-VLAN-Konzepte
- Analyse von DHCP-Abhängigkeiten
- Virtualisierte Netzwerkinfrastruktur
- Bewertung alternativer Lösungsansätze
- Technische Risikobewertung
- Dokumentation von Infrastrukturproblemen
- Verantwortungsbewusste technische Entscheidungsfindung

---

## Originalscreenshots zum Troubleshooting

### Debian-Mirror-Fehler während der Installation

![Debian Mirror Error](../assets/debian-mirror-error.png)

*Originalaufnahme aus dem IHK-Abschlussprojekt 2025: Aufgetretener Fehler bei der Einbindung eines Debian-Paketspiegels während der Installation des PacketFence-Servers.*

Die Aufnahme dokumentiert eine technische Herausforderung während der Bereitstellung des Linux-basierten PacketFence-Servers und ergänzt die Dokumentation der während des Projekts aufgetretenen Installationsprobleme.

[Zurück zur Projektübersicht](../README.md)

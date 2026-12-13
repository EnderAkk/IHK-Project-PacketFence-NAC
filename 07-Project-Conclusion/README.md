# Projektabschluss, Soll-Ist-Vergleich und Fazit

## Projektabschluss

Das IHK-Abschlussprojekt zur Planung und Implementierung einer zentralen Netzwerkzugriffskontrolle auf Basis von PacketFence wurde im April 2025 innerhalb einer isolierten virtuellen Testumgebung abgeschlossen.

Die wesentlichen technischen Projektziele wurden erreicht. Einzelne Funktionen konnten aufgrund infrastruktureller Einschränkungen nicht abschließend validiert werden.

Die identifizierten Abweichungen wurden dokumentiert und bei der abschließenden Projektbewertung berücksichtigt.

## 1. Soll-Ist-Vergleich

| Projektziel | Tatsächliches Ergebnis | Bewertung |
|---|---|---|
| Zentrale Netzwerkzugriffskontrolle | PacketFence installiert und konfiguriert | Erreicht |
| Virtuelle Testumgebung | Erfolgreich aufgebaut | Erreicht |
| Netzwerksegmentierung | VLAN-Struktur eingerichtet | Erreicht |
| Captive Portal | Eingerichtet und erfolgreich getestet | Erreicht |
| Benutzerauthentifizierung | Erfolgreich überprüft | Erreicht |
| Rollenbasierte Zuordnung | Benutzerrollen erfolgreich zugewiesen | Erreicht |
| Zentrale Geräteverwaltung | Erfolgreich überprüft | Erreicht |
| Dynamische VLAN-Umschaltung | Konfiguriert, jedoch nicht abschließend getestet | Teilweise erreicht |
| Zugriff auf produktive Ressourcen | Innerhalb der Testumgebung nicht vollständig prüfbar | Nicht abschließend validiert |
| Technische Projektdokumentation | Erstellt und übergeben | Erreicht |
| Anwenderdokumentation | Erstellt und übergeben | Erreicht |

## 2. Abweichungsanalyse

### Dynamische VLAN-Umschaltung

Die automatische VLAN-Umschaltung nach erfolgreicher Authentifizierung war Bestandteil des ursprünglichen Sicherheits- und Zugriffskonzepts.

Die hierfür erforderliche Konfiguration wurde innerhalb von PacketFence vorbereitet.

Aufgrund sicherheitsrelevanter Einschränkungen der bestehenden virtuellen Netzwerkarchitektur konnte die Funktion jedoch nicht abschließend getestet werden.

Eine vollständige Aktivierung und Validierung wurde deshalb für ein mögliches Folgeprojekt vorgesehen.

### Zugriff auf produktive Ressourcen

Innerhalb der isolierten Testumgebung standen keine produktiven Server und Netzwerkfreigaben zur Verfügung.

Dadurch war eine vollständige Überprüfung der rollenabhängigen Zugriffsrechte auf produktive Ressourcen nicht möglich.

### Projektzeitplanung

Im Verlauf des Projekts ergaben sich zeitliche Anpassungen gegenüber der ursprünglichen Projektplanung.

Diese Erfahrungen verdeutlichten die Bedeutung einer flexiblen und realistischen Zeitplanung sowie einer frühzeitigen Abstimmung mit den beteiligten Abteilungen.

## 3. Zusammenfassung der Projektergebnisse

```mermaid
flowchart TD
    A["IHK-Abschlussprojekt"] --> B["Technische Implementierung"]
    A --> C["Projektmanagement"]
    A --> D["Dokumentation"]

    B --> E["PacketFence und Captive Portal"]
    B --> F["Benutzer- und Rollenverwaltung"]
    B --> G["Dynamische VLAN-Umschaltung"]

    E --> H["Erfolgreich getestet"]
    F --> I["Erfolgreich getestet"]
    G --> J["Weitere Validierung erforderlich"]

    C --> K["Planung und Abweichungsanalyse"]
    D --> L["Technische Dokumentation"]
    D --> M["Anwenderdokumentation"]

    H --> N["Grundlage fuer spaetere Einfuehrung"]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N

    classDef success fill:#2e7d32,color:#fff
    classDef pending fill:#ef6c00,color:#fff
    classDef project fill:#1565c0,color:#fff

    class H,I,K,L,M success
    class J pending
    class A,N project
```

## 4. Projektübergabe

Nach Abschluss der technischen Umsetzung wurde die vollständige Projektdokumentation an die zuständige IT-Abteilung übergeben.

Im Rahmen eines Abschlussgesprächs mit dem IT-Leiter wurden folgende Inhalte vorgestellt:

- Ursprüngliche Projektziele
- Technische Implementierung
- Ergebnisse der Funktionstests
- Identifizierte infrastrukturelle Einschränkungen
- Abweichungen vom geplanten Soll-Zustand
- Empfehlungen für eine spätere produktive Einführung

Zusätzlich wurde eine interne Anwenderdokumentation erstellt, um den IT-Verantwortlichen die weitere Administration von PacketFence zu erleichtern.

Da das Projekt ausschließlich innerhalb einer Testumgebung durchgeführt wurde und die produktive Einführung für ein späteres Projekt vorgesehen war, erfolgte keine formale Produktivabnahme.

## 5. Lessons Learned

### Technische Erkenntnisse

- Vertiefung meiner Kenntnisse im Bereich Network Access Control
- Praktische Erfahrungen mit PacketFence
- Verständnis komplexer Netzwerk- und VLAN-Strukturen
- Umsetzung rollenbasierter Authentifizierung
- Analyse infrastruktureller Abhängigkeiten
- Bedeutung isolierter Testumgebungen
- Bewertung technischer Risiken

### Methodische Erkenntnisse

- Sorgfältige Anforderungsanalyse
- Strukturierte und schrittweise Projektumsetzung
- Realistische und flexible Zeitplanung
- Nachvollziehbare Dokumentation technischer Entscheidungen
- Durchführung und Auswertung von Funktionstests

### Organisatorische Erkenntnisse

- Frühzeitige Abstimmung mit der zuständigen IT-Abteilung
- Klare Kommunikation bei sicherheitsrelevanten Änderungen
- Berücksichtigung bestehender Infrastrukturabhängigkeiten
- Strukturierte Übergabe technischer Lösungen

## 6. Persönliches Fazit

Durch mein IHK-Abschlussprojekt konnte ich meine technischen Kenntnisse im Bereich Netzwerksicherheit, IT-Infrastruktur und rollenbasierter Netzwerkzugriffskontrolle praxisnah vertiefen.

Besonders wertvoll waren für mich die eigenständige Planung, die schrittweise technische Umsetzung sowie die Analyse unerwarteter infrastruktureller Einschränkungen.

Das Projekt hat mir gezeigt, dass eine erfolgreiche technische Implementierung nicht ausschließlich von der Konfiguration einzelner Systeme abhängt. Ebenso entscheidend sind eine sorgfältige Vorbereitung, die Berücksichtigung bestehender Infrastruktur und eine frühzeitige Abstimmung mit den beteiligten IT-Verantwortlichen.

Auch die Bedeutung einer vollständigen und nachvollziehbaren technischen Dokumentation wurde mir während des Projekts deutlich.

Die gewonnenen technischen, methodischen und organisatorischen Erfahrungen bilden eine wichtige Grundlage für meine weitere berufliche Entwicklung im Bereich IT-Infrastruktur und Systemadministration.

## 7. Ausblick

Für eine mögliche spätere produktive Einführung wurden folgende Erweiterungen und Optimierungen identifiziert:

- Abschließende Validierung der dynamischen VLAN-Umschaltung
- Überprüfung der rollenabhängigen Netzwerkberechtigungen
- Gezielte Einschränkung von Gästezugriffen durch Firewall-Regeln
- Erweiterung der Netzwerkzugriffskontrolle auf Switches
- Weiterführende Funktionstests unter produktiven Rahmenbedingungen

Diese Maßnahmen waren nicht Bestandteil der abgeschlossenen Projektimplementierung.

## 8. Abschließender Projektstatus

| Bereich | Status |
|---|---|
| Projektplanung | Abgeschlossen |
| Technische Implementierung | Weitgehend abgeschlossen |
| Funktionstests | Mit dokumentierten Einschränkungen abgeschlossen |
| Projektdokumentation | Abgeschlossen |
| Anwenderdokumentation | Abgeschlossen |
| Projektübergabe | Abgeschlossen |
| IHK-Abschlussprojekt | Abgeschlossen |
| Produktive Einführung | Nicht durchgeführt |

---

**Projektverantwortlicher:** Ender Akkaya

**Qualifikation:** Fachinformatiker für Systemintegration (IHK)

**Abschlussprüfung:** Sommer 2025

[Zurück zur Projektübersicht](../README.md)

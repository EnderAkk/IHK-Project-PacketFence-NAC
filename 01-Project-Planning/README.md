# Projektplanung und Anforderungsanalyse

## Ausgangssituation

Zum Projektbeginn war keine zentrale Netzwerkzugriffskontrolle für die unterschiedlichen Benutzergruppen vorhanden.

Die bestehende Infrastruktur umfasste bereits logisch getrennte Netzwerkbereiche, zentral bereitgestellte Endgeräte und einen separaten Gästezugang mit voucherbasierter Authentifizierung.

Ziel war es, eine zentral verwaltete und rollenbasierte Netzwerkzugriffskontrolle zu konzipieren und innerhalb einer isolierten Testumgebung zu implementieren.

## Projektzeitraum

| Meilenstein | Datum |
|---|---|
| Ursprünglich geplanter Projektbeginn | 14.04.2025 |
| Ursprünglich geplantes Projektende | 18.04.2025 |
| Tatsächlicher Projektbeginn | 09.04.2025 |
| Tatsächliches Projektende | 28.04.2025 |

Aufgrund der frühzeitigen Verfügbarkeit der benötigten Infrastruktur konnte das Projekt vorzeitig begonnen werden.

Organisatorische Verzögerungen führten zu einer Verlängerung des Bearbeitungszeitraums, ohne den Projektumfang oder die Zielsetzung zu verändern.

## Anforderungsanalyse

### Funktionale Anforderungen

- Zentrale Verwaltung von Netzwerkzugriffen
- Benutzerauthentifizierung über ein Captive Portal
- Rollenbasierte Vergabe von Netzwerkberechtigungen
- Trennung interner und externer Endgeräte
- Unterstützung unterschiedlicher Benutzergruppen
- Dynamische VLAN-Zuweisung
- Isolierung nicht authentifizierter Geräte
- Zentrale Überwachung aktiver Verbindungen

### Technische und organisatorische Anforderungen

- Nutzung einer isolierten virtuellen Testumgebung
- Vermeidung von Auswirkungen auf produktive Systeme
- Einsatz einer geeigneten Open-Source-NAC-Lösung
- Erweiterbarkeit der Netzwerkarchitektur
- Nachvollziehbare Administration
- Dokumentation der Implementierung und Funktionstests

## Vergleich geeigneter NAC-Lösungen

Im Rahmen einer Nutzwertanalyse wurden drei Lösungsansätze miteinander verglichen.

| Lösung | Bewertung im Projektkontext |
|---|---|
| PacketFence | Umfassende NAC-Funktionen, Gästeverwaltung, dynamische VLAN-Zuweisung und zentrale Weboberfläche |
| FreeRADIUS | Leistungsfähige Authentifizierung, jedoch keine ausreichende integrierte Gästeverwaltung für die Projektanforderungen |
| pfSense + RADIUS | Teilweise Erfüllung der definierten Anforderungen |

### Entscheidung für PacketFence

PacketFence wurde auf Grundlage der Nutzwertanalyse als geeignetste Lösung ausgewählt.

Ausschlaggebend waren insbesondere:

- Integriertes Captive Portal
- Rollenbasierte Zugriffskontrolle
- Umfangreiche Gästeverwaltung
- Unterstützung dynamischer VLAN-Zuweisungen
- Zentrale webbasierte Administration
- Open-Source-Lizenzmodell

## Sicherheits- und Zugriffskonzept

Für die geplante Netzwerkzugriffskontrolle wurden unterschiedliche Zugriffsszenarien definiert.

| Benutzergruppe | Initiales VLAN | Vorgesehenes Ziel-VLAN |
|---|---|---|
| Mitarbeitende mit Firmengeräten | VLAN 10 | VLAN 10 |
| Mitarbeitende mit privaten Geräten (BYOD) | VLAN 20 | VLAN 10 |
| Teilnehmende | VLAN 20 | VLAN 10 |
| Gäste | VLAN 20 | VLAN 30 |
| Nicht authentifizierte Geräte | VLAN 20 | VLAN 20 |

BYOD steht für Bring Your Own Device und bezeichnet die Nutzung privater Endgeräte.

Nicht authentifizierte Geräte sollten ausschließlich Zugriff auf das Captive Portal erhalten. Der Zugang zu weiteren Netzwerkressourcen sollte erst nach erfolgreicher Authentifizierung und entsprechend der zugewiesenen Rolle ermöglicht werden.

Die Tabelle beschreibt das geplante Sicherheitskonzept. Die automatische VLAN-Umschaltung konnte während des Projekts nicht abschließend getestet werden.

## Projektablauf

```mermaid
flowchart TD
    A[Ist-Analyse] --> B[Anforderungsanalyse]
    B --> C[Vergleich geeigneter NAC-Lösungen]
    C --> D[Nutzwertanalyse]
    D --> E[Auswahl von PacketFence]
    E --> F[Sicherheits- und Zugriffskonzept]
    F --> G[Planung der Testumgebung]
    G --> H[Implementierung]
    H --> I[Funktionstests]
    I --> J[Soll-Ist-Vergleich]
    J --> K[Dokumentation und Projektabschluss]
```

## Wirtschaftlichkeitsbetrachtung

Das Projekt wurde unter Nutzung bereits vorhandener betrieblicher Ressourcen durchgeführt.

Die Wirtschaftlichkeitsbetrachtung berücksichtigte insbesondere:

- Personalaufwand
- Betriebliche Gemeinkosten
- Nutzung vorhandener Hardware
- Nutzung bestehender Virtualisierungsressourcen
- Vermeidung zusätzlicher Lizenzkosten für die NAC-Lösung

Für die ausgewählte Open-Source-NAC-Lösung waren keine zusätzlichen Softwareanschaffungskosten erforderlich.

Interne Verrechnungssätze und vertrauliche Kalkulationsdaten werden in dieser öffentlichen Projektdokumentation nicht veröffentlicht.

## Eigenverantwortliche Projektdurchführung

Die Planung, technische Umsetzung, Durchführung der Funktionstests und Erstellung der Projektdokumentation erfolgten eigenständig.

Die interne IT-Abteilung stellte die benötigte Infrastruktur zur Verfügung und unterstützte bei technischen Rückfragen.

## Angewandte Kompetenzen

- Anforderungsanalyse
- Projektplanung
- Technischer Produktvergleich
- Nutzwertanalyse
- Wirtschaftlichkeitsbetrachtung
- Sicherheitskonzeption
- Netzwerkplanung
- Ressourcenplanung
- Eigenständige Projektdurchführung

---

[Zurück zur Projektübersicht](../README.md)

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextArchive

[Ablauf und Abnahmekriterien (Englisch)](docs/WORKFLOW.md)

> Dieses öffentliche Dokumentations-Repository basiert auf der Framework-Spezifikation. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextArchive/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextArchive)

> **README-Sprachstandard:** Englisch ist die maßgebliche Sprache und der Rückfall. Die acht README-Sprachen sind oben auswählbar. [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextArchive](https://github.com/human-centered-computing/nextarchive)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextDocs](https://github.com/human-centered-computing/nextdocs) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.de.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.de.md)
- [NextSearch](https://github.com/human-centered-computing/nextsearch) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.de.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.de.md)

## Zweck

NextArchive ist der NextLife-Anwendungsarbeitsbereich für Aufbewahrung, Archivierung, Abruf und Lebenszyklusverwaltung von Aufzeichnungen.

## Entwurfs- und Abnahmekriterien (vorgeschlagen)

Vor der Aufbewahrung von Aufzeichnungen sind Aufbewahrungsfristen sowie Zugriffs- und Löschregeln festzulegen. Die Herkunft muss nachvollziehbar bleiben, ohne unnötige personenbezogene Daten zu speichern.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextArchive-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextArchive). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.

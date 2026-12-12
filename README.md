[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextArchive

[Workflow and acceptance checks](docs/WORKFLOW.md)

> This public documentation repository is based on the Framework specification. Implementation, release and operational readiness require separate review. The original Framework material and history are preserved.
>
> [Source specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextArchive/README.md) · [Planning and analysis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextArchive)

> **README language standard:** English is canonical and the fallback. The eight README translations can be selected above. [HCC policy](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository and module dependencies

- **Independent product repository:** [NextArchive](https://github.com/human-centered-computing/nextarchive)
- [Framework repository catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Related modules and repositories (design references; not proof of runtime integration):**

- [NextDocs](https://github.com/human-centered-computing/nextdocs) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextDocs/README.md)
- [NextStorage](https://github.com/human-centered-computing/nextstorage) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextStorage/README.md)
- [NextSearch](https://github.com/human-centered-computing/nextsearch) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextSearch/README.md)
- [NextAudit](https://github.com/human-centered-computing/nextaudit) · [Framework specification](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.md)

## Purpose

NextArchive is the NextLife application workspace for retention, archiving, retrieval, and lifecycle management for records.

## Design and acceptance criteria (proposed)

Define retention schedules, access and deletion rules before preserving records; retain provenance without storing unnecessary personal data.

## Architecture

Application-specific configuration, interfaces, and integrations belong here. Shared open-source Core components should remain independently versioned and be referenced through the central [Core catalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md), rather than copied into this module.

## Existing work

The personal NextLife repository contains an [existing NextArchive app workspace](https://github.com/muratdelen/NextLife/tree/main/apps/NextArchive). It is a reference for later assessment and migration; **its source code and configuration have not been copied here**. Review dependencies, licenses, privacy, and secrets before any migration.

**Status:** Documentation scaffold only; this repository does not yet contain the migrated application implementation.

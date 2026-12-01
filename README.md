# InfiniSkin

Planned Android application for creating, editing, and previewing InfiniForge themes.

**Status: planned, documentation only.** There is no implementation, public API,
build, published artifact, or installable application yet. No new theme format or format expansion has been selected yet.

## Scope

Theme authoring UI, previews, editable theme documents, and import/export workflows.

Shared theme parsing, rendering, and consumer APIs remain in their owning libraries (currently libinfiniui). Canonical icon sources remain in infini-icon-theme.

## Repository boundaries

This is an independently installable application. It will own its UI, lifecycle,
permissions, settings, and theme documents. File selection, source resolution,
URI grants, and Save/Save as must use libinfiniselect. InfiniFolder is optional;
the library owns fallback selection. Do not launch SAF pickers directly or add
a competing storage browser. Theme consumers remain independent applications.

Third-party integrations should use app/library-owned adapters and supported
public APIs. Keep upstream dependencies unmodified at pinned revisions; a fork
is not the default extension mechanism.

## Development and build status

No build command is available yet. Git is sufficient to work with the current
documentation. Document the selected language, toolchain, SDK prerequisites,
exact dependency pins, and standalone build command when source modules are added.
No build or device behavior is claimed by this scaffold.

## First milestones

1. Define the initial theme document and preview workflow against existing shared theme APIs.
2. Add a standalone Android application build and entry point.
3. Use pinned libinfiniselect APIs for all file selection, source access, grants, Save, and Save as.

## Documentation

- [Framework integration and planned toolchain](docs/framework.md)
- [Architecture and ownership](docs/architecture.md)
- [Documentation index](docs/README.md)
- [Ecosystem map](docs/ECOSYSTEM.md)
- [Development guidance](AGENTS.md)

Original project content is MIT licensed; see [LICENSE.md](LICENSE.md).
Third-party dependencies and assets retain their own licenses.

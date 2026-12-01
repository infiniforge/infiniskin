# InfiniSkin architecture

## Current state

Planned project with documentation only. There are no source modules, public
API commitments, runtime protocols, pinned dependencies, or build outputs yet.

## Ownership

Theme authoring UI, previews, editable theme documents, and import/export workflows.

Shared theme parsing, rendering, and consumer APIs remain in their owning libraries (currently libinfiniui). Canonical icon sources remain in infini-icon-theme.

InfiniSkin owns theme editing and preview workflows. It consumes shared parsing
and rendering through pinned library APIs, rather than copying those engines or
embedding sibling app source. Existing theme/profile/palette hooks are potential
integration points; their existence does not promise new theme-format features.
Theme import/export and editable documents use libinfiniselect's selection,
source, grant, and Save/Save as workflows. Each consumer remains responsible for
applying a theme to its own UI through documented contracts; InfiniSkin does not
write another application's private preferences or files.

## Implementation gate

Before adding modules, define the first concrete use case, language/toolchain,
public boundaries, dependency revisions, and standalone build command. Record
actual validation separately from planned functionality. Extend third-party
libraries in our own adapters, configuration, or build scripts; keep their pinned
checkouts unchanged. Document interface limitations before proposing a fork.

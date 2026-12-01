# InfiniSkin development guidance

Read README.md and docs/architecture.md before changing source or scope. This
repository is currently a documentation scaffold; do not claim implemented
behavior, a stable API, format support, or a successful build without evidence.

Theme authoring UI, previews, editable theme documents, and import/export workflows.

Shared theme parsing, rendering, and consumer APIs remain in their owning libraries (currently libinfiniui). Canonical icon sources remain in infini-icon-theme.

Keep this repository independently buildable when implementation is introduced.
Use explicit pinned library dependencies and public contracts; do not import a
sibling app's source, build outputs, or private data. Keep third-party checkouts
unmodified and implement integration in our own adapters or build configuration.

All file selection, source resolution, URI grants, and save destinations must
use libinfiniselect. Keep InfiniFolder optional and leave fallback SAF handling
inside the library. Shared theme engines and canonical assets stay in their
owning library and asset repositories.

Update the documentation index with new guides. Add build prerequisites and a
standalone command when modules exist. Keep dependency versions and protocol
versions distinct, and preserve dependency licenses and attribution.

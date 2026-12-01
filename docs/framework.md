# Framework integration

## Place in the InfiniForge framework

InfiniForge is a collection of independent Android applications, reusable
libraries, and canonical assets. A library is a linked dependency with a public
API, not an application. Applications own their entry points, UI, lifecycle,
permissions, settings, and user data. No component may depend on a sibling app's
source or build output. The [ecosystem map](ECOSYSTEM.md) records the component
inventory; concrete pins belong in each consumer's build and lock files.

Third-party SDKs and engines should remain unchanged at their upstream pins.
Implement integration in our own adapters and build configuration. Optional
backends need explicit capability and failure results rather than pretending
unsupported behavior works.

## Skin's boundary

InfiniSkin is the planned theming application. It owns editable theme documents,
editing controls, preview sessions, import/export and user-facing errors.
Consumers remain independent applications and apply themes through their own
documented integration. Skin does not edit another app's private data.

| Existing suite owner | Relationship to Skin | Dependency status |
| --- | --- | --- |
| libinfiniui | Shared theme/icon loading and rendering contracts | Planned integration; not pinned yet |
| infini-icon-theme | Canonical icon artwork, category/place images and badges | Existing asset owner; not copied into this scaffold |
| libinfiniselect | Open, source resolution, grants, Save and Save as | Required when document workflows are implemented |
| Other theme consumers | Import or apply exported themes through public contracts | No dependency on those apps' source |

## Planned editing workflow

1. Open a supported theme through libinfiniselect, preserving its authoritative
   identity separately from any temporary content URI.
2. Parse and preview through the owning shared library's public contract.
3. Keep edits in Skin-owned document state and make unsupported fields explicit.
4. Save to the original supported destination or use Save as for a different
   name or location, through libinfiniselect's shared workflow.
5. Export a documented package that each independent consumer may import.

These steps are planned behavior, not available screens or implemented APIs.
Existing folder overlays, raw category art, side badges, palette/profile hooks,
and appearance hooks are integration context. New dark/light variants, palette
semantics or theme-format features require a documented versioned contract;
creating this app does not implement or change that format.

## Toolchain and standalone work

The intended implementation is a standalone Android app using the suite's
Kotlin/Gradle conventions. Choose and document the application ID, SDK targets,
JDK, wrapper checksum, exact shared-library pins, and build command before adding
modules. The suite commonly uses JDK 17 or 21 and SDK platform 36, but this
scaffold has no configured Android target, manifest, Gradle root or APK.

Skin should remain useful without InfiniFolder: libinfiniselect owns selection
fallbacks. Shared library APIs and theme assets must be declared dependencies,
never absolute workspace paths or another app's build output. User documents
and drafts belong to Skin; exports do not authorize cross-app private writes.

## License and validation

Original project content is covered by [the scoped MIT license](../LICENSE.md).
That grant does not relicense future third-party providers, engines, models,
voices, fonts or artwork. Record their notices and distribution conditions with
the dependency pins before bundling them.

Only documentation and inventory validation apply to the current repository.
There are no implementation test results, device checks or supported backends
to infer from the existence of these files.

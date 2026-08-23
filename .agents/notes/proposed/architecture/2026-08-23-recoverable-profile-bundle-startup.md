# Agent Note: Recoverable profile-bundle startup

Status: proposed

English | [中文](2026-08-23-recoverable-profile-bundle-startup.zh.md)

## Problem

The Host and browser currently make startup an all-or-nothing Loader verdict. One out-of-tree bundle that no longer matches the installed DSH release can reject a Host row or a client row, and the same global verdict then prevents the Web application shell from mounting. This is especially damaging after a user-initiated DSH upgrade: the user discovers the incompatibility only after the new runtime starts, but the failed plugin can also remove the settings and plugin-management UI needed to diagnose or remove it.

Treating first-party packages as required and third-party packages as optional would encode publisher privilege instead of deployment intent. A custom profile may require an external authentication or storage bundle, while a shipped feature may be deliberately removable. The policy therefore belongs to profile composition, the same owner that selects and orders bundle layers.

## Proposal

`dsh.profile.bundles` remains the one ordered layer list. Its optional `recoverableBundles` subset selects failure handling. An explicit list is authoritative; when a legacy profile omits it, dependency-managed bundles default recoverable and installation-owned bundles remain required. A newly installed out-of-tree bundle is added to the subset by `dsh plugin add`. A bundle cannot declare itself recoverable or required. An unlisted recoverable name is invalid configuration and fails before tree startup.

Host startup applies each bundle patch layer as a separate update of the root Include. The Include and Loader already reconcile updates transactionally. A required layer rejection propagates through the existing fail-loud path and disposes the root. A recoverable layer rejection keeps the preceding committed tree, records a structured bundle fault, and continues with later layers. Live user-patch recomposition uses only accepted bundle patches, so an isolated layer is not silently retried by the next file change.

Rows inserted by an accepted bundle carry their profile-owned startup provenance. The Host client-module composer projects only the recoverable mark into `window.__DSH_BOOT__`; absence still means required. Browser boot contains an import, activation, or dependency-wait failure for those marked rows, records it through `AppWebEntry.faults()` and the console, and mounts the required UI renderer. Required client rows retain the existing all-or-nothing verdict.

This preserves “everything is a plugin”: the application shell, Loader, graph composer, UI renderer, feature packages, and recovery behavior remain plugins or composition machinery over plugins. The distinction is not plugin versus core. It is required versus recoverable membership selected by the profile that assembles one application.

## Prototype evidence

The Host tests mount a required base layer, attempt a recoverable layer whose plugin registers a disposer and then throws, and mount a later required layer. They verify the failed row is absent, its disposer ran, both required services remain active, and the fault names the bundle. A companion test verifies a required rejection disposes the preceding tree. Browser tests verify a recoverable client apply failure still reaches `uiRenderer.mount`, while an unmarked failure keeps the boot page in its fatal state. Manifest and node-half tests validate the wire field and its Host-to-browser projection.

## Acceptance criteria

- A recoverable Host layer rejection restores the previous tree, runs failed-plugin cleanup, records the bundle fault, and permits later required layers to activate.
- A required Host layer rejection remains fatal and disposes every previously activated layer.
- A recoverable client row failure records a diagnostic and still mounts the required UI renderer; an unmarked row failure remains fatal.
- A rejected layer is absent from live user-patch recomposition, and required remains the default when no policy is present.

## Risks

Layer-by-layer startup performs more Loader reconciliations than one flattened mount, so startup cost and lifecycle event volume increase with the number of bundles. Row provenance stored on Loader options is visible to generic configuration tooling and must remain serialization-safe. A recoverable provider can still be effectively required when a required consumer depends on it; the consumer then remains fatal, which is correct but may produce two diagnostics. Policy drift during HMR must not erase the recoverable mark before a new browser graph is composed.

## Deferred work

This prototype does not define an in-product recovery center, persistence across restarts, automatic compatibility preflight, or update rollback. It annotates rows inserted by a bundle; a production design must also define ownership when a recoverable layer modifies a row introduced by an earlier required layer. Client containment is local to one browser boot and does not unload the bundle's healthy Host half. Fault schemas and user controls should be designed before this becomes a stable public profile format.

## Alternatives considered

- **Catch every plugin error and continue:** rejected because a required provider can leave consumers pending and produce a misleading half-application.
- **Let each plugin declare itself optional:** rejected because the failing package cannot be trusted to decide whether this deployment depends on it.
- **Hardcode official packages as required:** rejected because publisher identity does not express profile intent and contradicts open composition.
- **Disable a failed row after the whole tree mounts:** rejected because a bundle patch may change several rows; the unit of rollback must be the layer transaction.

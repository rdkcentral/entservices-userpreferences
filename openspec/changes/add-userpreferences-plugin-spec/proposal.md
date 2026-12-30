# Proposal

## Why

The `org.rdk.UserPreferences` plugin has no OpenSpec specification. Its behavior (legacy UI language API, one-time migration, file/UserSettings synchronization) is only documented in code and prose docs, so there is no durable contract to review changes against.

## What Changes

- Add a baseline spec describing the intended behavior of the UserPreferences plugin: `getUILanguage`/`setUILanguage`, language format conversion, startup migration, notification-driven file sync, and lifecycle.
- No code changes.

## Capabilities

### New Capabilities
- `userpreferences-plugin`: Backward-compatible UI language preference API backed by the UserSettings plugin, including format conversion, legacy file migration and synchronization, and plugin lifecycle.

### Modified Capabilities

## Impact

- Documentation only: adds `openspec/specs/userpreferences-plugin/spec.md` once synced.
- Reference code: `plugin/UserPreferences.cpp`, `plugin/UserPreferences.h`.
- Known defects in current code (missing interface release on missing param, repeated notification registration, README parameter name mismatch) are intentionally excluded from the spec.

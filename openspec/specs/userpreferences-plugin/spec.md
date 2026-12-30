# userpreferences-plugin Specification

## Purpose

Provides the legacy `org.rdk.UserPreferences` UI language API for existing clients while storing the language in the UserSettings plugin, and keeps the legacy `/opt/user_preferences.conf` file consistent with it.

## Overview

Scope: the `getUILanguage`/`setUILanguage` API, language format conversion, one-time migration, file synchronization on UserSettings notifications, and plugin activation/deactivation. The Purpose section is kept because `openspec validate` requires it.

## Description

The `org.rdk.UserPreferences` plugin has no storage of its own for the UI language. Legacy clients keep using `getUILanguage` and `setUILanguage` with the `<COUNTRY>_<language>` format (for example `US_en`), while the plugin translates to and from the `<language>-<COUNTRY>` presentation language format (for example `en-US`) held by the `org.rdk.UserSettings` plugin. The legacy `/opt/user_preferences.conf` file is migrated once from or to UserSettings and then kept in sync through UserSettings change notifications.

## Requirements

### Requirement: Get UI language
The plugin SHALL expose a `getUILanguage` JSON-RPC method that returns the current UI language in `<COUNTRY>_<language>` format (for example `US_en`) as `ui_language`, derived from the UserSettings presentation language.

#### Scenario: Language available
- **WHEN** a client calls `getUILanguage` and UserSettings holds presentation language `en-US`
- **THEN** the response contains `"ui_language":"US_en"` and `"success":true`

#### Scenario: UserSettings returns an error
- **WHEN** a client calls `getUILanguage` and UserSettings fails to return the presentation language
- **THEN** the response contains `"success":false` and no `ui_language`

#### Scenario: Stored language is malformed
- **WHEN** a client calls `getUILanguage` and the presentation language is not in `<language>-<COUNTRY>` format
- **THEN** the response contains `"success":false` and no `ui_language`

### Requirement: Set UI language
The plugin SHALL expose a `setUILanguage` JSON-RPC method that takes `ui_language` in `<COUNTRY>_<language>` format and stores it in UserSettings as the presentation language in `<language>-<COUNTRY>` format.

#### Scenario: Valid language
- **WHEN** a client calls `setUILanguage` with `{"ui_language":"CA_fr"}`
- **THEN** UserSettings presentation language is set to `fr-CA`, the response is `{"success":true}`, and a following `getUILanguage` returns `CA_fr`

#### Scenario: Missing parameter
- **WHEN** a client calls `setUILanguage` with `{}`
- **THEN** the response contains `"success":false` and no presentation language is changed

#### Scenario: UserSettings rejects the value
- **WHEN** UserSettings returns an error for the new presentation language
- **THEN** the response contains `"success":false`

### Requirement: UI language format validation
The plugin SHALL accept a UI language only if it is exactly 5 characters with `_` as the third character, and SHALL accept a presentation language only if it is exactly 5 characters with `-` as the third character. Country and language codes are not otherwise validated.

#### Scenario: Wrong separator
- **WHEN** `setUILanguage` is called with `US-en`
- **THEN** the response contains `"success":false` and UserSettings is not modified

#### Scenario: Wrong length
- **WHEN** `setUILanguage` is called with `USA_en`
- **THEN** the response contains `"success":false` and UserSettings is not modified

### Requirement: Format conversion
The plugin SHALL convert between UI format `<COUNTRY>_<language>` and presentation format `<language>-<COUNTRY>` by swapping the two codes and replacing the separator, without changing letter case.

#### Scenario: UI to presentation
- **WHEN** the UI language `US_en` is converted
- **THEN** the presentation language is `en-US`

#### Scenario: Presentation to UI
- **WHEN** the presentation language `fr-CA` is converted
- **THEN** the UI language is `CA_fr`

### Requirement: UserSettings dependency
The plugin SHALL read and write the language only through the `org.rdk.UserSettings` plugin and SHALL fail API calls when that plugin is unavailable.

#### Scenario: UserSettings unavailable at call time
- **WHEN** `getUILanguage` or `setUILanguage` is called and `org.rdk.UserSettings` cannot be reached
- **THEN** the response contains `"success":false`

### Requirement: Migration when required
When UserSettings reports that the presentation language requires migration, the plugin SHALL seed the missing side from the other: an existing `/opt/user_preferences.conf` is converted and written to UserSettings; a missing file is created from the UserSettings value.

#### Scenario: Legacy file exists
- **WHEN** migration is required and the file holds `ui_language=US_en` in group `General`
- **THEN** UserSettings presentation language is set to `en-US`

#### Scenario: Legacy file missing
- **WHEN** migration is required, the file does not exist, and UserSettings holds `en-US`
- **THEN** the file is created with `ui_language=US_en` in group `General`

#### Scenario: Legacy file content unusable
- **WHEN** migration is required and the file exists but has no valid `ui_language` value
- **THEN** UserSettings is not modified and migration is treated as completed

### Requirement: Resynchronization when migration not required
When UserSettings reports that no migration is required, the plugin SHALL overwrite `/opt/user_preferences.conf` with the UserSettings presentation language converted to UI format, so UserSettings is the source of truth.

#### Scenario: File differs from UserSettings
- **WHEN** migration is not required, UserSettings holds `fr-CA`, and the file holds `US_en`
- **THEN** the file is rewritten with `ui_language=CA_fr`

### Requirement: Migration runs once and is retried on failure
The plugin SHALL run migration once per activation. If migration cannot complete (for example the migration state cannot be read, or writing to UserSettings fails), the plugin SHALL retry it on the next `getUILanguage` or `setUILanguage` call and that call SHALL return `"success":false` while it still fails.

#### Scenario: Migration failed at startup
- **WHEN** migration failed during activation and a client calls `getUILanguage`
- **THEN** migration is attempted again before the language is read

#### Scenario: Migration still failing
- **WHEN** migration fails during a `setUILanguage` call
- **THEN** the response contains `"success":false` and the language is not changed

### Requirement: File sync on language change
The plugin SHALL subscribe to UserSettings presentation language change notifications and, on each valid change, write the new language in UI format to `ui_language` in group `General` of `/opt/user_preferences.conf`.

#### Scenario: Change via setUILanguage
- **WHEN** `setUILanguage` succeeds with `CA_fr`
- **THEN** the file ends up containing `ui_language=CA_fr`

#### Scenario: Change by another UserSettings client
- **WHEN** another client sets the UserSettings presentation language to `de-DE`
- **THEN** the file is updated to `ui_language=DE_de`

#### Scenario: Unchanged language
- **WHEN** a notification carries the language already written to the file
- **THEN** the file is not rewritten

#### Scenario: Malformed notification value
- **WHEN** a notification carries a presentation language not in `<language>-<COUNTRY>` format
- **THEN** the file is left unchanged

### Requirement: Other settings changes ignored
The plugin SHALL ignore all UserSettings change notifications other than presentation language.

#### Scenario: Unrelated setting changes
- **WHEN** UserSettings reports a change to captions, voice guidance, or any other non-language setting
- **THEN** the plugin takes no action and `/opt/user_preferences.conf` is unchanged

### Requirement: Initialization
On activation the plugin SHALL obtain `org.rdk.UserSettings`, retrying up to 5 times at 1 second intervals, then run migration and subscribe to presentation language notifications. If UserSettings cannot be obtained, activation SHALL fail with a non-empty error string.

#### Scenario: UserSettings available late
- **WHEN** UserSettings becomes available on the third attempt
- **THEN** activation continues with migration and subscription and returns an empty string

#### Scenario: UserSettings never available
- **WHEN** UserSettings is unavailable for all 5 attempts
- **THEN** activation returns a non-empty error string

### Requirement: Deinitialization
On deactivation the plugin SHALL unsubscribe from UserSettings notifications and release all references it holds, including when UserSettings is no longer available.

#### Scenario: Normal deactivation
- **WHEN** the plugin is deactivated while UserSettings is available
- **THEN** it unregisters its notification sink and releases the shell and UserSettings references

#### Scenario: UserSettings gone at deactivation
- **WHEN** the plugin is deactivated and UserSettings cannot be obtained
- **THEN** it still releases the shell reference without error

### Requirement: Fixed storage location
The plugin SHALL read and write the legacy file only at `/opt/user_preferences.conf`, group `General`, key `ui_language`. A client-supplied value SHALL be stored only as the value of that key and SHALL NOT influence the file path, group, or key.

#### Scenario: Arbitrary client value
- **WHEN** a client calls `setUILanguage` with any value
- **THEN** the only file written is `/opt/user_preferences.conf` and the value appears only as `ui_language` in group `General`

## Architecture / Design

- The plugin is a Thunder JSON-RPC plugin that holds no UI language state of its own beyond the legacy file; `org.rdk.UserSettings` is the source of truth.
- The plugin registers a notification sink with UserSettings to receive presentation language changes and mirrors them into `/opt/user_preferences.conf`.
- Migration runs at activation and, if it did not complete, lazily on the first API call.

### Component diagram

```
  Client (legacy app)
        |  JSON-RPC: getUILanguage / setUILanguage
        v
  +--------------------------------------------------------+
  | org.rdk.UserPreferences                                |
  |                                                        |
  |  [JSON-RPC interface] --> [Format conversion]          |
  |          |                                             |
  |          v                                             |
  |  [Migration manager] <--> [File persistence]           |
  |          ^                  /opt/user_preferences.conf |
  |          |                          ^                  |
  |  [Notification handler] ------------+                  |
  +----------|----------------------|--------------------+
             | IUserSettings         | IUserSettings
             | notifications         | get/set, migration state
             v                       v
  +--------------------------------------------------------+
  | org.rdk.UserSettings (source of truth)                 |
  +--------------------------------------------------------+
```

### Component to code mapping

| Component | Responsibility | Code |
|---|---|---|
| JSON-RPC interface | Registers and serves `getUILanguage`, `setUILanguage` | `UserPreferences::UserPreferences`, `UserPreferences::getUILanguage`, `UserPreferences::setUILanguage` |
| Format conversion | `<COUNTRY>_<language>` to and from `<language>-<COUNTRY>` | `UserPreferences::ConvertToUserSettingsFormat`, `UserPreferences::ConvertToUserPrefsFormat` |
| Migration manager | Startup and lazy migration between file and UserSettings | `UserPreferences::PerformMigration` |
| File persistence | Reads and writes `/opt/user_preferences.conf` (GLib key file) | `UserPreferences::PerformMigration`, `UserPreferences::getUILanguage`, `UserPreferences::OnPresentationLanguageChanged` |
| Notification handler | Receives UserSettings notifications; syncs the file; ignores other settings | `UserPreferences::Notification` (all handlers), `UserPreferences::OnPresentationLanguageChanged` |
| Lifecycle | Activation, retry for UserSettings, deactivation | `UserPreferences::Initialize`, `UserPreferences::Deinitialize`, `UserPreferences::Information`, destructor |
| Module registration | Thunder module name | `plugin/Module.cpp`, `plugin/Module.h` |

## External Interfaces

- JSON-RPC (callsign `org.rdk.UserPreferences`, version 1):
    - `getUILanguage` - no parameters; returns `ui_language` and `success`.
    - `setUILanguage` - parameter `ui_language` (`<COUNTRY>_<language>`); returns `success`.
- Dependency: `org.rdk.UserSettings` (presentation language get/set, change notifications, migration state).
- Legacy file: `/opt/user_preferences.conf`, group `General`, key `ui_language`.

| Method | Input | Output | Failure response |
|---|---|---|---|
| `getUILanguage` | none | `ui_language`: string (5 chars, `CC_ll`); `success`: boolean | `{"success":false}` without `ui_language` |
| `setUILanguage` | `ui_language`: string (5 chars, `CC_ll`), required | `success`: boolean | `{"success":false}` |

- Failure is reported through `"success":false` in the response body; the JSON-RPC transport call itself still completes with no transport error.
- Examples:
    - Request `{"jsonrpc":"2.0","id":3,"method":"org.rdk.UserPreferences.1.setUILanguage","params":{"ui_language":"CA_fr"}}` returns `{"success":true}`.
    - Request `{"jsonrpc":"2.0","id":3,"method":"org.rdk.UserPreferences.1.getUILanguage","params":{}}` returns `{"ui_language":"CA_fr","success":true}`.

## Performance

Documented targets (source: `PRODUCT.md`; not yet verified by automated tests, see Open Queries):

| Operation | Target |
|---|---|
| `getUILanguage` | under 5 ms |
| `setUILanguage` | under 20 ms |
| Migration (one-time) | under 100 ms |
| Notification propagation | under 10 ms |

- File I/O happens only when the language changes (see "File sync on language change").
- No network use; local IPC only.
- The activation retry policy (5 attempts, 1 second apart) is specified in "Initialization".

## Security

- Threat analysis:

| Threat | Mitigation |
|---|---|
| Malformed or hostile `ui_language` value | Strict format validation ("UI language format validation"); value stored only as a key value ("Fixed storage location") |
| Client controls where the plugin writes | File path, group and key are fixed ("Fixed storage location") |
| Tampering with `/opt/user_preferences.conf` | Relies on OS file permissions; UserSettings is the source of truth and the file is rewritten from it ("Resynchronization when migration not required") |
| Unauthorized JSON-RPC caller | Out of scope for the plugin; access control is provided by the Thunder framework, and the plugin assumes a trusted environment |
| UserSettings unavailable or failing | Calls fail with `"success":false` ("UserSettings dependency") |
| Excessive file writes from repeated sets | File is rewritten only when the language changes |

- Security requirements: "UI language format validation", "Fixed storage location", "UserSettings dependency".
- Validation: L1 test `paramsMissing` checks rejection of a missing parameter; negative-format tests are not yet present (see Open Queries).

## Versioning & Compatibility

- Versioning scheme: the plugin API version uses `Major.Minor.Patch` (currently 1.0.0) and the JSON-RPC callsign carries the major version (`org.rdk.UserPreferences.1`). A breaking change to method names, parameters or value formats requires a new major version. Changes are recorded in `CHANGELOG.md`.
- Backward compatibility with legacy clients: the `getUILanguage`/`setUILanguage` method names, the `ui_language` parameter, and the `<COUNTRY>_<language>` value format are preserved.
- Migration path: legacy `/opt/user_preferences.conf` is migrated to or from UserSettings as described in "Migration when required".

## Conformance Testing & Validation

- Unit (L1) tests cover registered methods, missing-parameter handling, `getUILanguage`, and a `setUILanguage`/`getUILanguage` round trip.
- L2 test covers a get/set language round trip across UserSettings and UserPreferences, including the UserSettings change notification.
- How to run: see `Tests/README.md` (L1, L2 and L2-OOP jobs through `.github/workflows/tests-trigger.yml`).
- Requirement to test mapping:

| Requirement | Test |
|---|---|
| Get UI language | L1 `getUILanguage`, L2 `UserPreferencesGetSetLanguage` |
| Set UI language | L1 `setUILanguage`, `paramsMissing`; L2 `UserPreferencesGetSetLanguage` |
| File sync on language change | L2 `UserPreferencesGetSetLanguage` (notification path only) |
| All other requirements | Not yet covered (see Open Queries) |

## Covered Code
- plugin/UserPreferences.cpp:
    - UserPreferences::UserPreferences
    - UserPreferences::~UserPreferences
    - UserPreferences::Initialize
    - UserPreferences::Deinitialize
    - UserPreferences::Information
    - UserPreferences::getUILanguage
    - UserPreferences::setUILanguage
    - UserPreferences::ConvertToUserSettingsFormat
    - UserPreferences::ConvertToUserPrefsFormat
    - UserPreferences::PerformMigration
    - UserPreferences::OnPresentationLanguageChanged
    - UserPreferences::Notification::OnPresentationLanguageChanged
    - UserPreferences::Notification::OnAudioDescriptionChanged (no-op)
    - UserPreferences::Notification::OnPreferredAudioLanguagesChanged (no-op)
    - UserPreferences::Notification::OnCaptionsChanged (no-op)
    - UserPreferences::Notification::OnPreferredCaptionsLanguagesChanged (no-op)
    - UserPreferences::Notification::OnPreferredClosedCaptionServiceChanged (no-op)
    - UserPreferences::Notification::OnPinControlChanged (no-op)
    - UserPreferences::Notification::OnViewingRestrictionsChanged (no-op)
    - UserPreferences::Notification::OnViewingRestrictionsWindowChanged (no-op)
    - UserPreferences::Notification::OnLiveWatershedChanged (no-op)
    - UserPreferences::Notification::OnPlaybackWatershedChanged (no-op)
    - UserPreferences::Notification::OnBlockNotRatedContentChanged (no-op)
    - UserPreferences::Notification::OnPinOnPurchaseChanged (no-op)
    - UserPreferences::Notification::OnHighContrastChanged (no-op)
    - UserPreferences::Notification::OnVoiceGuidanceChanged (no-op)
    - UserPreferences::Notification::OnVoiceGuidanceRateChanged (no-op)
    - UserPreferences::Notification::OnVoiceGuidanceHintsChanged (no-op)
- plugin/UserPreferences.h:
    - UserPreferences (class declaration)
    - UserPreferences::Notification
    - UserPreferences::Notification::Notification
    - UserPreferences::Notification::~Notification
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION (module registration, no methods)
- plugin/Module.h:
    - Module name and include definitions (no methods)
- Tests/L1Tests/tests/test_UserPreferences.cpp:
    - UserPreferencesTest::UserPreferencesTest
    - UserPreferencesTest::~UserPreferencesTest
    - UserPreferencesTest.registeredMethods
    - UserPreferencesTest.paramsMissing
    - UserPreferencesTest.getUILanguage
    - UserPreferencesTest.setUILanguage
- Tests/L1Tests/tests/test_UtilsFile.cpp:
    - UtilsFileTest.createFolder_createFile_moveFile_verifyFile (file utility used by the plugin tests)
- Tests/L2Tests/tests/UserPreferences_L2Test.cpp:
    - AsyncHandlerMock::AsyncHandlerMock
    - UserpreferencesTest::UserpreferencesTest
    - UserpreferencesTest::~UserpreferencesTest
    - UserpreferencesTest::onPresentationLanguageChanged
    - UserpreferencesTest::WaitForRequestStatus
    - MatchRequestStatusString (gmock matcher)
    - UserpreferencesTest.UserPreferencesGetSetLanguage

---

## Open Queries
- `plugin/README.md` examples use a `language` parameter with values such as `UP_LANG1`, but the code requires `ui_language` in `<COUNTRY>_<language>` format. Should the README be corrected? (Not changed here; source files are out of scope.)
- Known defects in `plugin/UserPreferences.cpp` are intentionally excluded from the requirements: `setUILanguage` returns on a missing `ui_language` without releasing the UserSettings interface, and both methods call `Register` on every call.
- Plugin configuration (callsign `org.rdk.UserPreferences`, `autostart` false, precondition `Platform`, configurable startup order) was left out of the original scope. Should it be added as requirements?
- It is unspecified whether activation should still succeed when migration fails at startup (current code ignores the migration result in `Initialize`).
- The performance targets come from `PRODUCT.md` and are not measured by any test. Should they become normative requirements with automated checks?
- No test coverage exists for migration, file sync (other than the L2 notification path), format validation, fixed storage location, or initialization retry scenarios.
- Security: should an automated negative test (malformed `ui_language`) be added?

## References
- openspec/changes/add-userpreferences-plugin-spec/proposal.md
- PRODUCT.md
- ARCHITECTURE.md
- plugin/README.md

## Change History
- [2026-12-23] - openspec (add-userpreferences-plugin-spec) - Initial baseline spec created.
- [2026-12-23] - openspec-templater - Restructured to match spec template.
- [2026-12-23] - openspec-coverage follow-up - Added component diagram and mapping, interface types and examples, security analysis and fixed storage requirement, performance targets, versioning scheme, test mapping, and named test and inline methods in Covered Code.

# Spec Delta

## Purpose

Provides the legacy `org.rdk.UserPreferences` UI language API for existing clients while storing the language in the UserSettings plugin, and keeps the legacy `/opt/user_preferences.conf` file consistent with it.

## ADDED Requirements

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

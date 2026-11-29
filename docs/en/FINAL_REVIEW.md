# Final review

## Fixed
- composer.json: php constraint `>=5.5.0` -> `^8.3` (required by Silverstripe 6).

## ⚠️ Upgrade work still to do
- _config/database.legacy.yml: unresolved `START REPLACEMENT` marker (DatabaseAdmin -> DbBuild); verify the `classname_value_remapping` config class exists in SS6, then remove the marker/duplicate block.
- src/GoogleInterface.php: `config()` overrides Google_Client/Injector-style config naming and reads config from `GoogleCalendarInterface::class` while private statics live on GoogleInterface; check it still works. Also `google/apiclient ^2.0` uses legacy `Google_*` class aliases; verify against installed version.
- src/GoogleCalendarInterface.php: `updateCalendarEvent` sets location from `description` (existing bug, not changed).

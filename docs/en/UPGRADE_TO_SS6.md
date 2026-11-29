# Upgrade to Silverstripe CMS 6

## Requirements

⚠️ BREAKING CHANGE: Update `composer.json` constraints:

- `php`: `>=5.5.0` → `^8.3`
- `silverstripe/recipe-cms`: `^4.0 || ^5.0` → `^6.0`

Projects on Silverstripe 4/5 or PHP < 8.3 must stay on the previous module release.

`extra` was changed from `[]` to `{}` (valid JSON object). No action needed.

🚨 **CRITICAL REVIEW REQUIRED: `google/apiclient` is still constrained to `^2.0`. This version uses legacy `Google_*` class aliases. Verify against the version actually installed and update the constraint and any `Google_*` references if needed.**

## Config

⚠️ BREAKING CHANGE: `SilverStripe\ORM\DatabaseAdmin` was removed in SS6. The `classname_value_remapping` config (mapping `GoogleInterface` and `GoogleCalendarInterface` to their namespaced classes) must now target a new class.

- Replace `SilverStripe\ORM\DatabaseAdmin` with `SilverStripe\Dev\DbBuild` in `_config/database.legacy.yml`.
- A new root-level `database.legacy.yml` targets `SilverStripe\Dev\Command\DbBuild` instead.

🚨 **CRITICAL REVIEW REQUIRED: The two config files are inconsistent and the upgrade is incomplete.**

- 🚨 **`_config/database.legacy.yml` still contains an unresolved `@@@@ START REPLACEMENT @@@@` marker comment block. Remove it once resolved.**
- 🚨 **The class name differs between the two files (`SilverStripe\Dev\DbBuild` vs `SilverStripe\Dev\Command\DbBuild`). Confirm which one exposes `classname_value_remapping` in SS6, keep a single block, and delete the other.**
- 🚨 **The new `database.legacy.yml` is in the module root, not in `_config/`, so Silverstripe will not load it. Move it to `_config/` or delete it.**

## Known issues to review manually

🚨 **`src/GoogleInterface.php`: `config()` reads config from `GoogleCalendarInterface::class` while the private statics are declared on `GoogleInterface`. Check that configuration is still picked up correctly under SS6.**

🚨 **`src/GoogleCalendarInterface.php`: `updateCalendarEvent` sets the event location from `description`. This is a pre-existing bug and was not fixed.**

## Other

- `.agents/` was added to `.gitignore`. No action needed.

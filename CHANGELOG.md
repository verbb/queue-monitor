# Changelog

## 2.0.11 - 2026-12-28

### Fixed
- Fixed the “Retry Interval” setting not being used, so failed jobs were retried after their time limit (five minutes by default) instead of the number of seconds you set.
- Fixed some new jobs starting late when “Auto-Restart Failed Jobs” is on.

## 2.0.10 - 2026-10-07

### Changed
- Require Verbb Base 3.0.20 or later so shared control-panel layouts use the current asset bundle namespace. ([verbb-base#3](https://github.com/verbb/verbb-base/issues/3))

## 2.0.9 - 2026-10-05

### Fixed
- Fixed a medium-severity denial-of-service vulnerability.
- Fixed a low-severity server-side request forgery vulnerability.
- Fixed a low-severity information disclosure vulnerability.

## 2.0.8 - 2026-10-02

### Changed
- Updated the required version of `verbb/base` to 3.0.19.

## 2.0.7 - 2026-09-30

### Changed
- Route plugin settings through the plugin’s authorized settings controller.

## 2.0.6 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.
- Clarified optional PHP configuration with focused examples and linkable setting details.

## 2.0.5 - 2026-09-13

### Changed
- Normalize plugin settings.

## 2.0.4 - 2026-06-05

### Added
- Add stalled queue monitoring with email and webhook notifications.
- Add support for failed queue job notification email addresses that do not need to be Craft users.

## 2.0.3 - 2025-11-06

### Fixed
- Fix plugin overwriting TTR setting for delay.

## 2.0.2 - 2025-07-18

### Changed
- Craft 5 support.

## 2.0.1 - 2025-07-18

### Changed
- Craft 5 support.

## 2.0.0 - 2024-11-10

### Changed
- Now requires Craft 5.0+.

## 1.0.2 - 2025-11-06

### Fixed
- Fix plugin overwriting TTR setting for delay.

## 1.0.1 - 2025-07-18

### Changed
- Update English translations.

## 1.0.0 - 2024-11-10

### Added
- Initial release

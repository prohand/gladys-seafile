# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [1.0.5] - 2026-12-22

- Maintenance release, no functional change.

## [1.0.4] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.3] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.0.2] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.1] - 2026-11-10

### Added

- First version of the Seafile integration: reads a Seafile server over the local network,
  with an API token or a username and password (exchanged for a token shown in Seafile as the
  linked device "Gladys Assistant").
- "Seafile server" device: online, Seafile version, storage used, quota and quota used (when the
  account has a quota), libraries, and the server statistics (users, active users, files, storage,
  connected clients) when the account is a system admin.
- Optional "Seafile library" devices: size and number of files of the libraries the account owns,
  all of them or the ones named in the configuration.
- Scene triggers: server unreachable, server back online, quota threshold crossed, library
  changed, Seafile version changed.
- Scene actions: read the Seafile server now, read a Seafile library.
- "Seafile" dashboard widget: quota gauge, storage, libraries, the largest libraries, server status
  and a "Read now" button.
- "Test the connection" and "List the libraries" buttons in the configuration screen.
- Accept a self-signed certificate (opt-in).
- English, French, German and Spanish: configuration screen, messages, widget and documentation.

[Unreleased]: https://github.com/prohand/gladys-seafile/compare/v1.0.5...HEAD
[1.0.5]: https://github.com/prohand/gladys-seafile/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/prohand/gladys-seafile/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/prohand/gladys-seafile/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-seafile/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-seafile/releases/tag/v1.0.1

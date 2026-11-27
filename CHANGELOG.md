# Changelog

All notable changes to Nandra are listed here. Versions follow [Semantic Versioning](https://semver.org/); each one is
published as a [GitHub Release](https://github.com/RGabGH/nandra-releases/releases) with the installer
`Nandra-Setup.exe` attached.

## [0.2.0] - 2026-11-27

### Added

- Attach files to a request: I/O lists, specs, alarm texts. Excel workbooks (`.xlsx`, `.xlsm`) are read sheet by
  sheet; CSV, TXT, ST, JSON and XML as they are. Up to 5 files per message, 5 MB each.
- *System rules* (your team's standards, for every project) and *Project rules* (for the open project), each from its
  own button in the side bar. Nandra follows them on every request; project rules win over system rules.
- While Nandra works: what it is doing now and every step on the project, large and in view.
- The answer appears as it is written, instead of all at once at the end.

### Changed

- The app interface is in English.
- Licenses are requested by email at support@nandra-ai.com; the license card activates the key you receive.
- Logo: just *Nandra*, without the second line.

## [0.1.1] - 2026-11-27

### Changed

- Compact MCP badge in the side bar, with a warning one day before the license expires.

## [0.1.0] - 2026-11-26

First public release.

### Added

- Chat with Claude about Sysmac Studio projects (NJ/NX controllers, NA HMIs), opened from the Sysmac Studio solutions
  folder or from a `.smc2` archive.
- Reading and explaining projects: structure, tasks, programs, variable usages, alarms (free).
- Changes to Ladder and ST programs, variables, function blocks, NA HMI pages, alarms and multilingual texts (license).
- Change preview in Sysmac terms, consistency checks, automatic backup before every write, and protection against
  saves made in Sysmac Studio in the meantime.
- License card in the app: monthly or yearly plan, checkout through Paddle, activation with one click.

[0.2.0]: https://github.com/RGabGH/nandra-releases/releases/tag/v0.2.0
[0.1.1]: https://github.com/RGabGH/nandra-releases/releases/tag/v0.1.1
[0.1.0]: https://github.com/RGabGH/nandra-releases/releases/tag/v0.1.0

# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1] - 2026-12-20

### Fixed

- `scripts/swiggy-food` runs on the system `python3` when it is 3.9 or newer, so the first
  run downloads nothing. On claude.ai, where package installs can be blocked, `uv` failed to
  fetch its build backend and the tool would not start. `uv` is now only the fallback.

## [0.2.0] - 2026-12-20

### Changed

- The plugin now works in the Claude app and on claude.ai. The CLI wrapper moved from
  `bin/swiggy-food` to `scripts/swiggy-food`, because claude.ai refuses plugins with files
  in `bin/`. The skill runs it by path, so `swiggy-food` is no longer on the Bash `PATH`.
- `plugin.json` declares the hosts the plugin reaches: `www.swiggy.com`,
  `media-assets.swiggy.com`, `nominatim.openstreetmap.org` and `ip-api.com`.

## [0.1.0] - 2026-10-09

### Added

- `food-research` skill, packaged as the `what-to-order` Claude Code plugin. The repository
  is also the plugin's marketplace.
- `swiggy-food` CLI with `locate`, `places`, `search`, `menu`, `near`, `recall`, and
  `cache` commands. The plugin puts it on the Bash `PATH` through `bin/swiggy-food`.
- 90-day response cache and a log of answered questions for `recall`.
- Saved places and the cache in `~/.local/share/swiggy-food/`, so they survive plugin
  updates.
- MIT license.

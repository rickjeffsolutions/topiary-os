# TopiaryOS Changelog

All notable changes to this project will be documented in this file.
Format loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning is... roughly semver. Roughly.

---

## [0.9.4] - 2026-06-13

### Fixed
- **Hedge maze pathfinding**: A* implementation was ignoring diagonal traversal cost when hedge density exceeded `0.72` (the Brennan threshold — see internal doc CR-4401). Nodes at corners were getting weight `1.0` instead of `1.414`. This caused routing loops in mazes wider than 64 units. Fixed. Finally. This has been broken since the October refactor and I kept closing the ticket because I thought it was Pilar's scope. It was not Pilar's scope.
- `ArmatureSensor.poll()` was using a hardcoded threshold of `847` for vibration delta — this was calibrated against a single test rig in 2024-Q2 and has been wrong for every other environment. Threshold is now loaded from `sensor_config.toml`. Default is still 847 for backwards compat, I'm not breaking everyone's deployments at midnight.
- Contractor certification expiry logic: `CertRegistry.is_valid()` was computing days-remaining using UTC but comparing against a local-time boundary. Certs expiring at midnight would flicker between valid/invalid depending on the server timezone. Reported by Tomáš in issue #5521 back in March. Sorry Tomáš.
- Fixed off-by-one in `MazeGrid.edge_passable()` that caused the last column of cells to always be treated as wall. This affected nobody in production apparently but the unit tests were lying about it for months. // 不好意思 past me

### Added
- `SensorProfile` class with named presets (`INDUSTRIAL`, `NURSERY`, `LEGACY_COMPAT`). Should make the threshold situation less cursed going forward.
- Contractor cert expiry now emits a `CERT_EXPIRY_WARNING` event 14 days before expiration. Requested in #5488. Nadia wanted 30 days — I'm doing 14, she can open a PR if she disagrees.
- `MazeSolver.explain()` method that dumps a human-readable path trace. Mostly added this for debugging but it's actually pretty useful, keeping it.
- Basic health endpoint for armature subsystem at `/api/v1/armature/health`. Returns 200 or 503. That's it. Don't ask for more right now.

### Changed
- Bumped `libhedral` dependency from `2.3.1` to `2.4.0`. There are breaking changes in their API that we are *not* exposed to yet but will be by 1.0. Added a TODO in `HedralBridge.java` — someone remind me before the 1.0 freeze.
- `CertRegistry` constructor now accepts an optional `clock` parameter for testability. Tests no longer manipulate system time directly, which was causing flaky CI on Fridays for reasons I still don't fully understand. // viernes malditos

### Notes
- The pathfinding fix changes route output for dense mazes. If you have golden-file tests that assert specific paths, they will break. Update them. This is correct behavior now.
- Still haven't touched the armature firmware update flow. That's #5301 and it scares me. Leaving it for next cycle.

---

## [0.9.3] - 2026-04-29

### Fixed
- Null pointer in `CertRegistry.refresh()` when remote registry was unreachable at startup
- Maze renderer flickering on re-render when node count > 512
- Sensor polling interval was being set to `0` on cold boot if config file was missing — caused a busy-loop that pegged CPU. Oops.

### Added
- Offline mode for cert validation — caches last known state to disk, validates against that if network is down. Ekaterina's idea, works well.

### Changed
- Logging format normalized to ISO8601 everywhere. Was a mix of unix timestamps and locale-formatted strings. A crime.

---

## [0.9.2] - 2026-03-11

### Fixed
- `MazeGrid` constructor throwing on empty input instead of returning an empty grid
- Certification expiry date parsing failed silently on non-US date formats (#5209 — this one was embarrassing)

### Added
- CLI flag `--dry-run` for cert renewal operations
- Armature telemetry export to CSV (basic, but it works)

---

## [0.9.1] - 2026-02-02

### Fixed
- Startup crash when `sensor_config.toml` was present but malformed
- Minor memory leak in pathfinding engine on repeated re-solves of the same maze instance

---

## [0.9.0] - 2026-01-17

Initial tagged release. Not stable. Don't use this in production yet, we're not ready.
Remi said we were ready. Remi was optimistic.

---

<!-- TODO: set up automated changelog generation before 1.0, doing this by hand is going to kill me -->
<!-- last updated manually by hand like an animal — jf, 2026-06-13 ~02:30 -->
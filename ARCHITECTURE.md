# FancyClock Architecture

## Invariants

Each invariant is enforced by a structural test in
[`tests/structural/test_architecture.py`](tests/structural/test_architecture.py);
the build fails when one is violated.

| Invariant | Enforced by |
|---|---|
| Domain imports only a small stdlib whitelist and other domain code | `test_domain_is_pure` |
| Domain never reads the wall clock | `test_domain_never_reads_the_wall_clock` |
| Application depends on domain and application only | `test_application_depends_on_domain_only` |
| Infrastructure never imports the UI | `test_infrastructure_never_imports_ui` |
| UI is a client of the application layer only | `test_ui_never_imports_infrastructure` |
| Only the composition root wires infrastructure | `test_composition_root_is_the_only_infrastructure_consumer` |
| No module exceeds 400 lines, across the application package, the setup program and the tests (delivery scripts exempt) | `test_no_module_exceeds_the_line_limit` |
| No module sits in the danger band just under that cap | `test_no_module_sits_in_the_danger_band` |
| Every locale carries every reference key, so none relies on the English fallback | `test_every_locale_carries_every_reference_key` |
| No locale ships the English string unaccounted for | `test_no_locale_silently_ships_the_english_value` |
| Every accepted-English exemption still describes a real value | `test_accepted_english_is_still_english` |

## Dependency direction

```
UI  -->  Application  -->  Domain  <--  Infrastructure
```

- **Domain** (`fancyclock/domain/`): pure rules and values. Locale
  normalisation and the supported-locale catalog, digit translation,
  date-presentation rules, skin naming, timezone entry formatting,
  clock-offset arithmetic and the alarm model (`alarms.py`: the frozen
  `Alarm`, `SnoozeState` and `AlarmsState` value objects with the colour,
  sound and snooze presets; `alarm_schedule.py`: pure occurrence math with
  the DST policy, tick-window evaluation with the missed-alarm grace and
  the next-alarm summary). Stdlib only; no I/O, no Qt, no wall clock.
- **Application** (`fancyclock/application/`): services and ports.
  `LocalizationService`, `TimeService`, `SettingsService`, `SkinService`,
  `TimezoneService`, `AlarmService` (CRUD, tick evaluation and its
  consequences, snooze episodes with budgets, import/export, the
  NTP-corrected now), `UpdateService` in `update.py` (version comparison,
  platform asset selection and the skip rule for the update check) and the
  `ResourcePaths` value object. Ports are
  `typing.Protocol` interfaces in `ports.py` (including `AlarmStore`,
  `AlarmPorter`, `AutostartManager` and `ReleaseSource` with its
  `ReleaseInfo`/`ReleaseAsset` values); services receive their
  dependencies by constructor injection. `AlarmStore.load` returns an
  `AlarmLoad`: the state beside a count of what could not be read, so a
  tolerant load reports its losses at the boundary instead of keeping
  them to itself. `AlarmService.entries_lost_on_load` carries that count
  up to the window, which says so once at startup.
- **Infrastructure** (`fancyclock/infrastructure/`): implementations of the
  ports. NTP over UDP with a system-clock fallback, the JSON settings store,
  the JSON alarm store and porter (tolerant load that counts every entry
  it skips, strict import that raises), the
  per-OS autostart adapters (HKCU Run key, macOS LaunchAgent, XDG
  autostart, null under Flatpak), the per-locale translation repository,
  the timezone-to-locale map, the system locale probe, the pytz timezone
  catalog (fold-aware tzinfo via zoneinfo for alarm scheduling), the media
  library, the resource path resolver, the GitHub releases adapter for the
  update check (`github_release_source.py`: stdlib urllib with the opener
  injected, a 5 second timeout and every failure reading as "no release
  visible") and the Qt single-instance guard.
- **UI** (`fancyclock/ui/`): PySide6 widgets. The clock window and its
  behaviour mixins (menu, skin, time, animation, locale, drag and the
  View-menu opacity control with its Ctrl shortcuts), the analog and
  digital clock widgets, the galaxy effect, the dialogs and the alarm
  suite (`ui/alarms/`: controller, tray icon, manager and editor dialogs,
  the clock-face time picker, the persistent firing window, the
  missed-alarms summary, toasts and the sound player) and the update-check
  controller (`ui/update_check.py`: a launch check about 3 seconds after
  the window shows plus a 24 hour re-check, the worker thread whose result
  crosses back through a Signal bound to a UI-thread QObject method and is
  dropped when quitting has already deleted the controller, the
  Download / Skip this version / Later prompt and the manual Help menu
  path that ignores the skip and reports every outcome). Localisation rule:
  anything built once and kept alive (the tray menu and the menu bar
  including Alarms, View and Skins) is retitled by `retranslate_ui()` on a
  locale change; everything else (dialogs, toasts, notifications)
  resolves its strings at the moment it is shown, so it needs no
  retranslation pass.
  Shared colours live in `ui/theme.py`: one amber accent with dark
  on-accent text, applied application-wide through the QApplication
  palette by the composition root. The UI talks only to application
  services; resource locations arrive as a `ResourcePaths` value built by
  the composition root.
- **Composition root** (`fancyclock/main.py`): the only module that imports
  infrastructure. It builds every implementation, injects it into the
  services and hands those to `ClockWindow`. The repo-root `main.py` is a
  thin wrapper.

`fancyclock/version.py` sits outside the layers: it reads the canonical
VERSION file (repo root in dev, the bundle root when frozen) and carries the
app identity constants shared with the Windows installer.

## Execution flow

1. `main.py` calls `fancyclock.main.main()`.
2. Qt logging filters, the Windows AppUserModelID and the desktop file name
   are applied, then `QApplication` starts.
3. The single-instance guard either becomes primary or pings the existing
   instance and exits.
4. The composition root builds infrastructure, services and the window.
5. `ClockWindow` synchronises the clock offset (best effort), restores the
   saved locale, timezone and skin, then starts a 1 s tick timer and a
   16 ms animation timer.
6. Each tick computes UTC plus the NTP offset, converts to the selected
   timezone and pushes the result to both clock widgets via `tick()`; the
   same tick drives `AlarmService.tick()`, which evaluates the window since
   the previous tick and surfaces ringing and missed alarms through the
   alarms UI controller.

## Design decisions

| Decision | Rationale |
|---|---|
| Locale data stays in `localization/translations/` at the repo root | 243 JSON files are data, not code; every packaging path (PyInstaller add-data, Flatpak cp, dev tree) ships the directory unchanged |
| Duck-typed dates in `LocalizationService` | The UI passes `QDate`; the application layer must not import Qt, so weekday/day/month are read structurally |
| The first non-empty locale probe candidate wins | Mirrors the original detection behaviour; the timezone map is a fallback for systems that report no locale at all |
| Unmapped timezones fall back to `en_US` | Preserves the original behaviour when a timezone has no locale mapping |
| pytz (not zoneinfo) for the timezone catalog | The timezone dialog and the offset labels match the shipped behaviour; migration is possible but out of scope for the refactor |
| `SettingsService` mirrors Qt's AppConfigLocation layout | The installer's uninstall can remove the same per-user tree via platformdirs |
| Coverage omits `ui/*`, `main.py`, `ports.py`, the single-instance guard and the setup program's Qt client | Qt is never mocked, so the UI sits outside the floor; where a promise rests on the UI (the skin surviving a restart) `tests/ui` drives the real window under an offscreen `QApplication`. Protocol bodies and the composition root have no behaviour of their own |
| Starfield is saved as the name `starfield`, not as an absent setting | Starfield has no video file; an absent setting means a first run, which starts on the default video skin, so the two need different saved values |
| Alarm scheduling uses zoneinfo fold semantics, not pytz | The DST policy (nonexistent wall times step to the first valid instant; ambiguous times fire once, on the earlier instant) needs PEP 495 folds, which pytz ignores; the catalog resolves the same IANA ids through zoneinfo for alarms only |
| Alarms fire on the NTP-corrected clock | The firing instant must match what the on-screen clocks show, so `AlarmService.now_utc()` applies the same offset the display uses |
| The face takes its zone offset from zoneinfo, not Qt | Qt's own zone data disagrees with the shipped tzdata for some zones and does not know others, so `TimezoneService.utc_offset_seconds_at` resolves the offset through the catalog's `tzinfo_for`, the same data the alarms schedule by; Qt converts only a zone that data does not know. The window keeps the chosen zone id as text, since an unrecognised `QTimeZone` reports an empty id |
| One missed-alarm mechanism covers sleep, quit and crash | The store persists a `last_evaluated_utc` watermark (throttled to one write a minute); every tick evaluates `(watermark, now]`, so wake-from-suspend and machine-off-between-runs are the same code path |
| Snooze state is separate from alarm config and survives restarts | `SnoozeState` (episode budget, last-used duration, wakeup instant) persists beside the frozen `Alarm`; ad-hoc snooze picks never mutate configured defaults and reset when the episode ends |
| A first launch evaluates an empty window | A fresh store has no watermark, so historical occurrences can never fire on install |
| The tray degrades to a plain window | `QSystemTrayIcon.isSystemTrayAvailable()` is false on some Linux desktops (vanilla GNOME); close-to-tray disables rather than hiding an unrecoverable window |
| The installer and the app share one Run value | Both write `HKCU\...\Run\FancyClock`, so the sign-in checkbox and the Alarms menu toggle can never disagree |
| The `media/*.mp4` skins are tracked with Git LFS | They are large binaries whose every revision would otherwise live in history forever; LFS keeps the working tree identical and the clone small, at the cost of one `git lfs install` on a fresh machine |
| The update check asks `releases/latest` only | That endpoint returns only published, non-draft, non-prerelease releases, so a tag pushed mid-development can never prompt; the guard is the endpoint's own contract |
| A skipped release version persists in the settings JSON | `skipped_update_version` rides the existing `SettingsService`/`JsonSettingsStore` path; the manual Help menu check ignores it, so a skip is never a dead end |

## Quality enforcement

- `pytest` runs unit, integration and structural tests with a hard
  `--cov-fail-under=100` gate over lines and branches, covering `fancyclock`
  and the Qt-free half of `installer` (see `.coveragerc` for the measured
  surface).
- No mock libraries: hand-written fakes implement the ports; infrastructure
  tests use real temp files and a real local UDP server.
- `black --check`, `flake8` and `ruff check` are standing steps.
- `ruff` selects `BLE`, so a blind `except Exception` fails the lint rather than
  waiting for review to notice it. The rule carries no per-file ignore, so the
  setup program is held to it exactly as the application package is. Handlers
  name the type that actually occurs; where one genuinely cannot be named
  (Qt paint paths, tolerant JSON loads, the update worker whose every failure
  must stay silent) the handler is marked `# noqa: BLE001` with the fallback
  written beside it, a set discussed in `TECH_DEBT.md`.
- The version is never hardcoded outside the VERSION file. The runtime reads it
  through `fancyclock.version`, packaging through the dynamic version in
  `pyproject.toml` and the build scripts through `stamp_version.read_version()`.
  The gh-pages site under `docs/` cannot read it at render time, so
  `stamp_version.py` writes it into that tree (and only that tree) before the
  Windows and macOS packages are built; `build_flatpak.sh` does not stamp it.
  No tracked markdown carries a version at all.

## Delivery

| Platform | Entry point | Output |
|---|---|---|
| Windows | `buildexe.py` then `buildinstaller.py` | `dist-installer/FancyClockSetup.exe` |
| macOS | `builddmg.py` | `FancyClock.dmg` |
| Linux | `build_flatpak.sh` | `FancyClock.flatpak` in the repository root |

The Flatpak's finish-args in `uk.codecrafter.FancyClock.yml` grant
`--share=network` so the update check (and the NTP correction) can leave the
sandbox, plus `--socket=pulseaudio` so the alarm sounds reach the speakers. An
existing install keeps its old permissions until reinstalled from a rebuilt
bundle.

All icon assets derive from the 1024px plain master `fancyclock_plain.png`
via `generate_icons.py`: it zooms the artwork so the clock dominates the
canvas (restoring the rounded-square silhouette from the master's own
alpha channel), composites the alarm-bell badge, writes the badged
`fancyclock.png` and emits the full set into `assets/`. The five alarm
sounds are synthesised deterministically by `generate_sounds.py` into
`assets/sounds/`; every packaging path ships the `assets/` directory
wholesale, so icons and sounds ride along without per-platform wiring.
The nine skins are one procedural Starfield effect plus eight `media/*.mp4`
backdrops held in Git LFS, so a build machine needs `git lfs checkout` before
packaging or the bundles ship pointer stubs that cannot play.
The Windows build scripts clear their output trees through
`build_utils.clear_tree`, which renames a doomed tree aside before
deleting it so a pending-delete zombie can never swallow a directory
recreated on the same path mid-build.

---

See also [README.md](README.md), [TESTING.md](TESTING.md) and
[DEVELOPMENT.md](DEVELOPMENT.md).

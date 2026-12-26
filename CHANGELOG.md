## 1.4.3 (26.12.2026)
- Fixed a security hole on Linux and macOS: a workspace folder whose name contains `$(…)` or backticks no longer runs that text as a command when the branch is read from `git`.

## 1.4.2 (07.11.2026)
- The package is now one bundled file (`dist/index.js`) with no runtime dependencies to install.
- A config file that lacks some settings now fills each missing one with its default instead of failing to load.
- A config file without `time_format` now shows times as `clock`, the same default a new config gets (before, such files showed `fractional`).

## 1.4.1 (08.10.2026)
- Fixed the status line breaking onto a second line after the branch name when the branch is read from `git`.

## 1.4.0 (08.10.2026)
- The Model segment now shows the current reasoning effort, plus `⚡` when fast mode is on (e.g. `Opus 5.5 (high)⚡`).
- The Context segment now shows how long the prompt cache stays warm (e.g. `25% # 42m`), or `cold` in red once it has expired.
- Added a "Details" option to `config` to switch these off: `Model · effort` and `Context · prompt cache`, saved as the `effort` and `cache` keys in `~/.claude/status-line.config.json`.
- A malformed `~/.claude/status-line.config.json` is now reported as an error instead of being silently overwritten with the defaults.
- The Directory segment is now hidden when Claude Code sends no working directory, instead of rendering an empty segment.
- The npm package now includes `LICENSE` and `README.md`.
- `adaptive-extender` upgraded from `1.0.3` to `1.1.1`.

## 1.3.2 (02.07.2026)
- `adaptive-extender` upgraded from `0.12.0` to `1.0.3`.
- License changed from MIT to Apache-2.0.

## 1.3.1 (30.06.2026)
- Added a "Time format" option to `config` — choose how rate-limit countdowns display: clock (e.g. `12h 46m`) or fractional (e.g. `0.5/7 d`).
- Added a "Reset to defaults" option to `config` that restores and saves the default settings.
- The `config` Colors menu now shows each segment's current color, and the Thresholds and Bar menus show each current value inline (e.g. `Warn below 30%`, `Width · 10`).
- An unrecognized command argument is now ignored (the status line renders) instead of throwing `Invalid '<arg>' argument for section`.

## 1.2.0 (28.06.2026)
- The `config` UI now reorders segments by swapping a pair — choose a first segment, then the one to swap it with — instead of picking each position in sequence.
- In the `config` UI, the Thresholds and Bar editors now present each value (warn/alert; width, filled, empty) as its own menu entry you edit individually, instead of stepping through them all in one prompt run.
- The `config` menu now hides options that don't apply — "Order segments" appears only with more than one segment, "Colors" only when a colored segment is present, and "Thresholds"/"Bar" only when a gauge segment is present.
- The `config` menus now support consistent step-back navigation — Escape returns to the previous menu level throughout the UI.

## 1.1.2 (25.06.2026)
- The status line now renders only when no argument is given; an unrecognized argument throws `Invalid '<arg>' argument for section` instead of silently rendering.
- The `config` UI now requires a single character for the progress bar's filled and empty strings.
- In the `config` UI, removed the explicit "Back" and "Exit" menu items — press Escape to go back or exit instead.
- Fixed dropped keypresses after pressing Escape in the `config` UI on Windows (Node.js #38663 raw-mode workaround).

## 1.1.1 (13.06.2026)
- Added `claude-cli-status-line config` command to customize the status line interactively.
- Configurable: which segments are shown and in what order, colors for directory/branch/model, warning/critical thresholds, and progress bar width and characters.
- Settings are saved to `~/.claude/status-line.config.json` and applied automatically on every run.
- Default order changed: 7-day rate limit is now shown before the 5-hour rate limit.

## 1.0.4 (06.06.2026)
- Fixed branch name rendering when the working directory path contained special characters.

## 1.0.3 (04.06.2026)
- Improved segment separator appearance.

## 1.0.0 (04.06.2026)
*First stable version.*
- Renders an ANSI-colored status line showing workspace directory, git branch, active model, 5-hour rate limit, 7-day rate limit, and context window usage.

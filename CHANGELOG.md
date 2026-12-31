# Changelog

Be brief. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.1.4] - 2026-12-31

### Changed

- `glm` follows the newest GLM, now `glm-5.4`, instead of staying on `glm-5.3`. ([#5](https://github.com/haowjy/meridian-base-models/pull/5))

## [0.1.3] - 2026-12-31

### Changed

- `glm`, `glm-flash`, `kimi` and `grok` no longer cover specialist versions (legal, coding and multi-agent). Each still picks the same model, but disabling one no longer turns those off. ([#4](https://github.com/haowjy/meridian-base-models/pull/4))

## [0.1.2] - 2026-12-27

- `astra`: drop inaccurate "and fast", and clarify description as 3D and spatial sense rather than visual sense so agents don't route UI/visual taste to it.
- `neon`: drop inaccurate "Fast", highlight strongest layout/structural organization (information density, willing to delete), and note weaker blank-slate visual styling.

## [0.1.1] - 2026-12-25

- Added the names `carbon` and `flash-lite`.
- `sol`, `terra`, `luna`, `astra`, `glm`, `glm-flash`, `kimi`, `muse` and `hy4-flash` now cover their other versions, so
  disabling one in Mars 0.52.1 or later turns those off too. Each still picks the same model.

## [0.1.0] - 2026-12-25

- The model aliases of meridian-base 0.35.9, in a package of their own.

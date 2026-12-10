## Fix the lookup of semantic 3.0 versions
<!--
type: bugfix
scope: all
affected: all
-->

- Package names leave out build metadata, so `cmk-dev-install 3.0.1+security`
  downloads `check-mk-pro-3.0.1_0.noble_amd64.deb`.
- `cmk-dev-install 3.0.0-daily.20261209` and `3.0.0-2026-12-09` take an
  installed or cached daily of that date, e.g. `3.0.0-beta.1.daily.20261209`,
  even after the download server dropped it.
- On Ubuntu versions that fall back to the noble package, an installed daily
  is downloaded again as the noble package with `--force` or
  `--download-only`.
- A release candidate folder with an unusual suffix, like
  `3.0.1-rc.2+hot_fix`, no longer stops `cmk-dev-install` with a traceback.

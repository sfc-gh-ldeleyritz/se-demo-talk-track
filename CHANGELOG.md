# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/); versioning is [SemVer](https://semver.org/).

---

## [1.0.0] - 2026-06-10

First release. Standalone plugin migrated from the legacy `demo-talk-track` skill.

### Added
- **`demo-talk-track`** skill.
- **`hooks/style-guard.py`** - PostToolUse hook blocking em-dash/emoji/banned words in generated output; scoped to artefacts; fails open.
- **`config.json`** - config-driven voice/identity + banned words.
- `.cortex-plugin/plugin.json` manifest (Cortex-only), README, `.gitignore`.

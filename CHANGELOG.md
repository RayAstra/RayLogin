# Changelog

All notable player- and administrator-facing changes to RayLogin are documented here.

## 1.1 (Beta) — 2026-12-22

Supports Minecraft Java Edition `1.21` through `26.4.1` (excluding `1.21.2` and `26.1`) on Paper, with Folia verified on `1.21.11` and `26.3`.

### Added
- Optional TOTP two-factor authentication (`/2fa setup`, `/2fa confirm`, `/2fa disable`, `/2fa status`, `/2fa recovery`) with single-use backup recovery codes.
- `/account` personal security center GUI for viewing account status, toggling trusted auto-login, checking 2FA status, and logging out.
- `/raylogin gui` paginated admin control panel for browsing accounts, inspecting details, force-logging in players, unlocking lockouts, resetting 2FA, deleting accounts with confirmation, viewing audit logs, and reloading.
- `/logout` to end your active session and lock your account immediately.
- Optional MySQL and MariaDB database support alongside SQLite.
- Optional PBKDF2-SHA512 password hashing with automatic hash upgrades on login and configurable password rules.
- PlaceholderAPI integration with 13 placeholders for status, authentication state, 2FA, login counts, and server totals.
- Spanish (`es`) and English (`en`) language files alongside compatibility with existing `messages.yml` files.
- Optional native login and register dialogs for Paper `1.21.7+` and `26.x` (off by default).
- CIDR range support in `session.trusted-ips` and optional persistent sessions across restarts.
- Automatic saving and restoring of a player's location when auth holding spawns are configured.
- Offline-mode username case-mismatch protection and optional per-IP registration limits.
- Progressive lockout durations, persistent IP lockouts, real-time staff alerts, and a searchable security audit log.
- `/raylogin status`, `unregister`, `unlock`, `reset2fa`, `audit`, `accounts`, `purge`, `export`, and expanded `spawn` subcommands (`set`, `tp`, `remove`, `list`).
- Granular permission nodes under `raylogin.admin.*` and convenient command aliases.
- Localized BossBar, ActionBar, title countdowns, and periodic auth reminders.
- Public developer API and custom Bukkit events.

### Changed
- `/raylogin emergencypass` shows the one-time code only to the administrator by default; pass `--notify` to also send it to an online player.
- `/raylogin reload` validates configuration before applying and keeps already logged-in players authenticated.
- `/raylogin forcelogin` sends confirmation only after authentication finishes.
- Help output and tab completion show only commands and arguments the sender is permitted to use.
- Errors shown to players display a short reference code while full details stay in the server log.
- Config updates and database changes automatically back up SQLite and older configs before migrating.

### Fixed
- Fixed startup failure when ProtocolLib is not installed.
- Fixed an issue allowing certain pre-login command forms to bypass restrictions.
- Fixed chat formatting issues caused by special characters in usernames or inputs.
- Fixed an issue where reconnecting reset failed password attempt counters.
- Fixed `/premium` not verifying login state internally.
- Fixed slow password checks delaying database lookups for other players.
- Fixed missing pre-login protections for damage, mob targeting, hunger, air, portals, item swapping, book/sign edits, vehicles, beds, and arrows.
- Fixed celebration fireworks dealing damage on first registration.
- Fixed tab completion revealing restricted commands and player names.
- Fixed Floodgate detection when Floodgate finishes loading later.
- Fixed the startup message displaying `1.0.3` after upgrading from `1.0.3`.
- Fixed memory growth during repeated failed login attempts from many addresses.

<p align="center">
  <img src="docs/assets/banner.png" alt="RayLogin banner" width="100%" />
</p>

# RayLogin

Authentication, TOTP two-factor authentication, session protection, and administration tools for offline-mode and hybrid Minecraft servers running **Paper** or **Folia** (`1.21` – `26.4.1`).

- **Documentation Page**: https://rayastra.github.io/RayLogin/
- **Releases**: https://github.com/RayAstra/RayLogin/releases
- **Issues**: https://github.com/RayAstra/RayLogin/issues
- **Discussions**: https://github.com/RayAstra/RayLogin/discussions
- **Current Version**: `1.1` (Beta)
- **License**: All Rights Reserved

## Features

- **Account Authentication**: Register, log in, change passwords, log out, and use clickable chat prompts or optional native login dialogs on Paper `1.21.7+` / `26.x`.
- **Strong Hashing**: BCrypt (default, compatible with existing accounts) and optional PBKDF2-SHA512 with automatic upgrades on login and configurable password rules.
- **TOTP Two-Factor Authentication (`/2fa`)**: Compatible with standard authenticator apps, with encrypted secret storage, replay protection, and single-use recovery codes.
- **Pre-Login Lockdown**: Blocks movement, portals, chat, unapproved commands, command tab leaks, block/entity interaction, inventory actions, drops/pickups, hand swaps, damage, hunger, air loss, vehicles, beds, and projectiles until authenticated.
- **Brute-Force & Spoofing Defenses**: Cross-reconnect attempt tracking, progressive cooldowns, persistent IP lockouts, offline-mode username case-mismatch protection, optional per-IP registration limits, and staff alerts.
- **Storage Options**: Pooled SQLite (default, with automatic pre-migration backups) or optional MySQL / MariaDB.
- **Player & Admin GUIs**: `/account` personal security center and `/raylogin gui` paginated admin control panel (accounts, lockouts, audit log, reload).
- **Spawns & Location Restore**: Configure `auth`, `register`, `login`, and `firstjoin` spawns with automatic pre-login location save and restore.
- **Multi-Language & Visuals**: English (`en`), Spanish (`es`), and legacy `messages.yml` support with editable MiniMessage formatting, BossBar, ActionBar, titles, sounds, particles, and first-register fireworks.
- **Optional Integrations**: ProtocolLib (command packet privacy), PlaceholderAPI (13 safe placeholders), and Floodgate/Geyser Bedrock detection. None are required.

## Supported Versions & Software

| Minecraft Version | Java Required | Paper | Folia |
| --- | --- | --- | --- |
| `1.21`, `1.21.1`, `1.21.3` – `1.21.11` | Java 21 | Supported | Verified on `1.21.11` |
| `26.1.1`, `26.1.2`, `26.2`, `26.3`, `26.4`, `26.4.1` | Java 25 | Supported | Verified on `26.3` |

*Minecraft `1.21.2` and `26.1` have no Paper builds and are not listed. Paper `26.3` is the latest stable Paper release as of December 2026; `1.21.5`, `1.21.9`, `26.1.1`, `26.4`, and `26.4.1` are Paper alpha builds. Native dialogs require Paper `1.21.7+` or `26.x`.*

## Installation

1. Stop your server.
2. Drop `RayLogin-1.1+mc1.21-26.4.1.jar` into `plugins/`.
3. Start the server to generate `plugins/RayLogin/config.yml`, language files, and the database.
4. *(Optional)* Customize `config.yml` and run `/raylogin reload`.
5. *(Optional)* Set auth spawns with `/raylogin spawn set <auth|register|login|firstjoin>`.

Upgrading from `1.0.3`? Back up your `plugins/RayLogin/` folder first. Existing configs, custom messages, and BCrypt accounts migrate automatically with backups saved to `plugins/RayLogin/backups/`.

## Commands

| Command | Aliases | Description | Permission |
| --- | --- | --- | --- |
| `/register <password> [confirm]` | `/reg` | Create a new account | Everyone |
| `/login <password>` | `/l`, `/log` | Log in to your account | Everyone |
| `/changepassword <old> <new>` | `/changepass`, `/cp`, `/passwd` | Change your password | Authenticated |
| `/logout` | — | End your session and lock account | Authenticated |
| `/premium <on\|off\|status>` | — | Toggle trusted-session auto-login | Authenticated |
| `/templogin <code>` | `/tlogin` | Use a one-time emergency code | Everyone |
| `/loginconfirm` | — | Confirm a pending login prompt | Pending login |
| `/2fa <setup\|confirm\|disable\|status\|recovery>` | `/totp` | Manage TOTP two-factor auth | Authenticated / 2FA step |
| `/account` | `/security` | Open your personal security GUI | `raylogin.account` (`true`) |
| `/raylogin <subcommand>` | `/rl`, `/rlogin` | Admin suite (`help`, `status`, `gui`, `reload`, `info`, `changepass`, `forcelogin`, `unregister`, `unlock`, `reset2fa`, `suspicious`, `emergencypass`, `audit`, `accounts`, `purge`, `export`, `spawn`) | `raylogin.admin.*` (`op`) |

## Placeholders (PlaceholderAPI)

- `%raylogin_authenticated%`, `%raylogin_registered%`, `%raylogin_status%`
- `%raylogin_premium%`, `%raylogin_2fa%`, `%raylogin_login_count%`, `%raylogin_last_login%`, `%raylogin_session_remaining%`
- `%raylogin_total_accounts%`, `%raylogin_online_authenticated%`, `%raylogin_online_pending%`, `%raylogin_active_lockouts%`, `%raylogin_version%`

## Support & Security

- Need help? See [SUPPORT.md](SUPPORT.md) or ask in [Discussions](https://github.com/RayAstra/RayLogin/discussions).
- Found a bug? Open an issue at [Issues](https://github.com/RayAstra/RayLogin/issues/new/choose).
- Found a security vulnerability? Please follow [SECURITY.md](SECURITY.md) — do not disclose exploit details publicly.

## License

Copyright (c) 2026 Ray (RayAstra). **All Rights Reserved.** See [LICENSE](LICENSE).

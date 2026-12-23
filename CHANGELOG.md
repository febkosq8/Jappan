# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.7] - 2026-12-23

### Changed

- Updated the minimum Node.js version to 26.15.1.
- Updated the bot and dashboard dependencies.
- Improved the dashboard player session layout, including clearer owner and change details and more prominent access and connection status.
- Improved admin direct-message readability with message IDs at the bottom of each message and clearer separation between messages and their details.

## [2.1.6] - 2026-11-16

### Added

- Added an admin direct-message inbox to read and reply to the bot's conversations, with live updates, pagination, shared unread tracking, reader attribution, and direct conversation links.
- Added Discord notifications to configured admins when a message arrives and no admin has the inbox open; the sender is excluded and the notification links to the conversation.
- Added rate limiting for authentication requests and logging for account creation, sign-in, and sign-out.

### Changed

- Restricted dashboard user-data updates to the Discord sign-in flow and documented the session endpoint's rate-limit response.
- Logged WebSocket feature-room joins and departures, including disconnects and access revocations.

## [2.1.5] - 2026-11-15

### Added

- Added dashboard message-purge jobs with configurable filters, message previews, confirmation, live progress updates, and job results; added the `/purge-messages` command.
- Added dashboard playback startup for tracks, playlists, and saved playlists, including voice-channel validation and a player message in the voice channel.
- Added optional YouTube player token configuration and documented the environment variable.
- Added guild role panels with role hierarchy, assignability, and permission details.
- Added the User Access Evaluator to review a selected member's effective guild, role, and channel permissions and their sources; added `/evaluate-user` to open the evaluator for a selected member, with supporting API endpoints.
- Added searchable, filterable, paginated API list responses, expanded channel permission details, and updated OpenAPI documentation.
- Added copy-ID controls for displayed Discord IDs, an API exploration link, and reusable dashboard error pages.

### Changed

- Improved the player track input with explicit selection and loading states, Backspace-to-clear behavior, and alphabetically sorted saved playlists.
- Improved web-player session and queue handling, guild selection with avatars, and feedback when adding tracks; deployed guild commands are now synchronized on startup.
- Improved guild and bot administration views with channel organization, permission details, role information, and clearer health and latency status.
- Added contextual dashboard links to bot command responses, including a Manage Guild link in `/about`; guild message sending can prefer a text channel.
- Improved the commands page with user and bot permission requirements, usage and option details, and a responsive layout.
- Updated Node.js to 26.13.1 and pnpm to 12.21.0.
- Updated the dashboard's Arc component library to 0.9.1.

### Removed

- Replaced the `/clear` command with the preview-and-confirm `/purge-messages` workflow.

### Fixed

- Improved error handling and error-page behavior across dashboard workflows.
- Excluded members with zero points from leaderboard results and corrected dashboard query keys for member and warning data.

## [2.1.2] - 2026-11-11

### Added

- Added dashboard management for guild voice-region locks, with API support to list, add, and remove locks.
- Added dashboard warning management and API support to review member warnings, issue warnings, and update warning counts.
- Added a dashboard playlist manager for saving, editing, listing, sorting, and removing account-owned playlists.
- Added authenticated playlist API endpoints to manage playlists associated with a user's linked Discord account.

### Changed

- Added loading, success, and error promise toasts to dashboard mutations for playlists, voice-region locks, warnings, and bot guild-command actions.
- Grouped user pages, including My playlists, under the “Dashboard” navigation menu.
- Updated `/playlist add` to accept search queries and valid HTTP(S) track or playlist URLs, while rejecting malformed URL-like input.

## [2.1.1] - 2026-11-10

### Added

- Added a guild leaderboard API and dashboard with member rankings, avatars, and configured rewards; the `/leaderboard` command now previews the top three, your rank, and a link to the full leaderboard.

## [2.1.0] - 2026-11-09

### Added

- Added Discord sign-in with server-side sessions. It requires the new `AUTH_SECRET`, `AUTH_DISCORD_CLIENT_ID`, and `AUTH_DISCORD_CLIENT_SECRET` environment values.
- Added an authenticated HTTP API with OpenAPI documentation covering request details, response formats, and authentication requirements.
- Added dashboard pages for signed-in users with Manage Server to view their guilds and edit service preferences (audit log, leveling, member announcements, warnings).
- Added dashboard admin pages to list guilds, inspect channels and command deployment status, deploy or undeploy guild commands, send messages, create invites, and remove the bot from a guild.
- Added a dashboard Manage Bot page with player sessions, gateway and API latency, player health checks, and a bot stop control.
- Added a web player with live, websocket-based now-playing status, playback controls, and queue updates.
- Added queue size limits and clearer notices when a player action is rejected, such as a full queue or a locked session.
- Added a commands page on the website.
- Added `/admin list-admins` to list the configured bot administrators.

### Changed

- `/help` now links to the commands page on the website instead of showing category buttons.
- Updated the default `BOT_PFP` and `ALLOWED_ORIGINS` values.

### Removed

- Removed `/admin-bot`, `/admin-deploy`, and `/admin-guild`; their functions are now available in the dashboard.

### Fixed

- Handled orphaned voice connections with clearer disconnect messaging in the player.

## [2.0.7] - 2026-11-04

### Changed

- Updated the minimum Node.js version to 26.13.0 and refreshed project and dashboard dependencies.
- Reorganized dashboard public assets and updated the logo, favicon, and social preview paths.

### Fixed

- Installed Corepack explicitly in the Docker build, since Node.js 26 no longer includes it.
- Added the dashboard stylesheet link so the page loads its styles correctly.
- Added a 13-minute run limit to `/clear`, `/admin-guild list`, `/admin-guild selfkick`, and `/admin-deploy undeploy-guilds` so they stop before Discord's 15-minute interaction token expires. Stopped runs report partial results and ask the user to run the command again.
- Logged a warning instead of raising an unhandled rejection when the slash command error reply fails because the interaction token has expired.

## [2.0.6] - 2026-10-25

### Added

- Added startup validation for configured administrators.
- Added public health-check routing and guild installation documentation.

### Changed

- Added the bot version to HTTP responses and standardized its header as `X-Version`.
- Updated the bot invite link and requested permissions.
- Improved dashboard metadata and audit-log event handling.

### Fixed

- Trimmed embed titles to stay within Discord's character limit.
- Improved CORS error logs to include the request origin.
- Corrected dashboard profile image naming.

## [2.0.5] - 2026-10-25

### Fixed

- Rejected requests from origins outside `ALLOWED_ORIGINS` with a 403 Forbidden response.

## [2.0.4] - 2026-10-24

### Changed

- Updated the Docker build and runtime images to Node.js 24.22.1.

## [2.0.3] - 2026-10-24

### Added

- Added a React/Vite landing page with About, Features, and Team sections, a live service-health panel, and dashboard assets.
- Added an `ALLOWED_ORIGINS` allowlist so the dashboard can make cross-origin requests to the HTTP API.
- Added setup, environment, development, and migration documentation.
- Added a separate `HOST_PORT` setting for Docker Compose.

### Changed

- Refactored bot startup and cron registration; player health checks and presence updates now run on startup and continue on schedule.
- Refactored configuration and clarified environment variable names and defaults, including the default HTTP port and player health-check timeout units.
- Separated Docker's host port (`HOST_PORT`) from the application's listen port (`PORT`).
- Added dashboard build configuration with Tailwind's Vite plugin, refreshed dashboard assets and profile links, and removed unused dependencies.
- Updated Node.js, pnpm, and project dependencies.
- Updated the project license to CC-BY-NC-4.0.
- Clarified package metadata, including the author and license fields.
- Improved GitHub release and Docker publishing workflows.

### Fixed

- Fixed help-category button responses by deferring and editing the ephemeral reply.
- Fixed level-up reward notifications that could be skipped based on the previous points value.
- Corrected dashboard asset paths and profile links.

## [2.0.2] - 2026-10-18

### Fixed

- Prevented `/clear` from submitting an empty interaction response when there are no overflow statistics.

## [2.0.0] - 2026-09-29

This release delivers the TypeScript rewrite of the Jappan Discord bot, with stability and reliability as major areas of focus alongside expanded administration, leveling, and music features.

### Added

- Rebuilt the bot in strict TypeScript using native ESM modules and a service-oriented architecture.
- Added slash-command, button, and autocomplete loading and dispatch.
- Added message, interaction, and voice leveling with reward roles, recovery, leaderboards, and concurrency-safe updates.
- Added voice-channel region locking with autocomplete, persistence, and automatic restoration.
- Added join and leave announcements with unavailable-channel recovery and administrator fallback notifications.
- Added idempotent guild initialization with permission-aware welcome messages and `/help` guidance.
- Added structured audit logging for members, roles, channels, threads, messages, invites, bans, users, voice states, permission overwrites, and raw audit-log entries.
- Added configurable event debugging and structured logging with contextual details.
- Added guild deployment commands, legacy admin deployment operations, bot diagnostics, and graceful bot shutdown controls.
- Added guild administration for listing guilds and channels, sending targeted messages, managing invites, kicking members, and reporting progress.
- Added warning threshold setup with action-specific timeout and ban permission checks.
- Added music playback with track and playlist search, queue controls, Discord Player lifecycle management, and extractor loading.
- Added persistent user playlists with add, remove, check, shuffle, and loop settings.
- Added the six legacy soundboard clips through `/soundboard`.
- Added an Express HTTP server, configurable through `PORT`, with security headers, request logging, request timeouts, and structured 404 and malformed-request responses.
- Added public health endpoints under `/public/health` for the database, Discord connection, music player, and overall service status.
- Added OpenAPI documentation at `/openapi.json` and interactive Swagger UI at `/swagger`.
- Added graceful HTTP server shutdown alongside the bot.
- Added online bot presence with periodic guild and user count updates.

### Changed

- Database readiness, model loading, index synchronization, and Discord startup are now coordinated through an awaited startup lifecycle.
- Database-dependent commands now reject requests cleanly when database availability is lost.
- Button payloads use named fields in the canonical `Action|KEY#value` format.
- User-facing Discord entities use clickable mentions and permission names follow Discord formatting conventions.
- Uncaught exceptions and unhandled rejections now use a configurable shutdown threshold and graceful shutdown handling.
- Discord shard disconnect, reconnect, and recovery events now produce structured logs.

### Fixed

- Prevented concurrent leveling updates and warning updates from losing persisted changes.
- Prevented duplicate concurrent reward-role assignments for the same member.
- Added recovery for missing or unavailable channels used by announcements.
- Added hierarchy and permission checks before reward-role, warning, timeout, ban, and administration actions.

## [1.4.5]

### Changed

- Updated discord.js, Discord Player, and related dependencies.

## [1.4.4]

### Added

- Added Discord Player context-aware hooks.

### Changed

- Improved audit-handler error handling.
- Docker now starts with `node index.js` so shutdown signals are handled correctly.
- The bot now clears its queue and informs users when it receives a shutdown signal.

## [1.4.3]

### Added

- Added the `GetChannel` admin command.
- Added an `unhandledRejection` listener.

### Changed

- Prefix commands now run only after a pre-check.
- Guild list responses are sent in pairs of 20 servers and include join timestamps and owner IDs.
- Doppelganger now uses a user's global name instead of their nickname.
- Audit logging now serializes event objects before saving them to the database.
- Audit handling skips events triggered by the bot itself and catches handler errors.
- Play autocomplete item names are truncated when they exceed Discord's length limit.
- MongoDB disconnection propagation waits 10 seconds to support cluster transitions.

### Removed

- Removed all references to user discriminators.

## [1.4.2]

### Changed

- Updated discord.js and Discord Player.
- Switched from `UseMasterPlayer` to `useMainPlayer`.
- Switched from opusscript to mediaplex.
- Admin guild-list operations now check for the bot's administrator role.
- Removed ffmpeg from npm and moved it to Docker.
- Play autocomplete responses are truncated when they exceed Discord's length limit.

### Fixed

- Fixed audit-handler errors when data is missing.
- Interaction failures no longer send error stacks.

## [1.4.1]

### Added

- Added Docker support to fix song-skipping issues on Heroku.

### Changed

- Updated discord.js and Discord Player.
- Improved error handling for music commands.
- Improved prefix-message argument validation.
- The admin guild-list command now checks the bot's administrator permissions.
- Discord Player loads extractors automatically.

## [1.4.0]

### Changed

- Updated discord.js and Discord Player.
- Improved general error handling.
- Improved handling for `GuildAuditEntryCreate` events.
- Discord Player loads extractors manually.

## [1.3.9]

### Added

- Added thumbnails and `requestedBy` information to `/nowplaying`.
- Added a command for toggling player debug state.
- Added handling for `GuildAuditEntryCreate` events.

### Changed

- Moved guild playback logic to `PlayerHandler`.
- Added the missing `NOTICE` handling to `EventHandler`.

### Fixed

- Fixed undefined audit-log values when a role is deleted during a `GuildMember` update.

## [1.3.8]

### Changed

- Updated Discord Player, equalizer, and extractor dependencies.
- Switched to Discord Player's `usePlayer()` API.

### Fixed

- Added ffmpeg-static to fix early track termination.

## [1.3.7]

### Added

- Added the `/warn` command and documentation.

[2.0.4]: https://github.com/febkosq8/Jappan/compare/v2.0.3...HEAD
[2.0.3]: https://github.com/febkosq8/Jappan/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/febkosq8/Jappan/compare/v2.0.1...v2.0.2
[2.0.0]: https://github.com/febkosq8/Jappan/releases/tag/v2.0.0
[1.4.5]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.5
[1.4.4]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.4
[1.4.3]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.3
[1.4.2]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.2
[1.4.1]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.1
[1.4.0]: https://github.com/febkosq8/Jappan/releases/tag/v1.4.0
[1.3.9]: https://github.com/febkosq8/Jappan/releases/tag/v1.3.9
[1.3.8]: https://github.com/febkosq8/Jappan/releases/tag/v1.3.8
[1.3.7]: https://github.com/febkosq8/Jappan/releases/tag/v1.3.7

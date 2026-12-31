# Changelog

## 1.1.1 - 2026-12-31

### Security

- Updated the dependencies, which closes 14 known vulnerabilities (2 critical, 9 high, 3 moderate). The tools and the login work as before.
- The Docker image is based on Node.js 24, as Node.js 18 no longer gets security updates.

## 1.1.0 - 2026-12-31

Since Xert API 1.7 (19 October 2026) the shared login `xert_public`, which `npm run setup-auth` uses, returns only fixed demo data. To get your own data again, create a client key and secret in Xert ([Integrations → My App](https://www.xertonline.com/integrations/myapp)) and set `XERT_CLIENT_ID` and `XERT_CLIENT_SECRET`; see the README.

### Added

- Login with your own Xert client key and secret (`client_credentials` grant), which returns your real activities and workouts. Contributed by [@se6ul6a](https://github.com/se6ul6a) in [#9](https://github.com/Milofax/xert-mcp/pull/9).
- Docker support.

### Fixed

- Tokens in `.env` are used even if no `xert-tokens.json` exists. Contributed by [@TheNightAngel17](https://github.com/TheNightAngel17) in [#8](https://github.com/Milofax/xert-mcp/pull/8).
- `npm run build` works on Windows. Contributed by [@TheNightAngel17](https://github.com/TheNightAngel17) in [#8](https://github.com/Milofax/xert-mcp/pull/8).
- The errors for a missing or expired login name the way to your real data.
- Refreshed tokens are kept in `xert-tokens.json`, and a read-only container no longer crashes the refresh.
- `xert-list-activities` returns the activities of a range that starts and ends on the same day.
- `xert-list-activities` accepts `daysAgo` without `from` and `to`.

## 1.0.0 - 2026-01-08

First release.

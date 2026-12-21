# WWZ Energy

`wwz_energy` is a Home Assistant custom integration for WWZ smart meters.
It is distributed through HACS from `Lextum/hacs_wwz`.
The integration polls hourly electricity consumption and writes external statistics for the Home Assistant Energy Dashboard.
When cost tracking is enabled, it also fetches published WWZ residential tariffs and writes hourly cost statistics in CHF.

## Architecture

All integration code is in `custom_components/wwz_energy/`.
The integration creates no sensor entities, so `sensor.py` is empty.
`WwzEnergyCoordinator` registers a no-op listener so its hourly refresh runs.

- `api.py` implements `WwzApiClient` for authentication, meter discovery, and hourly data requests.
- `coordinator.py` polls hourly and writes external consumption and cost statistics to the recorder.
- `config_flow.py` handles initial setup, options, re-authentication, and credential reconfiguration.
- `tariff.py` fetches annual residential tariff JSON from `www.wwz.ch` and calculates CHF/kWh rates.
- `const.py` defines portal URLs, config keys, defaults, and Canton of Zug municipalities.
- `__init__.py` sets up the client and coordinators and clears statistics when an entry is removed.

`test_api.py` and `test_debug.py` run standalone against the live WWZ portal for manual debugging.
`pyproject.toml` declares `aiohttp` and `homeassistant` on Python 3.14+ for local development with `uv`.
`custom_components/wwz_energy/manifest.json` holds the integration version used by Home Assistant and HACS.

## WWZ portal and authentication

The portal is at `https://www.wwz.ch/energieportal`.
Login uses OAuth2 with PKCE through Airlock IAM at `https://cockpit.wwz.ch/auth-login/rest/public/authentication`.

1. `GET https://www.wwz.ch/energieportal` and capture the query string from the redirect to `/authorize`.
2. `POST /oauth2/authorization-servers/wwz/authorize` with `{"queryString": ...}` to start the IAM flow.
3. `POST /password/check` with `username` and `password`.
4. `POST /oauth2/authorization-servers/wwz/authorize` again and read `code` and `state` from the `X-Forward-URL` header.
5. `POST https://www.wwz.ch/api/authorization/readtoken` with `code` and `state` as multipart form data to receive the `.ASPXAUTH` session cookie.
6. `GET` `/api/stromportal/contractaccounts`, `/api/stromportal/getMeterPoints`, and `/api/stromportal/getMeterPointId` to warm up server state and discover the meter ID.

Hourly consumption comes from `https://www.wwz.ch/api/stromportal/getDiagramValues`.
A data request that fails for any reason re-authenticates and retries once.
`WwzApiClient` raises `WwzApiError` for server errors such as HTTP 503.
A 400, 401 or 403 from `/password/check` raises `WwzAuthError`, except `USER_TEMPORARILY_LOCKED`, which raises `WwzApiError`.
In `__init__.py`, `WwzAuthError` raises `ConfigEntryAuthFailed` for re-authentication, and `WwzApiError` raises `ConfigEntryNotReady`.

A persistent HTTP 503 or missing login redirect can mean WWZ changed the portal again.
When login breaks, check the redirects from `https://www.wwz.ch/energieportal` first.

## Commits

- Commit messages follow the `commit` skill (Conventional Commits).
- Subjects take no scope (`type: summary`), except `chore(deps)` for dependency updates.
- Enable `.githooks/pre-commit` once per clone with `git config core.hooksPath .githooks`. The hook formats and lints the staged Python with ruff and applies its fixes, but only checks files that also have unstaged changes.
- The hook and CI run the same ruff version, locked in `uv.lock`.

## Releases

- Releases follow the `release` skill.
- The version lives in `custom_components/wwz_energy/manifest.json` and in `pyproject.toml`: set both.
- CI validates the integration with hassfest, HACS and ruff but builds nothing: HACS installs the tagged source of the GitHub release.

Release notes use the sections `## Breaking Changes`, `## Features` and `## Fixes`, leaving out empty ones, with one line per bullet.
Include `## Breaking Changes` when any of these apply, and state in each bullet what the user must do:
- Entities are removed or renamed.
- A config flow change requires a new setup.
- History data is lost.
- Users will notice changed behaviour.

To install a specific release on Home Assistant without waiting for a HACS refresh, run:

```bash
haus update install update.wwz_energy_update --version v<version>
```

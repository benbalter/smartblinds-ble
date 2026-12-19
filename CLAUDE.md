# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Local, hub-free & cloud-free BLE control of **MySmartBlinds / Tilt** shade motors, so they keep working after the (winding-down) vendor cloud dies. Two layers: this `smartblinds-ble` async, `bleak`-based Python library, and the `ha-smartblinds-ble` HACS integration (separate repo, working). Unofficial, not affiliated with the vendor. Apache-2.0; a modern async port of `dnschneid/pysmartblinds` (see `NOTICE`) plus a vendored MIT Tilt codec.

On PyPI as [`smartblinds-ble`](https://pypi.org/project/smartblinds-ble/) (0.1.3), published by `release.yml` via Trusted Publishing on a `v*` tag. Per-release behaviour changes live in `CHANGELOG.md` — update it with the version bump.

## ⚠️ Two protocols, two very different maturity levels

Never generalize a claim from one to the other — most documentation bugs in this repo have been exactly that mistake.

- **Tilt roller shades** (advertise `RollerSh`) — **WORKING, verified on hardware
  2026-09-11.** Four shades authenticate, report live position/battery, and move on
  command through an ESPHome Bluetooth Proxy. Code: `src/smartblinds_ble/tilt/`.
  These shades **do** report real state, so the HA cover is a genuine position
  cover and must **not** be `assumed_state`.
- **Legacy MySmartBlinds tilt motors** (advertise `SmartBlind_DFU`) —
  **UNVERIFIED.** Reverse-engineered in 2018 against firmware 2.0; the constants in
  `const.py` and the GATT writes in `blind.py` are a *hypothesis*, marked as such.
  Do not describe them as working. `docs/ROADMAP.md` M0-L lists what would settle
  it; nobody has legacy hardware to test with. This path is open-loop (reads return
  `0xFF`), so *its* position is tracked optimistically.

## Commands

- Install (dev): `pip install -e ".[dev]"`
- Test: `pytest -q` — single: `pytest tests/test_protocol.py::test_set_tilt_writes_key_then_position`
- Lint (the CI gate): `ruff check .`
  - CI deliberately does **not** run `ruff format --check` — this ruff version reformats Python inside markdown code blocks, which is brittle for the docs.
- Run a tool without installing (src/ layout needs the path): `PYTHONPATH=src python -m smartblinds_ble.tools.find_key`
- CLIs (`[project.scripts]`): `smartblinds-find-key` (BLE brute-force key discovery), `smartblinds-import-cloud` (legacy-cloud key export; flags `--debug`, `--include-deleted`, `--token`), `smartblinds-import-tilt` (**Tilt**-cloud key export; flags `--debug`, `--include-bridges`, `--access-token`).
- CI: `.github/workflows/ci.yml` runs `ruff check` + `pytest` on Python 3.11/3.12/3.13.

## Architecture

- `tilt/` — the **working** Tilt path: `protocol.py` (vendored MIT codec from
  `Sunrise-Labs-Dot-AI/tilt-local-bridge`, byte-for-byte — do not "clean up") and
  `ble.py` (`TiltShadeClient`, async transport, `mac + key`). Encrypted session:
  HMAC-SHA256 key proof, then AES-128-CTR. `set_position_and_read_status` returns
  while the shade is **still travelling** — accepted ≠ arrived; it raises only if
  the shade never moved toward the target. Never verify by re-sending.
  `client_factory` may be sync or async and may return an **already connected**
  client: an awaitable result is awaited and `connect()` is skipped when the client
  reports connected. It exists so callers can connect via
  `bleak_retry_connector.establish_connection()` — a bare `BleakClient.connect()`
  leaks an ESPHome proxy connection slot on failure, and a proxy only has three
  (that took the live proxy down on 2026-09-12).
- `blind.py` — `SmartBlind`, the **legacy** (unverified) async `bleak` client. Takes a
  `BLEDevice` (not just an address) so connections route through Home Assistant /
  ESPHome Bluetooth proxies.
  Every op: connect → write key (handle `0x001b`) → write a position byte 0–200 (handle
  `0x001f`) → disconnect. **Open-loop**: legacy motors don't report state (reads
  return `0xFF`), so `position` is tracked optimistically. (Tilt shades are not
  open-loop — see above.)
- `const.py` — protocol constants, all flagged UNVERIFIED. `scanner.py` — discover
  `SmartBlind_DFU` devices.
- `cloud.py` + `tools/import_cloud.py` — **optional** (`[cloud]` extra) key export from
  the *legacy* vendor cloud, isolated so the core stays cloud-free.
  `tilt_cloud.py` + `tools/import_tilt.py` — the same for **Tilt** accounts, but
  stdlib-only, so it needs no extra. See "Two backends" below.
- `tools/find_key.py` — cloud-independent BLE brute-force of the first key byte.
- `contrib/mitm_tilt_addon.py` — mitmproxy addon for reversing the Tilt cloud API; auto-redacts secrets, writes `tilt-capture/`.
- `docs/` — `PROTOCOL.md` (Part 1 = legacy, unverified; Part 2 = Tilt, verified), `ROADMAP.md` (Tilt track shipped; legacy M0-L still open), `CAPTURE.md` (definitive field notes for capturing the protocol; read before attempting either a network-MITM or BLE capture).

## Two backends / device generations (critical, non-obvious)

The hardware split into two ecosystems that do **not** share a data backend:

- **Legacy "MySmartBlinds"** → cloud `api.mysmartblinds.com` (GraphQL). `cloud.py`
  targets this. Key is short (first byte often suffices → brute-forceable). BLE is
  plaintext (`0x001b`/`0x001f`).
- **Newer "Tilt"** → cloud `api.tiltsmarthome.com/v2/store/tilt`. **Same Auth0 tenant**
  (`mysmartblinds.auth0.com`), so a legacy login *succeeds* but returns 0 devices for
  Tilt users. Store: `rooms[].rollerShades[]`/`bridges[]`, each `{id = BLE MAC, name,
  pairingKey}`; the 32-byte `pairingKey` is the key for the encrypted, authenticated
  Tilt BLE session (see `tilt/` above), unlike the plaintext legacy protocol. Use `access_token` (id_token → 401).

Implications: `cloud.py` only serves *legacy* accounts; `tilt_cloud.py` serves Tilt
ones. The key is `audience` — ask Auth0 for `Tilt Settings Storage API` with the
app's public client_id `Owjr4yOJ2HauKaQhBpICgmfTf7naJsRd` and the password-realm
grant, and the same credentials that return zero legacy devices return the whole
Tilt store. `tilt_cloud.py` is stdlib-only (no extra, unlike `cloud.py`) and is
**not** exported from `__init__` so the core stays cloud-free. Every request
parameter came from a capture of the app's own login; parsing is covered by tests
against the captured store shape.
The **Tilt bridge is a
cloud-only AWS IoT MQTT client with no local API** (verified: all ports closed) — it is
**not** a local control path. Direct BLE is the only durable local path.

## Conventions / gotchas

- **ruff broad-except**: an `except Exception` that **re-raises** must NOT have
  `# noqa: BLE001` (RUF100 flags it unused); one that swallows / `sys.exit`s **must**.
  `BLE001` is enabled here; `PLC0415` (lazy import) is not.
- `__all__` must be sorted per RUF022 (SCREAMING_SNAKE, then CamelCase, then lowercase;
  alphabetical within each group).
- **Cloud dep**: PyPI `smartblinds-client` is stale (0.6, 2019; won't log in). Install
  the docBliny fork from git; the `[cloud]` extra pin is a floor only (a git URL can't
  live in a PyPI-published extra).
- **Secrets**: `*-keys.json` and `.pklg`/`.pcap` traces contain keys; `tilt-capture/`
  is redacted but still holds emails/MACs/room names — all gitignored, keep them out.
- **Python**: `requires-python >=3.11`; the `type X = Y` statement (3.12+) breaks older
  parsers — avoid it.
- **Releasing** (only after Ben approves the release, since pushing the tag
  publishes immediately): bump `version` in `pyproject.toml`, then push a signed `v*` tag
  (`git tag -m … vX.Y.Z`; this repo signs tags, so `-m` is required). `release.yml`
  builds and publishes to PyPI on its own. The pending-publisher form on pypi.org
  must exist *before* the first run of a new project, or the run fails
  `invalid-publisher`; re-running the same run after adding it is enough.

# neakasa-litterbox-blood (`blood` branch of `neakasa-litterbox-rs`)

*May your latency be low, your effects be typed, and your litter throughput high.*

A native [Blood](https://blood-lang.org) port of
[pvnick/neakasa-litterbox-rs](https://github.com/pvnick/neakasa-litterbox-rs)
(itself ported from Rodrigo Roque's
[Neakasa Litterbox Python SDK](https://github.com/roquerodrigo/neakasa-litterbox-sdk)),
complete with a standalone `neakasa-api` CLI. Includes authentication, Aliyun IoT
and OpenAccount signing, device status and controls, cat profiles, weight updates,
visit history, Android session import, and TLS-verified MQTT 3.1.1 status streaming.

> [!WARNING]
> **Blood is early pre-alpha (`v0.0.26`) with unaudited cryptography and TLS.**
> This port uses Blood's `std.crypto`, `http`, `tls`, and `tls.io` packages along
> with a pure-Blood AES-128-CBC implementation and MQTT 3.1.1 wire codec. Do not
> use pre-alpha cryptography or TLS in production.

## Why Blood? Because the cat cannot wait — and refuses to write lifetime annotations.

The Rust port proved that a compiled executable is essential when your primary
stakeholder is standing in a box of sand. This port takes the next logical step
into [Blood](https://github.com/anomalyco/blood): compile-time ownership and
linearity checking without a garbage collector or lifetime parameters, explicit
capability contracts (`needs { http.Client, std.sys.Clock, ... }`), and
zero `unsafe` blocks.

Because every side effect—HTTP (`http.Client`), MQTT (`neakasa.mqtt.MqttSession`),
clock (`std.sys.Clock`), filesystem (`std.sys.Fs`), and stdio (`std.sys.Stdio`)—is
declared in function signatures, the entire SDK and CLI test suite runs offline
using Blood's `provide { ... }` layers with zero network calls or real device I/O.

## Architecture

| Module | Namespace | Responsibility |
| --- | --- | --- |
| `src/constants.blood` | `neakasa.constants` | App protocol constants and bundled GlobalSign Root CA PEM |
| `src/error.blood` | `neakasa` | Typed `Error` enum with redacted `Show`, REST & IoT unwrappers |
| `src/json.blood` | `neakasa.json` | Defensive JSON accessors over `std.json.Value` |
| `src/aes.blood` | `neakasa.aes` | Pure-Blood FIPS 197 AES-128-CBC (zero-padded / no-padding) |
| `src/auth.blood` | `neakasa.auth` | REST, Aliyun IoT, OpenAccount, and MQTT HMAC/MD5/AES signing & RFC 7231 HTTP dates |
| `src/models.blood` | `neakasa` | `Region`, `DeviceRole`, `CatGender`, `RecordType`, `OperatingState`, `WeightUnit`, `UserInfo`, `LoginResult`, `Device`, `Cat`, `ToiletRecord`, `DailyStatistics`, `DeviceStatus`, `StatusUpdate` |
| `src/state.blood` | `neakasa.state` | Atomic `0700`/`0600` session storage compatible with Python/Rust state files + Android XML/AES-128-GCM import |
| `src/transport.blood` | `neakasa.transport` | HTTPS-enforced transport over Blood's `http.Client` service |
| `src/mqtt.blood` | `neakasa.mqtt` | Pure-Blood MQTT 3.1.1 wire codec, linear TLS live layer (`tls.io`), and mockable `MqttSession` service |
| `src/stream.blood` | `neakasa.stream` | `StatusStream`, `ReconnectPolicy`, `StreamOptions`, MQTT credential derivation, push filtering |
| `src/client.blood` | `neakasa` | `NeakasaClient` with login, Aliyun 4-step handshake, session refresh, device controls, cat profiles, and history |
| `src/cli.blood` | `neakasa.cli` | Standalone `neakasa-api` CLI entry point (`neakasa.cli.main`) |

## Build and run

Requires [Blood `v0.0.26`](https://github.com/anomalyco/blood) and Clang 16+:

```bash
blood check
blood test
blood build -o neakasa-api
./neakasa-api --help
./neakasa-api cats
./neakasa-api status
./neakasa-api history
```

The CLI shares the same private state directory (`~/.local/state/neakasa-api`,
overridable via `--state-dir PATH`) and JSON formats (`session.json`, `device.json`,
optional `credentials.json`) as the Python and Rust implementations. Sessions are
written atomically with mode `0600` inside a `0700` directory, and the CLI enforces
the US app API endpoint guard (`https://usapi.neakasapet.com/api`).

```bash
# Re-authenticate using saved credentials if a session expires:
./neakasa-api --login cats

# Update a specific cat's weight with before/after profile verification:
./neakasa-api set-cat-weight --cat-id <ID> --weight <WEIGHT> --unit <kg|lb> --zone-seconds <UTC_OFFSET_SECONDS>

# Stream MQTT property updates:
./neakasa-api watch
```

## Verification

```bash
blood check
blood test
blood build -o neakasa-api
```

The test suite in `tests/` verifies:
- **`tests/parity_tests.blood`** — Byte-for-byte parity against the original Python/Rust fixtures in `tests/fixtures/` (`crypto.json`, `models.json`, `android.json`): AES-128-CBC (empty, aligned, UTF-8), double-MD5, session tokens, RFC 7231 HTTP dates, IoT & OpenAccount signatures, MQTT bootstrap auth, all domain models, Android XML + AES-128-GCM session import, redacted `Show`, atomic `0700`/`0600` session writes, and bounded reconnect backoff.
- **`tests/client_tests.blood`** — Full mocked `http.Client.Stub` tests for HTTPS validation, REST/IoT error dispatch, full login + 4-step EU Aliyun gateway handshake, devices, cats, toilet records, statistics, `set_cat_weight` validation, and `set_auto_clean` config preservation.
- **`tests/stream_tests.blood`** — MQTT 3.1.1 packet codec roundtrips (including multi-byte remaining lengths) and `StatusStream` lazy start/stop, account binding, push dispatch, and automatic reconnect.
- **`tests/cli_tests.blood`** — `--help`, missing state directory (`StateError` JSON with empty stderr), endpoint guard (`ValidationError` without leaking tokens), `cats` JSON output, and `set-cat-weight` verification.

## Attribution

- Original Python SDK: [roquerodrigo/neakasa-litterbox-sdk](https://github.com/roquerodrigo/neakasa-litterbox-sdk)
- Rust port (forked history): [pvnick/neakasa-litterbox-rs](https://github.com/pvnick/neakasa-litterbox-rs)
- Blood language: [anomalyco/blood](https://github.com/anomalyco/blood)

MIT licensed; the upstream copyright notice is retained in `LICENSE`.

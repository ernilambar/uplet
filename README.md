# Uplet

CLI tool to check that a URL is up and the page really exists.

[![Latest release](https://img.shields.io/github/v/release/ernilambar/uplet?style=flat&logo=github&label=release&color=007ec6)](https://github.com/ernilambar/uplet/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/ernilambar/uplet/ci.yml?branch=main&style=flat&logo=github&label=CI)](https://github.com/ernilambar/uplet/actions/workflows/ci.yml)
[![macOS 15 or later, Apple Silicon](https://img.shields.io/badge/macOS%2015%2B-Apple%20Silicon-007ec6?style=flat&logo=apple)](#requirements)
[![License](https://img.shields.io/github/license/ernilambar/uplet?style=flat&label=License&color=007ec6)](LICENSE)

## Features

- **Catches fake "page found" responses.** Sites that return success for
  a missing page are reported as missing anyway.
- **Clear results.** Plain text for reading, `--json` for scripts, and
  exit codes that work with monitoring tools as-is.
- **One file, nothing to set up.** A single binary with no dependencies
  and no config.

## Requirements

- macOS 15 or later (Apple Silicon).

## Install

### Homebrew

```sh
brew tap ernilambar/tap
brew trust ernilambar/tap
brew install ernilambar/tap/uplet
uplet --version
```

### From a release

```sh
curl -fL -o uplet https://github.com/ernilambar/uplet/releases/latest/download/uplet-darwin-arm64
sudo xattr -d com.apple.quarantine /usr/local/bin/uplet 2>/dev/null || true
chmod +x uplet
sudo mv uplet /usr/local/bin/
uplet --version
```

To build from source, see [CONTRIBUTING.md](CONTRIBUTING.md#development).

## Usage

### `uplet check`

```
uplet check <url> [--json] [--timeout <duration>]
```

```console
$ uplet check https://example.com
OK  https://example.com
  status_code:    200
  response_time:  68ms
  reason:         ok (ok)
```

Exit codes (standard monitoring-plugin convention):

| Code | Meaning  | When                                             |
| ---- | -------- | ------------------------------------------------- |
| 0    | OK       | site up, page exists                              |
| 1    | WARNING  | site up, page missing (404, soft-404, other 4xx)  |
| 2    | CRITICAL | definitively down / unregistered / blocked        |
| 3    | UNKNOWN  | bad URL format, or indeterminate (timeout)        |

### `uplet serve`

```
uplet serve [--port <port>]   # default 54321, binds to 127.0.0.1 only
```

The server has no authentication. Its only access control is binding to
`127.0.0.1` and rejecting requests whose `Host` isn't `127.0.0.1`. Don't
put it behind a reverse proxy or forward the port: anyone who can reach it
can make uplet send HTTP requests on your behalf.

```console
$ curl -X POST 127.0.0.1:54321/v1/check \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://example.com"}'
{"url":"https://example.com","valid_format":true,"site_up":true,"page_exists":true,"status_code":200,"response_time_ms":56,"reason":"ok","reason_code":"ok","attempts":2}
```

The response schema is additive-only within `/v1`; a breaking change ships
as `/v2/check`. See [CONTRIBUTING.md](CONTRIBUTING.md#api-contract) for
`reason_code` values and server-level errors.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © [Nilambar Sharma](https://www.nilambar.net)

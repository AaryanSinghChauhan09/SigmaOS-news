# SigmaOS-news

SigmaOS news component - SigmaOS news feed and announcement management.

## Features

- News feed management with author tracking
- Recent news listing with configurable limit
- News item validation (title, URL required)
- JSON persistence at `$XDG_STATE_HOME/sigmaos/news.json`

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

## CLI Usage

```sh
sigmaos-news add <id> <title> <url> <author> [content]
sigmaos-news remove <id>
sigmaos-news list
sigmaos-news recent [limit]
sigmaos-news save
sigmaos-news load
```

## License

GPL-3.0-or-later

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers

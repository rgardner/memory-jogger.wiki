# Introduction

Memory Jogger uses the common Rust [`log`](https://crates.io/crates/log) facade and [`env_logger`](https://crates.io/crates/env_logger) implementation. Logs are written to stderr.

# Changing the log levels

To change the log levels locally, set the `RUST_LOG` variable, e.g.:

```sh
export RUST_LOG=pc_send_digest_email=debug,pocket_cleaner=debug
```

To change them in production, update the `RUST_LOG` environment variable in Heroku:

```sh
heroku config:set RUST_LOG=pc_send_digest_email=debug,pocket_cleaner=debug
```

# Guidance on log levels

See this [Stack Overflow post](https://stackoverflow.com/a/8021604/4228400)
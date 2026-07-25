# log

A small Go logging wrapper built on [charmbracelet/log](https://github.com/charmbracelet/log) with **colorful terminal output** and **nested child loggers.**

> License? **Public Domain**

## Features

- **Pastel colors** — each root logger gets a randomly generated two-color style (prefix + separator) via [lipgloss](https://github.com/charmbracelet/lipgloss) and [gamut](https://github.com/muesli/gamut).
- **Nested prefixes** — `Child()` builds hierarchical loggers (`main/database`, `main/server`, …) so you can see which part of the app emitted a line.
- **Structured key–value fields** — pass `key, value` pairs after the message title, same as charmbracelet/log.
- **Standard levels** — `Info`, `Warn`, `Error`, and `Fatal` on `Logger`; package-level `Fatal` for quick exits.

## Installation

```bash
go get github.com/noPerfection/log
```

Requires Go 1.19+.

## Quick start

```go
package main

import (
	log "github.com/noPerfection/log"
)

func main() {
	root, err := log.New("main", true)
	if err != nil {
		panic(err)
	}

	db := root.Child("database")
	api := root.Child("server")

	root.Info("starting", "security_enabled", true)
	db.Info("connecting", "host", "localhost")
	api.Info("listening", "port", 443)
}
```

Example output (colors vary per run):

```text
INFO main: starting security_enabled=true
INFO main/database: connecting host=localhost
INFO main/server: listening port=443
```

## API

### `New(prefix string, timestamp bool) (*Logger, error)`

Creates a root logger writing to stdout. `prefix` appears on every line; set `timestamp` to include timestamps on the root logger. A unique color style is generated for that logger tree.

### `Child(prefix string, kv ...interface{}) *Logger`

Returns a child logger that:

- Appends `/<prefix>` to the parent prefix (e.g. `main` → `main/database`).
- Reuses the parent’s color style.
- Enables timestamps on the child.
- Optionally attaches default fields via `kv` (forwarded to charmbracelet’s `With`).

```go
parent, _ := log.New("app", false)

db := parent.Child("database")
cache := parent.Child("redis", "cluster", "primary")
```

### Logging methods


| Method                                   | Description                                |
| ---------------------------------------- | ------------------------------------------ |
| `Info(title string, kv ...interface{})`  | Informational message                      |
| `Warn(title string, kv ...interface{})`  | Warning                                    |
| `Error(title string, kv ...interface{})` | Error                                      |
| `Fatal(title string, kv ...interface{})` | Error, then `os.Exit(1)`                   |
| `Write([]byte) (int, error)`             | Implements `io.Writer`; logs at Info level |
| `Prefix() string`                        | Current prefix string                      |


Package-level `log.Fatal` delegates to the underlying charmbracelet logger.

## When to use child loggers

Use a root logger for your service name, then one child per package or boundary you call into (database, HTTP server, queue worker, etc.). That keeps a single color scheme per service while making the source obvious in dense logs.

```go
main, _ := log.New("checkout", true)

payment := main.Child("payment")
inventory := main.Child("inventory")

payment.Info("charge succeeded", "order_id", "ord_123")
inventory.Info("stock reserved", "sku", "ABC-42")
```

## License

[MPL-2.0](LICENSE)
# Neighborhood Health Guide · ARA 6074

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Neighborhood Health Guide logo">

**Guide to the city's public health services.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to the city's public health services. The demo is offline and deterministic: same input, same output, every time.

- Catalog by need, not by alphabet: urgency, primary care, pharmacy, mental health, dental — the guide answers 'where do I go for this?'
- Services change hours and doors: date every entry and re-check before a long trip across the city.
- Progress is information, not pressure: a slower week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60740> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Public services to catalog in the guide** = `60.0`
- **Already cataloged** = `24.0`
- **Services cataloged per week** = `4.0`
- **Weeks of cataloging** = `6.0`

Outputs:

- **Still to catalog**: `36.0`
- **Needed per week**: `6.0`
- **Projected cataloged**: `48.0`
- **Progress so far (%)**: `40.0`

```console
$ ./bin/ara6074 demo
Neighborhood Health Guide
{"agent": "ara6074", "name": "Neighborhood Health Guide", "inputs": [60.0, 24.0, 4.0, 6.0], "result": [36.0, 6.0, 48.0, 40.0]}
$ ./bin/ara6074 calculate 60.0 24.0 4.0 6.0 1
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6074","port":60740}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Unknown routes answer JSON 404, wrong methods on known routes JSON 405, invalid input JSON 400.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first organizer: no accounts, no tracking, and no health data leaves this device. It does not replace a health professional or emergency services and gives no personalized medical recommendation. In an emergency, call the emergency services. Services change hours and doors: date every entry and re-check before a long trip across the city.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).

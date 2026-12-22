# Inclusive Meetings Guide · ARA 3889

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Inclusive Meetings Guide logo">

**Interactive guide to accessible meetings good practices with examples and frequently asked questions.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive guide to accessible meetings good practices with examples and frequently asked questions. The demo is offline and deterministic: same input, same output, every time.

- Good practice examples should show the before and after, not only the rule.
- Frequently asked questions are best written from real questions people asked.
- Plain language is an accessibility feature, not a simplification for its own sake.
- Link every recommendation to a way to test it with the people affected.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38890> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Guide topics** = `15.0`
- **Minutes per topic** = `42.0`
- **Frequently asked questions** = `20.0`
- **Worked examples** = `10.0`

Outputs:

- **Reading time (min)**: `630.0`
- **Topics + FAQs + examples**: `45.0`
- **Examples per topic**: `0.67`
- **Reading time (hours)**: `10.5`

```console
$ ./bin/ara3889 demo
Inclusive Meetings Guide
{"agent": "ara3889", "name": "Inclusive Meetings Guide", "inputs": [15.0, 42.0, 20.0, 10.0], "result": [630.0, 45.0, 0.67, 10.5]}
$ ./bin/ara3889 calculate 15.0 42.0 20.0 10.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3889","port":38890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).

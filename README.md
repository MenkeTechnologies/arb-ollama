```
 ██████╗ ██╗     ██╗      █████╗ ███╗   ███╗ █████╗ 
██╔═══██╗██║     ██║     ██╔══██╗████╗ ████║██╔══██╗
██║   ██║██║     ██║     ███████║██╔████╔██║███████║
██║   ██║██║     ██║     ██╔══██║██║╚██╔╝██║██╔══██║
╚██████╔╝███████╗███████╗██║  ██║██║ ╚═╝ ██║██║  ██║
 ╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝╚═╝  ╚═╝
```

[![arb](https://img.shields.io/badge/arb-package-05d9e8?style=flat-square)](https://github.com/MenkeTechnologies/arb)
![type](https://img.shields.io/badge/self--sourcing-dashboard-9b5de5?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-ff2a6d?style=flat-square)

### `WHICH LLMS ARE RESIDENT IN YOUR LOCAL OLLAMA SERVER, RIGHT NOW`

> *"The models loaded in your Ollama server, streamed live from `ollama ps`."*

Watches the models currently held in the local Ollama LLM server — the same view `ollama ps` prints, refreshed on a timer. It is **self-sourcing**: it runs its own data command on a schedule, so nothing needs to be piped in — launch it and the pane fills itself. This is an `arb` package — a dashboard for [`arb`](https://github.com/MenkeTechnologies/arb), the pipeline-to-TUI language on the fusevm bytecode VM.

### [`arb`](https://github.com/MenkeTechnologies/arb) &middot; [`arb-registry`](https://github.com/MenkeTechnologies/arb-registry)

---

## Table of Contents

- [\[0x00\] Overview](#0x00-overview)
- [\[0x01\] Install](#0x01-install)
- [\[0x02\] Usage](#0x02-usage)
- [\[0x03\] The Spec](#0x03-the-spec)
- [\[0x04\] How It Works](#0x04-how-it-works)
- [\[0xFF\] License](#0xff-license)

## [0x00] OVERVIEW

`ollama` is a single-pane arb dashboard over the local Ollama runtime. It surfaces the set of models the server currently has resident in memory — name, size, processor, and expiry as reported by `ollama ps` — and keeps that view current without any manual refresh, so you can see at a glance what is loaded and holding VRAM.

## [0x01] INSTALL

```sh
arb install ollama   # from the arb-registry git index
arb search ollama
```

## [0x02] USAGE

```sh
arb ollama                      # run it (self-sourcing)
arb ollama --serve              # browser dashboard
arb ollama --html > ollama.html # static HTML
```

## [0x03] THE SPEC

```arb
# ollama — models currently loaded in the local Ollama server, from `ollama ps`.
! ollama ps every 3s
tail .models
source .models { in }
grid .models -row 0 -col 0
```

- `! ollama ps every 3s` is the self-source: arb runs `ollama ps` every 3 seconds and feeds its stdout into the `.models` stream, so the dashboard supplies its own data on the timer.
- `tail .models` is the widget: a scrolling `tail` view bound to the `.models` stream, rendering the latest `ollama ps` output as it arrives.
- `source .models { in }` is the query pipeline for the stream; `{ in }` passes the incoming lines straight through unshaped to the widget.
- `grid .models -row 0 -col 0` places the `.models` widget in the layout grid at row 0, column 0 — the single cell of this dashboard.

## [0x04] HOW IT WORKS

The `!` self-source fires `ollama ps` on its 3-second timer and pipes the command's stdout into the `.models` stream; the `source .models { in }` pipeline shapes that stream (here a pass-through), the `tail` widget renders it, and `grid` positions it. arb compiles the whole spec — timer, pipeline, layout — down to fusevm bytecode and JITs the hot compute path through Cranelift.

## [0xFF] LICENSE

MIT.

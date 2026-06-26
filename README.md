# rtorrent-ci

Unofficial CI builds of upstream [rakshasa/rtorrent](https://github.com/rakshasa/rtorrent)
+ [libtorrent](https://github.com/rakshasa/libtorrent), in every supported variant — for
testing and stack-trace reporting. **Not** official releases.

This repo is intentionally **standalone**: the workflow clones rakshasa directly, so it is
decoupled from the `xirvik/rtorrent` fork and survives any fork re-sync.

## Variants

`{amd64, arm64} × {xmlrpc-c, tinyxml2} × {debug, stripped}` — 8 binaries per run.

- Built in a `debian:13` container, so the dynamic deps match the production fleet ABI.
- **libtorrent is statically linked**; everything else (libstdc++, libcurl, ncurses, …) is dynamic.
- `debug` keeps full symbols (gdb/perf/addr2line-ready); `stripped` is ~⅓ the size.
- `xmlrpc-c` is what the fleet runs; `tinyxml2` is the lighter alternative XML-RPC backend.

## Download

The **[`latest`](../../releases/tag/latest)** rolling pre-release has all variants attached —
anonymous, permanent, no login. Stable URLs, e.g.:

```
https://github.com/xirvik/rtorrent-ci/releases/download/latest/rtorrent-amd64-xmlrpc-c-debug
```

Per-binary provenance (rtorrent + libtorrent commit, flags, run id) is in each `*.id` and in
`MANIFEST.txt`.

## Triggers

- **Daily** (`cron`) rebuild of upstream `master`.
- **Manual** (Actions → *build* → *Run workflow*, optional `ref` input) to build any branch /
  tag / SHA — e.g. `v0.16.15`.

> RISC-V (supported upstream since 0.16.15) is not built here yet — GitHub has no native RISC-V
> runner, so it needs cross-compilation or qemu; can be added as another matrix arch later.

# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.16] - 2026-12-10

### Changed

- jolt-lang/time is pinned to v0.0.21. (#19)

## [0.1.15] - 2026-12-09

### Changed

- glimmer is pinned to v0.2.1. (#18)

## [0.1.14] - 2026-12-01

### Changed

- jolt-lang/time is pinned to v0.0.20.

## [0.1.13] - 2026-11-26

### Changed

- jolt-lang/time is pinned to v0.0.19.

## [0.1.12] - 2026-11-17

### Changed

- jolt-lang/time is pinned to v0.0.18, which has `ZoneId/of` returning a `ZoneOffset` for offset ids and fixes to the fixed-zone `normalized` and `isFixedOffset`. (#15)

## [0.1.11] - 2026-11-17

### Changed

- jolt-lang/time is pinned to v0.0.18. It keeps `jolt build --tree-shake` working for apps that require `jolt.time.fmt`. time needs jolt v0.8.24 or newer.

## [0.1.10] - 2026-11-12

### Changed

- glimmer is pinned to v0.1.8. A widget gained after its siblings is now put in slot order, including when a reused container's child changes tag.

## [0.1.9] - 2026-11-09

### Changed

- jolt-lang/time is pinned to v0.0.15, which adds Locale display names and OffsetTime field access. There is no API change here.

## [0.1.8] - 2026-11-07

### Changed

- jolt-lang/time is pinned to v0.0.13. v0.0.11 had unescaped quotes in a docstring that jolt after 0.8.24 refuses as a malformed ns form.

## [0.1.7] - 2026-10-15

### Changed

- jolt-lang/time is pinned to v0.0.11. (#9)

## [0.1.6] - 2026-10-14

### Added

- A component whose root element has an id is now a part of the page. Each stream compares its page with the last one part by part. When only parts changed, it sends just those for Datastar to swap in by id. Anything else still sends the whole page: a part added, text between parts edited, a repeated id, or a frame the client never took. A one-row change to the 300-row board goes from 4316 gzipped octets to 35. With the component cache on, a tick is 3-4x faster. Without the cache it is about 15% slower. `:component-patches false` turns this off.

### Changed

- glimmer is pinned to v0.1.6.

## [0.1.5] - 2026-10-14

### Fixed

- A closed stream is released without blocking, so it works on the fiber server. That server closes a stream's channel from a fiber while holding the channel's lock. The release step found the connection through a promise, whose deref may block, and jolt refuses that there. The release threw and the connection kept its cells. The connection is held in an atom now.

## [0.1.4] - 2026-10-14

### Fixed

- A stream that closes lets go of its cells. Before, a connection heard of its stream closing only from a failed `put!`. One whose cells never changed again, or whose next render came out the same or empty, stayed subscribed for as long as those cells lived, holding its request and render fn and being rendered again at each change. The channel now carries a transducer whose completion runs when the server closes it, and that unwatches every cell the connection watches.
- A render stops watching cells it no longer reads.
- A render the handler answers with a redirect or an error, such as a 401 once the session has ended, ends the stream.
- A put on a full sliding buffer no longer waits. The render drains the stale frame first, because jolt applies a transducer on a sliding buffer as if it were fixed.

## [0.1.3] - 2026-10-14

### Added

- Rendering runs in ticks. A render loop per `wrap-datastar` renders every dirty stream at most once per tick, however many writes landed. Before, each write queued a render for each open stream.
- `tx!` (opt-in) runs a thunk on the render loop before the tick renders, so writes and renders take turns. `:batch-fn` sees a tick's thunks together.
- `:render-threads` spreads a tick's renders over workers. The default is two, because renders stopped scaling past two threads on a 4-core machine. `bench/README.md` has the benchmark numbers.
- `jolt.datastar.html` renders hiccup and caches a component (`[f & args]`) by function and arguments across every stream. An entry records the ratoms it read and the values it saw. A hit checks them and re-reads them, so the page being rendered subscribes as if the component had run.

### Changed

- Frames go out through a sliding buffer of one, so a slow client gets the newest frame.
- `:rate-limit-ms` is still read, as the old name for `:tick-ms`.
- glimmer is pinned to v0.1.5.

## [0.1.2] - 2026-10-01

### Fixed

- The tab id and CSRF token now reach the server. The Datastar client drops a signal whose key has a dot in it, so the `jolt.datastar.tab-id` and anti-forgery-token signals never arrived. `init-opts` now declares them nested, `signals-json` nests dotted names so patched signal values arrive too, and `merge-signals` reads the nested shape the client sends.
- A root element's stream no longer goes out before its own signals are set. Hiccup writes attributes sorted, so `data-init` came ahead of `data-signals`, and Datastar applies them in that order. The `@get` now waits for a microtask.
- The tab id is made without `crypto.randomUUID` outside a secure context. That function only exists over https or on localhost, so a page served over plain http to a LAN address threw from its `data-signals` and Datastar stopped wiring up the elements after it. It falls back to a v4 UUID built from `getRandomValues`.

### Changed

- glimmer is pinned to v0.1.4, where `swap!` on a ratom is atomic, so concurrent swaps no longer lose writes.

## [0.1.1] - 2026-09-23

### Changed

- The project is relicensed under MIT.
- glimmer is pinned to v0.1.3, which makes `make-reaction` public. The `reaction` macro needs that on jolt 0.8.11, where a private var of another namespace is refused.
- jolt-lang/time is pinned to its current head, for the `:jolt/provides` declaration that jolt main needs to resolve `java.time` and `Locale` references from a dependency. glimmer is pinned for `IReactiveCell`. (glimmer#4, time#11)

## [0.1.0] - 2026-08-18

### Added

- Datastar middleware for jolt: SSE patch-elements streaming, Datastar signals parsing into `:jolt.datastar/signals`, and a `wrap-datastar` entry point that takes an options map. Attributes target the Datastar v1.0.2 client (colon syntax, such as `data-on:online__window` and `data-bind`).
- A README.

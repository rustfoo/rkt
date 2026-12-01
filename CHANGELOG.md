# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- Opt-in XML support via the `xml` feature (`rkt::serde::xml::Xml`).
- `Template::try_custom_with_preload()` in `rkt_dyn_templates`.

### Changed

- **Breaking:** `http3-preview` now uses Quinn instead of s2n-quic.
- HTTP/3 is disabled when a TLS `Resolver` is attached.
- **Breaking:** `rkt_dyn_templates` now uses Tera 2.
- **Breaking:** Mount, register, and rebase take UTF-8 `&str` bases with literal percent signs.
- **Breaking:** `uri!` encodes static route segments and rejects non-normalized literals.
- Raised the minimum versions of `tempfile` to `3.4.0` and `async-stream` to
  `0.3.3`.

### Fixed

- `Alt-Svc` is now set per Rocket instance, not per process.
- `FileServer` forwards with `404` when a request path percent-decodes to
  invalid UTF-8.

### Security

- Raised the minimum version of `bytes` to `1.11.1` to address
  [RUSTSEC-2026-0007](https://rustsec.org/advisories/RUSTSEC-2026-0007.html).
- The `tempfile` minimum also removes the dependency on `remove_dir_all` 0.5,
  affected by [RUSTSEC-2023-0018](https://rustsec.org/advisories/RUSTSEC-2023-0018.html).

## 1.3.0 - 2026-11-18

### Added

- Built-in WebSocket support behind rkt's optional `ws` feature, available as
  `rkt::ws`. The `rkt_ws` crate remains a deprecated compatibility shim for one
  full minor release cycle.

### Fixed

- Multipart file parts sent without a `Content-Type` are no longer corrupted by
  UTF-8 decoding. A part with a `filename` is now treated as data, defaulting to
  `application/octet-stream`.
- Removed dependency on ref-swap crate

## 1.2.0 - 2026-07-29

### Added

- Support for the [PROXY protocol] (v1 and v2) behind the new `proxy-proto`
  crate feature. Setting the `proxy_protocol` configuration option (env
  `ROCKET_PROXY_PROTOCOL`) to `true` requires every connection to begin with a
  PROXY protocol preamble, as sent by proxies and load balancers like HAProxy
  and AWS NLB. The forwarded client address becomes the connection's peer
  endpoint, so `Request::remote()` and `Request::client_ip()` report the
  original client address. Only enable this when all connections arrive
  through a trusted proxy that always sends the preamble; connections without
  a valid preamble are rejected, as the protocol specification requires.
- Documentation for capped uploads explaining expected behavior for HTTP/1.1
  connections in the event of the upload byte limit being reached.

### Changed

- Upgrade dependencies: tokio-tungstenite 0.30


[PROXY protocol]: https://www.haproxy.org/download/2.9/doc/proxy-protocol.txt

## 1.1.0 - 2026-07-07

### Added

- `Request::header()` and `Request::header_values()` for reading individual
  request headers cheaply, without building the full header map. Prefer these
  over `Request::headers()` in `FromRequest` implementations.
- `debug_headers` configuration option (env `ROCKET_DEBUG_HEADERS`) to enable
  logging of request and response headers. Defaults to `false`.

### Changed

- Request headers are now parsed lazily: requests whose handlers never inspect
  headers no longer pay to copy the connection's header map. Common lookups
  (`Content-Type`, `Accept`, proxy-proto, and connection upgrades) read directly
  from the parsed source.
- Request and response headers are no longer logged at the `debug` level by
  default; set `debug_headers = true` (or `ROCKET_DEBUG_HEADERS=true`) to
  restore the previous behavior.

### Removed

- Codegen UI tests that only asserted `rustc`'s own type-error output
  (`route-type-errors`, `catch_type_errors`, `from_form_type_errors`,
  `responder-types`, `typed-uri-bad-type`, `uri_display_type_errors`). These
  broke on nearly every toolchain update without guarding any of the macros'
  own diagnostics, which remain covered by the surviving UI tests.

## 1.0.1 - 2026-06-23

### Fixed

- Remove deprecated call to set\_linger

### Changed

- Upgrade dependencies: x509-parser 0.18, rand 0.10, sqlx 0.9, tokio-tungstenite 0.29

## 1.0.0 - 2026-06-04

> [!NOTE]
> `rkt` is a fork of [Rocket](https://github.com/rwf2/Rocket) `0.5.1`.

### Added

- Guide published via Docusaurus.

### Removed

- `rkt_db_pools` and `rkt_sync_db_pools` contrib crates (and their internal
  codegen crates) have been removed from the workspace.

---
sidebar_position: 12
sidebar_label: "Configuration"
---

# Configuration

Rocket's configuration system is flexible. Based on [Figment](https://docs.rs/figment/latest/figment), it
allows you to configure your application the way _you_ want while also providing
a sensible set of defaults.

## Overview

Rocket's configuration system is based on Figment's [`Provider`]s, types which
provide configuration data. Rocket's [`Config`] and [`Config::figment()`], as
well as Figment's [`Toml`] and [`Json`], are some examples of providers.
Providers can be combined into a single [`Figment`] provider from which any
configuration structure that implements [`Deserialize`] can be extracted.

Rocket expects to be able to extract a [`Config`] structure from the provider it
is configured with. This means that no matter which configuration provider
Rocket is asked to use, it must be able to read the following configuration
values:

| key                  | kind               | description                                     | debug/release default         |
|----------------------|--------------------|-------------------------------------------------|-------------------------------|
| `address`            | `IpAddr`           | IP address to serve on.                         | `127.0.0.1`                   |
| `port`               | `u16`              | Port to serve on.                               | `8000`                        |
| `workers`*           | `usize`            | Number of threads to use for executing futures. | cpu core count                |
| `max_blocking`*      | `usize`            | Limit on threads to start for blocking tasks.   | `512`                         |
| `wake_interval`      | `u32`              | Runtime wake interval in milliseconds.          | `250`                         |
| `ident`              | `string`, `false`  | If and how to identify via the `Server` header. | `"Rocket"`                    |
| `ip_header`          | `string`, `false`  | [HTTP header to read for the client IP].         | `"X-Real-IP"`                 |
| `proxy_proto_header` | `string`, `false`  | Header identifying [client to proxy protocol].  | `None`                        |
| `proxy_protocol`*    | `bool`             | Require a [PROXY protocol] preamble.            | `false`                       |
| `keep_alive`         | `u32`              | Keep-alive timeout seconds; disabled when `0`.  | `5`                           |
| `linger`             | `u32`              | Linger time in seconds. Set to `0` to disable. | `10`                          |
| `log_level`          | [`Level`]          | Max level to log. (off/error/warn/info/debug/trace, or 0-5) | `info`/`error`    |
| `cli_colors`         | [`CliColors`]      | Whether to use colors and emoji when logging.   | `"auto"`                      |
| `debug_headers`      | `bool`             | Whether to log request/response headers.        | `false`                       |
| `secret_key`         | [`SecretKey`]      | Secret key for signing and encrypting values.   | `None`                        |
| `tls`                | [`TlsConfig`]      | TLS configuration, if any.                      | `None`                        |
| `limits`             | [`Limits`]         | Streaming read size limits.                     | [`Limits::default()`]         |
| `limits.$name`       | `&str`/`uint`      | Read limit for `$name`.                         | form = "32KiB"                |
| `ctrlc`              | `bool`             | Whether `ctrl-c` initiates a server shutdown.   | `true`                        |
| `shutdown`*          | [`ShutdownConfig`] | Graceful shutdown configuration.                | [`ShutdownConfig::default()`] |


<small>* Note: the `workers`, `max_blocking`, and `shutdown.force` configuration
parameters are only read from the [default provider](#default-provider), and
the `proxy_protocol` parameter is only read when the `proxy-proto` crate
feature is enabled.</small>

[HTTP header to read for the client IP]: https://docs.rs/rkt/latest/rkt/config/struct.Config.html#structfield.ip_header
[client to proxy protocol]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.proxy_proto
[PROXY protocol]: #proxy-protocol

### Profiles

Configurations can be arbitrarily namespaced by [`Profile`]s. Rocket's
[`Config`] and [`Config::figment()`] providers automatically set the
configuration profile to "debug" when compiled in "debug" mode and "release"
when compiled in release mode, but you can arbitrarily name and set profiles to
your desire. For example, with the [default provider](#default-provider), you
can set the selected profile via `ROCKET_PROFILE`. This results in Rocket
preferring the values in the `ROCKET_PROFILE` profile.

In addition to any profiles you declare, there are two meta-profiles, `default`
and `global`, which can be used to provide values that apply to _all_ profiles.
Values provided in a `default` profile are used as fall-back values when the
selected profile doesn't contain a requested value, while values in the `global`
profile supplant any values with the same name in any profile.

[`Provider`]: https://docs.rs/figment/latest/figment/trait.Provider.html
[`Profile`]: https://docs.rs/figment/latest/figment/struct.Profile.html
[`Config`]: https://docs.rs/rkt/latest/rkt/struct.Config.html
[`Config::figment()`]: https://docs.rs/rkt/latest/rkt/struct.Config.html#method.figment
[`Toml`]: https://docs.rs/figment/latest/figment/providers/struct.Toml.html
[`Json`]: https://docs.rs/figment/latest/figment/providers/struct.Json.html
[`Figment`]: https://docs.rs/figment/latest/figment/struct.Figment.html
[`Deserialize`]: https://docs.rs/rkt/latest/rkt/serde/trait.Deserialize.html
[`Level`]: https://docs.rs/rkt/latest/rkt/config/enum.Level.html
[`Limits`]: https://docs.rs/rkt/latest/rkt/data/struct.Limits.html
[`Limits::default()`]: https://docs.rs/rkt/latest/rkt/data/struct.Limits.html#impl-Default-for-Limits
[`SecretKey`]: https://docs.rs/rkt/latest/rkt/config/struct.SecretKey.html
[`CliColors`]: https://docs.rs/rkt/latest/rkt/config/enum.CliColors.html
[`TlsConfig`]: https://docs.rs/rkt/latest/rkt/tls/struct.TlsConfig.html
[`ShutdownConfig`]: https://docs.rs/rkt/latest/rkt/shutdown/struct.ShutdownConfig.html
[`ShutdownConfig::default()`]: https://docs.rs/rkt/latest/rkt/shutdown/struct.ShutdownConfig.html#fields

## Default Provider

Rocket's default configuration provider is [`Config::figment()`]; this is the
provider that's used when calling [`rkt::build()`].

The default figment reads from and merges, at a per-key level, the following
sources in ascending priority order:

  1. [`Config::default()`], which provides default values for all parameters.
  2. `Rocket.toml` _or_ TOML file path in `ROCKET_CONFIG` environment variable.
  3. `ROCKET_` prefixed environment variables.

The selected profile is the value of the `ROCKET_PROFILE` environment variable,
or if it is not set, "debug" when compiled in debug mode and "release" when
compiled in release mode. With the exception of `log_level`, which changes from
`info` in debug to `error` in release, all of the default configuration
values are the same in all profiles. What's more, all configuration values
_have_ defaults, so no configuration is needed to get started.

As a result of `Config::figment()`, without any effort, Rocket can be configured
via a `Rocket.toml` file and/or via environment variables, the latter of which
take precedence over the former.

[`Config::default()`]: https://docs.rs/rkt/latest/rkt/struct.Config.html#method.default

### Rocket.toml

Rocket searches for `Rocket.toml` or the filename in a `ROCKET_CONFIG`
environment variable starting at the current working directory. If it is not
found, the parent directory, its parent, and so on, are searched until the file
is found or the root is reached. If the path set in `ROCKET_CONFIG` is absolute,
no such search occurs and the set path is used directly.

The file is assumed to be _nested_, so each top-level key declares a profile and
its values the value for the profile. The following is an example of what such a
file might look like:

```toml
## defaults for _all_ profiles
[default]
address = "0.0.0.0"
limits = { form = "64 kB", json = "1 MiB" }

## set only when compiled in debug mode, i.e, `cargo build`
[debug]
port = 8000
## only the `json` key from `default` will be overridden; `form` will remain
limits = { json = "10MiB" }

## set only when the `nyc` profile is selected
[nyc]
port = 9001

## set only when compiled in release mode, i.e, `cargo build --release`
[release]
port = 9999
ip_header = false
proxy_proto_header = "X-Forwarded-Proto"
# NOTE: Don't (!) use this key! Generate your own and keep it private!
#       e.g. via `head -c64 /dev/urandom | base64`
secret_key = "hPrYyЭRiMyµ5sBB1π+CMæ1køFsåqKvBiQJxBVHQk="
```

The following is a `Rocket.toml` file with all configuration options set for
demonstration purposes. You **do not** and _should not_ set a value for
configuration options needlessly, preferring to use the default value when
sensible.

```toml
[default]
address = "127.0.0.1"
port = 8000
workers = 16
max_blocking = 512
wake_interval = 250
keep_alive = 5
linger = 10
ident = "Rocket"
ip_header = "X-Real-IP" # set to `false` to disable
proxy_proto_header = false # set to `false` (the default) to disable
log_level = "info"
temp_dir = "/tmp"
cli_colors = true
debug_headers = false # set to `true` to log request/response headers
# NOTE: Don't (!) use this key! Generate your own and keep it private!
#       e.g. via `head -c64 /dev/urandom | base64`
secret_key = "hPrYyЭRiMyµ5sBB1π+CMæ1køFsåqKvBiQJxBVHQk="

[default.limits]
form = "64 kB"
json = "1 MiB"
msgpack = "2 MiB"
"file/jpg" = "5 MiB"

[default.tls]
certs = "path/to/cert-chain.pem"
key = "path/to/key.pem"

[default.shutdown]
ctrlc = true
signals = ["term", "hup"]
grace = 5
mercy = 5
```

### Environment Variables

Rocket reads all environment variable names prefixed with `ROCKET_` using the
string after the `_` as the name of a configuration value as the value of the
parameter as the value itself. Environment variables take precedence over values
in `Rocket.toml`. Values are parsed as loose form of TOML syntax. Consider the
following examples:

```sh
ROCKET_FLOAT=3.14
ROCKET_ARRAY=[1,"b",3.14]
ROCKET_STRING=Hello
ROCKET_STRING="Hello There"

ROCKET_KEEP_ALIVE=1
ROCKET_IDENT=Rocket
ROCKET_IDENT="Hello Rocket"
ROCKET_IDENT=false
ROCKET_TLS={certs="abc",key="foo/bar"}
ROCKET_LIMITS={form="64 KiB"}
```

## Configuration Parameters

### Secret Key

The `secret_key` parameter configures a cryptographic key to use when encrypting
application values. In particular, the key is used to encrypt [private cookies],
which are available only when the `secrets` crate feature is enabled.

Generating a string suitable for use as a `secret_key` configuration value is
usually done through tools like `openssl`. Using `openssl`, a 256-bit base64 key
can be generated with the command `openssl rand -base64 32`.

When compiled in debug mode, a fresh key is generated automatically. In release
mode, Rocket requires you to set a secret key if the `secrets` feature is
enabled. Failure to do so results in a hard error at launch time. The value of
the parameter may either be a 256-bit base64 or hex string or a slice of 32
bytes.

[private cookies]: ./requests/#private-cookies

### Limits

The `limits` parameter configures the maximum amount of data Rocket will accept
for a given data type. The value is expected to be a dictionary table where each
key corresponds to a data type and each value corresponds to the maximum size in
bytes Rocket should accept for that type. Rocket can parse both integers
(`32768`) or SI unit based strings (`"32KiB"`) as limits.

By default, Rocket specifies a `32 KiB` limit for incoming forms. Since Rocket
requires specifying a read limit whenever data is read, external data guards may
also choose to have a configure limit via the `limits` parameter. The
[`Json`](https://docs.rs/rkt/latest/rkt/serde/json/struct.Json.html) type, for instance, uses the
`limits.json` parameter.

A guard that hits its limit stops reading: the client keeps sending the rest of
the body, but the server never reads it. See
[capped uploads](./requests/#capped-uploads) for what that means for the
response the client receives.

### TLS

Rocket includes built-in, native support for TLS >= 1.2 (Transport Layer
Security). To enable TLS support:

  1. Enable the `tls` crate feature in `Cargo.toml`:

     ```toml,ignore
     [dependencies]
     rkt = { version = "1.3.0", features = ["tls"] }
     ```

  2. Configure a TLS certificate chain and private key via the `tls.key` and
     `tls.certs` configuration parameters. With the default provider, this can
     be done via `Rocket.toml` as:

     ```toml,ignore
     [default.tls]
     key = "path/to/key.pem"     # Path or bytes to DER-encoded ASN.1 PKCS#1/#8 or SEC1 key.
     certs = "path/to/certs.pem" # Path or bytes to DER-encoded X.509 TLS cert chain.
     ```

The `tls` parameter is expected to be a dictionary that deserializes into a
[`TlsConfig`] structure:

| key                          | required  | type                                                          |
|------------------------------|-----------|---------------------------------------------------------------|
| `key`                        | **_yes_** | Path or bytes to DER-encoded ASN.1 PKCS#1/#8 or SEC1 key.     |
| `certs`                      | **_yes_** | Path or bytes to DER-encoded X.509 TLS cert chain.            |
| `ciphers`                    | no        | Array of [`CipherSuite`]s to enable.                          |
| `prefer_server_cipher_order` | no        | Boolean for whether to [prefer server cipher suites].         |
| `mutual`                     | no        | A map with [mutual TLS] configuration.                        |

[`CipherSuite`]: https://docs.rs/rkt/latest/rkt/tls/enum.CipherSuite.html
[prefer server cipher suites]: https://docs.rs/rkt/latest/rkt/tls/struct.TlsConfig.html#method.with_preferred_server_cipher_order
[mutual TLS]: #mutual-tls

When specified via TOML or other serialized formats, each [`CipherSuite`] is
written as a string representation of the respective variant. For example,
`CipherSuite::TLS_AES_256_GCM_SHA384` is `"TLS_AES_256_GCM_SHA384"`. In TOML,
the defaults (with an arbitrary `certs` and `key`) are written:

```toml
[default.tls]
certs = "/ssl/cert.pem"
key = "/ssl/key.pem"
prefer_server_cipher_order = false
ciphers = [
    "TLS_CHACHA20_POLY1305_SHA256",
    "TLS_AES_256_GCM_SHA384",
    "TLS_AES_128_GCM_SHA256",
    "TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256",
    "TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256",
    "TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384",
    "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256",
    "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384",
    "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256",
]
```

:::warning

Rocket does not currently support SNI verification, in most instances this
does not present a significant security issue. SNI verification can be
achieved by creating a [`Fairing`] which checks the SNI exposed in the
[`Request::sni`] method.
:::

[`Fairing`]: ./fairings
[`Request::sni`]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.sni

### Mutual TLS

Rocket supports mutual TLS client authentication. Configuration works in concert
with the [`mtls`] module, which provides a request guard to validate, verify,
and retrieve client certificates in routes.

By default, mutual TLS is disabled and client certificates are not required,
validated or verified. To enable mutual TLS, the `mtls` feature must be
enabled and support configured via the `tls.mutual` config parameter:

  1. Enable the `mtls` crate feature in `Cargo.toml`:

   ```toml,ignore
   [dependencies]
   rkt = { version = "1.3.0", features = ["mtls"] }
   ```

   This implicitly enables the `tls` feature.

  2. Configure a CA certificate chain via the `tls.mutual.ca_certs`
     configuration parameter. With the default provider, this can be done via
     `Rocket.toml` as:

   ```toml,ignore
   [default.tls.mutual]
   ca_certs = "path/to/ca_certs.pem" # Path or bytes to DER-encoded X.509 TLS cert chain.
   mandatory = true                  # when absent, defaults to false
   ```

The `tls.mutual` parameter is expected to be a dictionary that deserializes into a
[`MtlsConfig`] structure:

| key         | required  | type                                                        |
|-------------|-----------|-------------------------------------------------------------|
| `ca_certs`  | **_yes_** | Path or bytes to DER-encoded X.509 TLS cert chain.          |
| `mandatory` | no        | Boolean controlling whether the client _must_ authenticate. |

[`MtlsConfig`]: https://docs.rs/rkt/latest/rkt/mtls/struct.MtlsConfig.html
[`mtls`]: https://docs.rs/rkt/latest/rkt/mtls/index.html

Rocket reports if TLS and/or mTLS are enabled as part of the endpoint it
announces at launch time:

```text
🚀 Rocket has launched on https://127.0.0.1:8000 (TCP + mTLS)
```

Once mutual TLS is properly enabled, the [`mtls::Certificate`] request guard can
be used to retrieve validated, verified client certificates:

```rust
# #[macro_use] extern crate rkt;
use rkt::mtls::Certificate;

#[get("/auth")]
fn auth(cert: Certificate<'_>) {
    // This handler only runs when a valid certificate was presented.
}
```

The [TLS example](https://github.com/rustfoo/rkt/tree/main/examples/tls) illustrates a fully configured TLS server with
mutual TLS.

:::warning[Rocket's built-in TLS supports only TLS 1.2 and 1.3.]

This may not be suitable for production use requiring legacy support.
:::

[`mtls::Certificate`]: https://docs.rs/rkt/latest/rkt/mtls/struct.Certificate.html

### Proxied TLS

The `proxy_proto_header` configuration parameter allows Rocket applications to
determine when and if a client's initial connection was likely made in a secure
context by examining the header with the configured name. The header's value is
parsed into a [`ProxyProto`], retrievable via [`Request::proxy_proto()`].

That value is in-turn inspected to determine if the initial connection was
secure (i.e, made over TLS) and the outcome made available via
[`Request::context_is_likely_secure()`]. The value returned by this method
influences cookie defaults. In particular, if the method returns `true` (i.e,
the request context is likely secure), the `Secure` cookie flag is set by
default when a cookie is added to a [`CookieJar`].

To enable this behaviour, configure the header as set by your reverse proxy or
forwarding entity. For example, to set the header name to `X-Forwarded-Proto`
via a TOML file:

```toml,ignore
proxy_proto_header = "X-Forwarded-Proto"
```

[`Request::proxy_proto()`]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.proxy_proto
[`ProxyProto`]: https://docs.rs/rkt/latest/rkt/http/enum.ProxyProto.html
[`CookieJar`]: https://docs.rs/rkt/latest/rkt/http/struct.CookieJar.html
[`Request::context_is_likely_secure()`]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.context_is_likely_secure

### PROXY Protocol

The [PROXY protocol][PROXY protocol spec] allows a TCP proxy or load balancer — HAProxy, AWS NLB,
Fly.io, and others — to convey the original client address to a backend server
by prefixing each proxied connection with a small preamble. Because the
preamble is sent on the raw transport before any application bytes, it works
below HTTP and TLS, where headers like `X-Forwarded-For` or `X-Real-IP` are
unavailable or would require the proxy to terminate TLS.

With the `proxy-proto` crate feature enabled, setting the `proxy_protocol`
configuration parameter (env `ROCKET_PROXY_PROTOCOL`) to `true` requires every
incoming connection to begin with a PROXY protocol v1 or v2 preamble; the
version is detected automatically. The forwarded address becomes the
connection's peer endpoint, which [`Request::remote()`] returns. Set
`ip_header = false` to make [`Request::client_ip()`] and the `IpAddr` guard
use that address, since a valid configured HTTP header takes precedence.

```toml,ignore
proxy_protocol = true
ip_header = false
```

::::warning[Only enable `proxy_protocol` when _all_ connections arrive through a trusted proxy that always sends the preamble.]

As the protocol specification requires, a connection that does not begin
with a valid preamble is rejected. If the preamble were optional, a client
able to bypass the proxy could spoof an arbitrary client address. This also
means that with `proxy_protocol` enabled, direct connections — a plain
`curl` against the port, for instance — are rejected; use
`curl --haproxy-protocol` or equivalent to connect directly. Proxy health
checks that speak the protocol, such as HAProxy's v2 `LOCAL` connections,
are accepted.

::::

Note that despite the similar name, the `proxy_proto_header` parameter
described in [Proxied TLS](#proxied-tls) is unrelated: it reads an HTTP header
such as `X-Forwarded-Proto` to determine the client's TLS context, while
`proxy_protocol` operates at the TCP level to recover the client's address.

[PROXY protocol spec]: https://www.haproxy.org/download/2.9/doc/proxy-protocol.txt
[`Request::remote()`]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.remote
[`Request::client_ip()`]: https://docs.rs/rkt/latest/rkt/request/struct.Request.html#method.client_ip

### Crypto Providers

Rocket's TLS support, provided by [`rustls`], allows replacing the underlying
[`CryptoProvider`] for cryptographic operations. By default, Rocket uses
[`ring`] as its `CryptoProvider`, but applications can change the default by
[installing] a different `CryptoProvider` before Rocket launches.

For example, to use `aws-lc-rs` instead of `ring`, first depend on `rustls`
directly with the `aws_lc_rs` feature enabled:

```toml
[dependencies]
rustls = { version = "0.23", features = ["aws_lc_rs"] }
```

Then, before the application starts, install the provider as the default:

```rust,ignore
# #[macro_use] extern crate rkt;

#[launch]
fn rocket() -> _ {
    let _ = rustls::crypto::aws_lc_rs::default_provider().install_default();
    rkt::build()
}
```

Rocket will use the installed default whenever TLS is operational.

[`rustls`]: https://docs.rs/rustls/latest/rustls
[`CryptoProvider`]: https://docs.rs/rustls/latest/rustls/crypto/struct.CryptoProvider.html
[`ring`]: https://docs.rs/rustls/latest/rustls/crypto/ring/index.html
[installing]: https://docs.rs/rustls/latest/rustls/crypto/struct.CryptoProvider.html#method.install_default

### Workers

The `workers` parameter sets the number of threads used for parallel task
execution; there is no limit to the number of concurrent tasks. Due to a
limitation in upstream async executers, unlike other values, the `workers`
configuration value cannot be reconfigured or be configured from sources other
than those provided by [`Config::figment()`]. In other words, only the values
set by the `ROCKET_WORKERS` environment variable or in the `workers` property of
`Rocket.toml` will be considered - all other `workers` values are ignored.

The `max_blocking` parameter sets an upper limit on the number of threads the
underlying `async` runtime will spawn to execute potentially blocking,
synchronous tasks via [`spawn_blocking`] or equivalent. Similar to the `workers`
parameter, `max_blocking` cannot be reconfigured or be configured from sources
other than those provided by [`Config::figment()`]. Unlike `workers`, threads
corresponding to `max_blocking` are not always active and will exit if idling.
In general, the default value of `512` should not be changed unless physical or
virtual resources are scarce. Rocket only executes work on blocking threads when
required, such as when performing file system I/O via [`TempFile`] or running
synchronous database queries.

[`spawn_blocking`]: https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html
[`TempFile`]: https://docs.rs/rkt/latest/rkt/fs/enum.TempFile.html

### Wake Interval

On multi-thread Tokio runtimes, rkt uses a separate thread to periodically
wake an idle worker. That worker can process I/O and timers while another
worker is blocked. Lower values can shorten stalls at the cost of more
frequent wakeups.

Set `wake_interval` to `0` to disable the waker. rkt skips it on
current-thread runtimes. The workaround requires a free worker, so a
single-worker multi-thread runtime still stalls when its worker is blocked.
Run synchronous blocking work with [`spawn_blocking`].

### Header Logging

For performance, Rocket only inspects the request headers a handler actually
uses, reading individual values (such as `Content-Type` and `Accept`) directly
from the parsed request without copying the entire header map. Requests whose
handlers never touch the headers avoid that work entirely.

Logging every request and response header defeats this optimization: it forces
the full header map to be materialized and formatted on _every_ request when
`debug` logging is enabled. To avoid paying that cost unintentionally, header logging is gated
behind its own `debug_headers` parameter, which defaults to `false`:

```toml
[default]
debug_headers = true
```

Or via the environment:

```sh
ROCKET_DEBUG_HEADERS=true cargo run
```

When enabled, request and response headers are emitted at the `debug` log level,
so [`log_level`](#default-provider) must also permit `debug` output for the
headers to appear.

:::warning

Enabling `debug_headers` logs _all_ request and response headers, including
sensitive ones such as `Authorization` and `Cookie`. This can leak credentials
and session tokens into application logs. Avoid enabling it in production, and
treat any logs captured while it is enabled as sensitive.
:::

## Extracting Values

Your application can extract any configuration that implements [`Deserialize`]
from the configured provider, which is exposed via [`Rocket::figment()`]:

```rust
# #[macro_use] extern crate rkt;

use rkt::serde::Deserialize;

#[launch]
fn rocket() -> _ {
    let rocket = rkt::build();
    let figment = rocket.figment();

    #[derive(Deserialize)]
    #[serde(crate = "rkt::serde")]
    struct Config {
        port: u16,
        custom: Vec<String>,
    }

    // extract the entire config any `Deserialize` value
    let config: Config = figment.extract().expect("config");

    // or a piece of it into any `Deserialize` value
    let custom: Vec<String> = figment.extract_inner("custom").expect("custom");

    rocket
}
```

Both values recognized by Rocket and values _not_ recognized by Rocket can be
extracted. This means you can configure values recognized by your application in
Rocket's configuration sources directly. The next section describes how you can
customize configuration sources by supplying your own `Provider`.

Because it is common to store configuration in managed state, Rocket provides an
`AdHoc` fairing that 1) extracts a configuration from the configured provider,
2) pretty prints any errors, and 3) stores the value in managed state:

```rust
# #[macro_use] extern crate rkt;
# use rkt::serde::Deserialize;
# #[derive(Deserialize)]
# #[serde(crate = "rkt::serde")]
# struct Config {
#     port: u16,
#     custom: Vec<String>,
# }

use rkt::{State, fairing::AdHoc};

#[get("/custom")]
fn custom(config: &State<Config>) -> String {
    config.custom.get(0).cloned().unwrap_or("default".into())
}

#[launch]
fn rocket() -> _ {
    rkt::build()
        .mount("/", routes![custom])
        .attach(AdHoc::config::<Config>())
}
```

[`Rocket::figment()`]: https://docs.rs/rkt/latest/rkt/struct.Rocket.html#method.figment

## Custom Providers

A custom provider can be set via [`rkt::custom()`], which replaces calls to
[`rkt::build()`]. The configured provider can be built on top of
[`Config::figment()`], [`Config::default()`], both, or neither. The
[Figment](https://docs.rs/figment/latest/figment) documentation has full details on instantiating existing
providers like [`Toml`] and [`Json`] as well as creating custom providers for
more complex cases.

:::note[You may need to depend on `figment` and `serde` directly.]

Rocket reexports `figment` and `serde` from its crate root, so you can refer
to `figment` types via `rkt::figment` and `serde` types via
`rkt::serde`. However, Rocket does not enable all features from either
crate. As such, you may need to import crates directly:

`
figment = { version = "0.10", features = ["env", "toml", "json"] }
`
:::

As a first example, we override configuration values at runtime by merging
figment's tuple providers with Rocket's default provider:

```rust
# #[macro_use] extern crate rkt;

use rkt::data::{Limits, ToByteUnit};

#[launch]
fn rocket() -> _ {
    let figment = rkt::Config::figment()
        .merge(("port", 1111))
        .merge(("limits", Limits::new().limit("json", 2.mebibytes())));

    rkt::custom(figment).mount("/", routes![/* .. */])
}
```

More involved, consider an application that wants to use Rocket's defaults for
[`Config`], but not its configuration sources, while allowing the application to
be configured via an `App.toml` file that uses top-level keys as profiles
(`.nested()`), `APP_` environment variables as global overrides (`.global()`),
and `APP_PROFILE` to configure the selected profile:

```rust
# #[macro_use] extern crate rkt;

use rkt::serde::{Serialize, Deserialize};
use rkt::fairing::AdHoc;

use figment::{Figment, Profile, providers::{Format, Toml, Serialized, Env}};

#[derive(Debug, Deserialize, Serialize)]
#[serde(crate = "rkt::serde")]
struct Config {
    app_value: usize,
    /* and so on.. */
}

impl Default for Config {
    fn default() -> Config {
        Config { app_value: 3, }
    }
}

#[launch]
fn rocket() -> _ {
    let figment = Figment::from(rkt::Config::default())
        .merge(Serialized::defaults(Config::default()))
        .merge(Toml::file("App.toml").nested())
        .merge(Env::prefixed("APP_").global())
        .select(Profile::from_env_or("APP_PROFILE", "default"));

    rkt::custom(figment)
        .mount("/", routes![/* .. */])
        .attach(AdHoc::config::<Config>())
}
```

Rocket will extract its configuration from the configured provider. This means
that if values like `port` and `address` are configured in `Config`, `App.toml`
or `APP_` environment variables, Rocket will make use of them. The application
can also extract its configuration, done here via the `Adhoc::config()` fairing.

[`rkt::custom()`]: https://docs.rs/rkt/latest/rkt/fn.custom.html
[`rkt::build()`]: https://docs.rs/rkt/latest/rkt/fn.build.html

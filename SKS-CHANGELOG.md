# SKS Vector Change Log

## 2026-05-20 - Count HTTP request timeouts as HTTP client errors

### Background

In SKS logging, a Loki sink can become effectively unavailable when its endpoint is invalid or unreachable. In this failure mode Vector may keep one request in flight until the outer Tower request timeout expires and then retry indefinitely. The timeout happens outside `HttpClient::send`, so the existing `GotHttpWarning` internal event is not emitted. Because retries are not exhausted, the sink driver also does not emit a terminal component error.

The result is that `vector_http_client_errors_total` and `vector_component_errors_total` may both stay absent while `vector_component_sent_bytes_total` does not increase.

### Changes

- Added `HttpClientRequestTimedOut` in `src/internal_events/http_client.rs`.
  - Emits `http_client_errors_total{error_kind="request_timeout"}`.
- Added `RetryLogic::on_request_timeout()` in `src/sinks/util/retries.rs`.
  - `FibonacciRetryPolicy` calls it when the service error is `tower::timeout::error::Elapsed`.
  - Added unit coverage in `sinks::util::retries::tests::timeout_error`.
- Implemented `on_request_timeout()` for Loki in `src/sinks/loki/service.rs`.
  - Loki request timeouts now increment `vector_http_client_errors_total`.
- Implemented the same hook for generic HTTP retry helpers in `src/sinks/util/http.rs`.
  - Keeps generic HTTP sinks from missing the same timeout path.

### Validation

- `cargo fmt --check`
- `git diff --check`
- `cargo test --no-default-features sinks::util::retries::tests::timeout_error --lib`
- Built release archives on `sonny@192.168.26.14` with Rust `1.92.0` and `cross 0.2.5`:
  - `x86_64-unknown-linux-gnu`: `make build-x86_64-unknown-linux-gnu` with the upstream release profile overrides `CARGO_PROFILE_RELEASE_LTO=fat`, `CARGO_PROFILE_RELEASE_CODEGEN_UNITS=1`, and `CARGO_PROFILE_RELEASE_DEBUG=false`.
  - `aarch64-unknown-linux-gnu`: upstream `fat` LTO was attempted first, but the final link was killed by the kernel on a 15 GiB RAM / 3.8 GiB swap builder. The uploaded archive uses `CARGO_PROFILE_RELEASE_LTO=thin`, `CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16`, and `CARGO_PROFILE_RELEASE_DEBUG=false`.
- Packaged with `scripts/package-archive.sh` to match the upstream archive layout.

### Build Artifacts

- `http://file.smtx.io/sks-build/archive/vector/vector-0.55.0-sks-cf8de830c-20260520-x86_64-unknown-linux-gnu.tar.gz`
  - Archive size: 49 MiB
  - Extracted binary size: 136 MiB
  - SHA256: `8cbd9ea2a7838cc3cec77e5e05f123d43f5252de6fa0ba1ebb81a03215f5419a`
  - `vector 0.55.0 (x86_64-unknown-linux-gnu)`
- `http://file.smtx.io/sks-build/archive/vector/vector-0.55.0-sks-cf8de830c-20260520-aarch64-unknown-linux-gnu.tar.gz`
  - Archive size: 59 MiB
  - Extracted binary size: 177 MiB
  - SHA256: `c6fc43d02c83df32aa572207fd7970cf689286075adc77b67156ac60395a9f8b`
  - ELF target: `ARM aarch64`
- `http://file.smtx.io/sks-build/archive/vector/vector-0.55.0-sks-cf8de830c-20260520-SHA256SUMS`

The earlier raw binary uploads named `vector-0.55.0-sks-cf8de830c-20260520-linux-amd64` and `vector-0.55.0-sks-cf8de830c-20260520-linux-arm64` were superseded. They were produced before matching the upstream release LTO/profile settings and before packaging with the upstream archive script.

### Rebase Notes

When rebasing onto upstream Vector, check these files first:

- `src/internal_events/http_client.rs`
- `src/sinks/util/retries.rs`
- `src/sinks/loki/service.rs`
- `src/sinks/util/http.rs`

If upstream has added native timeout metrics or changed the retry stack, prefer upstream behavior and keep SKS alert compatibility by ensuring HTTP sink request timeouts still increase `vector_http_client_errors_total` with a stable `error_kind`.

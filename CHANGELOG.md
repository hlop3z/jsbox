# Changelog

## 0.2.0

### Upgrading from 0.1.x

A 0.1.x `config.json` may stop the service from starting. Check these first:

- **An exposed bind needs a decision about auth.** On any address other than loopback
  (including `0.0.0.0`, the image's default), the service exits unless you set `access_token`
  or `allow_unauthenticated: true`. With a token, send `Authorization: Bearer <token>` to
  `/execute`. Only use the opt-out when something in front already authenticates callers.
- **`max_context_size` can be at most a quarter of `memory_limit`.** The old default of
  `"10mb"` with `"32mb"` of memory is now a startup error. Use `0` to derive it
  (`memory_limit / 8`), or raise `memory_limit`.

Clients need these changes:

- **`errors` is now `error`** in every response.
- **System errors are structured**: `type`, `source`, `code`, `message`, `retryable`, `owner`.
  Switch on `code` rather than message text. See [docs/99-errors.md](docs/99-errors.md).
- **`config.db` no longer takes connection details.** Name a resource instead, such as
  `"config": {"io": {"db": ["orders-db"]}}`. Its host and credentials now live in the config of
  a separate service, `fabricd`. There is no published `fabricd` image yet, so **if you use
  `db`, build and run `fabricd` from source before upgrading**. See
  [docs/deployment.md, section 5](docs/deployment.md).
- **`allowed_hosts: ["*"]` is ignored** unless the server sets `allow_wildcard_hosts: true`
  with `debug` off. List each host instead.

### Added

- Registered scripts, run by `key` from `scripts_dir`.
- ES modules: `export` a handler and `import` shared code from `modules_dir`.
- `mongo`, `mail`, `s3`, `redis`, `amq` and `auth` capabilities. All but `s3` need `fabricd`.
- Exact decimals (`$` / `Decimal`) and the `$sys` helpers.
- `meta.trace_id` on responses, and stack traces when `error_debug` is on.
- `GET /metrics`, optional OpenTelemetry tracing (`telemetry`), and usage and audit events
  (`events`).
- Concurrency limits, per-partition fairness and an output size cap.
- Trusted-identity mode (`trusted`) for running behind an authenticating edge.

### Changed

- Dates are handled by the `time` crate instead of the unmaintained `chrono`. Output is
  unchanged; tests pin the exact strings `$sys.date`, `db` and `s3` produce.

Every option is in the [configuration reference](README.md#configuration).

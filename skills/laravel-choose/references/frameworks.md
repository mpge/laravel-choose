# Framework facts snapshot

**Snapshot date: 2026-12-02.** Laravel Go and Laravel Rust were in their first betas when this was written. Refresh before deciding (SKILL.md step 1). Anything marked "not documented" means not found in the official announcement or docs on that date, not "impossible".

## Where to refresh

| What | Where |
|---|---|
| Laravel Rust announcement | https://laravel.com/blog/introducing-laravel-for-rust |
| Laravel Go announcement | https://laravel.com/blog/introducing-laravel-for-go |
| Cloud + benchmark numbers | https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework |
| Laravel Rust docs | https://laravel.com/rust/docs (also shipped inside the crate: `~/.cargo/registry/src/*/laravel-rust-*/docs`) |
| Laravel Go docs | https://laravel.com/go/docs |
| Laravel Rust source | https://github.com/laravel/rust-framework (app skeleton: https://github.com/laravel/rust) |
| Laravel Go source | https://github.com/laravel/go |
| Releases (stable yet?) | the Releases / tags page of each repo; crates.io `laravel-rust` |

Check in particular: has either reached 1.0 or been called stable; which "small gaps" were closed; whether admin, billing or other ecosystem packages now exist; whether Laravel Cloud managed queues cover Go (the two posts disagreed on this date).

Do not confuse these with third-party "Laravel-style" Go frameworks (Goravel, LaraGo). Those are separate projects.

## Status on the snapshot date

| | Laravel PHP | Laravel Go | Laravel Rust |
|---|---|---|---|
| Status | Stable (Laravel 13) | First beta, announced 2026-12-02 | First beta, announced 2026-12-01 |
| Stable plan | n/a | No date announced | "Stable after about six to eight weeks of feedback" (so roughly late January 2027) |
| Parity claim | n/a | No gap list published | "Near feature parity to Laravel PHP, small gaps closed within the coming weeks"; some "legacy pieces" deliberately left out |
| Built on | PHP runtime (FPM, or Octane for a long-running process) | Go standard `net/http` + goroutines, no third-party web framework | Axum + Tokio |
| Minimum toolchain | PHP 8.3+ | not stated in the announcement; check `go.mod` | Rust 1.99 |
| Breaking changes | Semver | Beta | "Releases before 1.0 may include breaking changes to APIs and configuration" |
| Licence | MIT | MIT | MIT |
| Install | `laravel new` (Composer installer or Herd) | new `laravel` CLI (`laravel.com/install.sh`) | new `laravel` CLI (`laravel.com/install.sh`), then `cargo run` |
| Deploy | Any PHP host, Forge, Vapor, Laravel Cloud | Single compiled binary (migrations and views embedded) or Laravel Cloud | Compiled binary or Laravel Cloud (managed queues, scale to zero) |

## Capabilities

Compare needs against this, not package names.

| Capability | PHP | Go | Rust |
|---|---|---|---|
| Routing, middleware, sessions, CSRF | Yes | Yes | Yes |
| Auth, authorization, social login | Yes (Breeze/Jetstream/Fortify, Socialite) | Yes (OAuth: Google, GitHub, Microsoft) | Yes |
| Validation | Form requests | Structs with a `Rules` method | `#[laravel::input]` structs with `#[validate]` and required per-input authorization |
| ORM, migrations, seeders, factories | Eloquent | Models, schema builder, migrations | `#[model]` with relations, compile-time-checked queries |
| Databases | Postgres, MySQL, MariaDB, SQLite, SQL Server | Postgres, MySQL, MariaDB, SQLite | Postgres, MySQL, MariaDB, SQLite |
| Queues, chains, batches | Yes (Redis, SQS, database) | Yes (Redis, Cloud managed queues per the Go post) | Yes (Redis, SQS, Cloud managed queues) |
| Durable workflows | Not in core | Yes | Yes |
| Scheduler | Yes | In-process ticks | Yes |
| Mail, notifications | Yes, many transports | Resend, SES, log | Resend, SES; SMS and Slack notifications |
| Broadcasting / websockets | Reverb | Reverb-compatible server written in Go | Reverb-compatible server (`reverb` feature) |
| Frontend | Blade, Livewire, Inertia | Templates compiled into the binary, Inertia (React/Vue/Svelte, SSR) | Templates with Vite, Inertia (React/Vue/Svelte, SSR) |
| Full-text search | Scout | not documented | Built in (search docs) |
| Feature flags | Pennant | Yes | Yes |
| Tracing | Via packages, Nightwatch | OpenTelemetry built in | OpenTelemetry built in |
| Admin panel (Filament, Nova) | Yes | not documented | not documented |
| Subscription billing (Cashier) | Yes | not documented: call Stripe/Paddle APIs directly | not documented: call Stripe/Paddle APIs directly |
| Server-driven UI (Livewire) | Yes | not documented (use Inertia) | not documented (use Inertia) |
| Queue dashboard / metrics (Horizon, Pulse) | Yes | not documented: OpenTelemetry instead | not documented: OpenTelemetry instead |
| AI/agent kits | Agent Kit, Converse (PHP only, per the Cloud post) | Agent skills ship in new apps | not documented |

## Performance claims

All numbers are Laravel's own, from its benchmark on Laravel Cloud (same app, same instance size). Treat them as vendor numbers, and treat unmeasured claims about any option the same way.

| Metric | Laravel PHP | Laravel Rust |
|---|---|---|
| Throughput | 97 req/s | 1,774 req/s (about 18x) |
| CPU at a steady 50 req/s | ~52% | ~4% |
| Scale-to-zero restore (median) | 712 ms | 154 ms |
| Cold build on Cloud (median) | 27 s | ~3 min |

Laravel Go: no published numbers. Laravel describes it as "an order-of-magnitude jump in performance over Laravel PHP" with "very similar real-world speed and throughput" to Rust, trading "a bit of the magic syntax, macros, and raw top-end speed (barely!)".

Framework speed matters for CPU-bound and request-heavy work. If the bottleneck is the database, an external API or disk, measure before crediting any framework with a fix.

## Language traits (stable facts, not framework claims)

| | PHP | Go | Rust |
|---|---|---|---|
| Iteration speed | No compile step | Fast compiles | Slow compiles, especially cold builds |
| Learning curve for a PHP dev | None | Low to moderate | High (ownership, lifetimes, async) |
| Hiring pool | Largest | Large | Smaller |
| Memory model | Shared-nothing per request (or long-running under Octane) | Garbage collected | No GC, compile-time memory safety |
| Concurrency | Process/worker based | Goroutines | Async (Tokio) |
| Deploy artefact | Source + PHP runtime | One static binary | One binary |

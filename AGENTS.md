# AGENTS.md - Email8 Operating Rules

> Binding for all AI agent work opened in the `email8/` repo. Inherits the
> platform rules from the aggregation root `../AGENTS.md` (the canonical
> file); this file carries the shared digest below plus the email8-specific
> facts and invariants. Nothing here loosens a platform rule.


## Identity and kind

- Domain unit: **vertical**. GitHub org: `Email8-dev`.
- Group version: `VERSION` = `1.0.0` (group `CHANGELOG.md` carried).
- Platform facade: `sentin8` git tag `sdk-v1.0.6`. Group facade: `email8-sdk`,
  current tag `email8-v1.0.3`.
- Registry: `catalog.json` (group root).

## Repository map

| Repo | Role |
|---|---|
| `email8-sdk/` | Facade SDK workspace (`email8::…` namespace) |
| `email8-mta/` `email8-store/` `email8-access/` `email8-gate/` `email8-apps/` | Service repos (`email8:{mta,store,access,gate,apps}` in `catalog.json`) |
| `email8-webmail/` | Flutter app (registered `apps` fragment: `webmail`) |
| `email8-site/` | Public site |
| `email8-e2e/` | Playwright suite |
| `profile/` | GitHub org profile |

`email8-apps` is the registered service surface for the app plane (per
`catalog.json`); the webmail repo ships the app itself.

## Build, run, and enroll

- Group make targets: `build` (`build-sdk` -> `build-services`), `test`,
  `test-openapi`, `clean`, `enroll`, `status`, `start`, `stop`.
- Compile only via make targets; stamped builds; no direct `cargo` calls.
- Dependencies: `sentin8` git tag `sdk-v1.0.6`, `email8` git tag
  `email8-v1.0.3` - tags only.
- Per-service PostgreSQL role (`email8_{service}_service`, database
  `email8`), `bypass_rls: false`.

## Registration contract

- Registry: `catalog.json` (group root). Per-service roles, scopes, and
  triggers are registered from the services' `--print-registration`
  fragments via `vertical init` + `vertical enroll` - see the group
  `DESIGN.md` for the declaring surfaces.

## Testing

- `email8/email8-e2e/` (Playwright): `make install` (npm + Chromium with
  `--use-openssl-ca`), `make lint` (tsc --noEmit), `make test`
  (failfast over every suite), plus the suites:
  `test-lifecycle` (send/receive, threads, drafts), `test-protocols`
  (SMTP/IMAP/POP3/Sieve/JMAP interop), `test-security` (auth enforcement,
  spam gate, sanitize, TLS), `test-edge` (EAI/unicode, sub-addressing,
  catch-all, quotas), `test-webmail` (real-browser webmail UI), `report`,
  `clean`.
- E2E is UI-only per the digest: browser + BFF proxy, no direct SQL or
  backend calls.
- Backend-for-e2e note: the e2e rig's backend write path goes through the
  domain write API; do not re-open direct SQL writes in test helpers.

## Group invariants

1. `email8-gate` is the spam/security gate: deliveries pass its verdict;
   disabling it for tests is forbidden - the e2e security suite asserts it.
2. Message bodies are sanitized at the store boundary; raw HTML from
   untrusted senders never reaches rendering unguarded.
3. The group's own protocol coverage (SMTP/IMAP/POP3/Sieve/JMAP) is part of
   the vertical contract - protocol regressions block.

## Documentation map

- Group level: `README.md`, `DESIGN.md`, `BUSINESS.md`, `CHANGELOG.md`,
  `VERSION`.
- Per service/app: `README.md` + `DESIGN.md` + `BUSINESS.md` +
  `PRODUCT.md` + `SECURITY.md`, refreshed in the same change per
  `documents.md`.

<!-- AGENTS-DIGEST-START -->
## Platform Rules Digest

The binding rule set, restated compactly. This block is the embeddable
source of truth: every domain-unit group (`{group}/AGENTS.md` in each
vertical and extension repo) carries it verbatim - verified by
`scripts/check-agents-md.sh`. The sections below the digest expand these
rules; when the digest and a long section disagree, the long section wins
and the digest is repaired.

- **English only** in all communication and all written artifacts.
- **No em/en-dash** (U+2014/U+2013) in any repo artifact - use a spaced
  plain hyphen. Range and compound hyphens keep plain `-`.
- **No machine-absolute paths** (`/home/...`, `/Users/...`, drive letters)
  in any artifact - repo-relative or runtime-resolved references only;
  dependency pins by git tag, never local path deps or `[patch]` shims.
- **Scratch files only under `/tmp/`** (system temp, never tracked); never
  pipe raw output into the transcript - redirect to a `/tmp/` file, then
  read a small window.
- **Terminal discipline**: no `!` inside double quotes; check every
  command's result before continuing; chain defensively.
- **Design-first**: no implementation without a design-doc update + a
  `backlog.md` story + the service `README.md`/`DESIGN.md`/`BUSINESS.md`
  refresh, in the same change as the code. Comments reference `DESIGN.md`.
- **Documentation follows `documents.md`**: greenfield, reality over plans,
  no migrations/history/dates in docs, rustdoc standard for public items.
- **No service counts and no implementation-language names** in doc/site
  prose ("eleven services", "Rust service", "Built with Rust" badges are
  banned); literal make targets, file names, and code-fence hints are fine.
- **Target state only** - no phases, waves, transitional defaults, or
  partial ships.
- **SDK version discipline**: platform SDK is `1.0.x`; only the patch
  component changes without owner approval; pins propagate by git tag.
- **Event names**: `vertical:service:resource:operation`, colon-separated,
  no dots. Scope names follow the same shape.
- **Zero vertical references in the platform group**; verticals never touch
  the platform database; every cross-service edge rides one of the four
  planes (`acme`/`auth`/`sys`/`bus`), one-way, never on the request path.
- **Restarts/deploys only via the group Makefile wrappers** (Sentin8:Captain
  under the hood); no `pkill`/`kill`/direct CLI when a make target exists.
- **Compile only via make targets** (`make build` at group root, the
  service repo's `make build`); never run `cargo build/check/clippy`
  directly; a warning-emitting build is not acceptable.
- **No migration code** - greenfield; change the `CREATE TABLE` schema and
  structs, re-run init; `sqlx::query!` caches are committed per repo.
- **E2E is UI-only** through the browser + BFF proxy; no direct SQL, no
  direct backend calls, no auth bypass in tests.
- **Tenant isolation is mandatory**: RLS + `FORCE ROW LEVEL SECURITY` on
  every tenant table, `set_tenant_context` awaited on the same connection,
  explicit `env_id` filters, Shield (`sentin8-policy`) decides authorization
  from live-resolved roles, `scope` only pre-filters.
- **Persistence via Sentin8:DB / Sentin8:Storage only**; secrets as
  references; capped connection pools; each service its own schema, its own
  PostgreSQL role - cross-schema reads declared `cross_schema_grants`,
  never blanket.
- **Service data access order**: membus refresh → Bus event → owner HTTP
  API; never another service's tables; events self-contained in payload;
  triggers declared in `vertical-registry.json`, registered at enroll.
- **Domains derive from `SENTIN8_DOMAIN`** - nothing hardcoded; Sentin8:Proxy
  is the single ingress; post-quantum TLS exclusive via `sentin8-tls`.
- **Flutter**: one shared package (`sentin8/sentin8-flutter`); apps never
  call backends directly - always `Bff8ApiClient` through Sentin8:BFF.
- **Group repos**: services/apps are sibling child repos, facade SDKs are
  separate tag-pinned git repos; registration via `catalog.json` +
  `service-registration.json` + the binary's `--print-registration`, applied
  by `sentin8-cli vertical init` / `vertical enroll`.
<!-- AGENTS-DIGEST-END -->

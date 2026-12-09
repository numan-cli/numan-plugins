# numan-plugins

CI build pipeline feeder for the [numan](https://github.com/numan-cli/numan)
official registry — implements the binary-delivery half of
[numan #30](https://github.com/numan-cli/numan/issues/30).

**Default branch:** `main` (aligned with `numan-registry`; client stays on `master`).

## Why this repo exists

numan installs plugins from **signed, hash-pinned binary artifacts** (a plugin
install bails if `sha256` is missing). Many popular Nushell plugins still ship
source-only — no prebuilt release binaries — so users would need a full Rust
toolchain to install them.

This repo closes that gap for selected plugins: it cross-compiles from immutable
upstream commits (with tags retained for human-facing provenance), packages one
archive per target, and publishes them as GitHub release assets.
[`numan-registry`](https://github.com/numan-cli/numan-registry)
then pins those URLs and signs the index with the official trust root.

Plugins that already publish compliant upstream release assets can be ingested
directly into `numan-registry` without a stop here. For the live catalog × Nu
matrix, see
[`docs/catalog-compat.md`](https://github.com/numan-cli/numan-registry/blob/main/docs/catalog-compat.md)
in the registry. For demand-ranked candidates **not yet** built, see
[`docs/backlog.json`](docs/backlog.json) here.

## Trust boundary

- This repo **builds and hosts binaries only**. It never holds signing keys.
- Signing stays in `numan-registry` (`production.yml` + the Ed25519 trust root).
- Every hash is computed at intake by `numan-registry`'s `add-package.py` from
  the uploaded asset — never hand-typed here.
- Provenance (upstream repo + full commit + tag) is pinned in `manifest.json`
  and each release.
- Release tags and assets are immutable. The publishing workflow refuses an
  existing release; changed bytes require a new package version or explicit
  build revision. New releases are assembled and verified as run-owned drafts,
  then made public only after the complete asset set is confirmed.

Vulnerability reporting and scope: [SECURITY.md](SECURITY.md).

## Layout

| Path | Purpose |
|------|---------|
| `manifest.json` | `active[]` = plugins built now; build matrix + target→runner map |
| `docs/backlog.json` | Demand-ranked plugin candidates (statuses, Nu deps per tag) |
| `docs/roadmap.md` | Repo-local build/handoff plan (points at consolidated 1.0 roadmap) |
| Registry [`catalog-compat.md`](https://github.com/numan-cli/numan-registry/blob/main/docs/catalog-compat.md) | Master list of **live** official packages × Nu constraints |
| `.github/workflows/build.yml` | manual matrix build → package → release → emit spec |
| `.github/workflows/daily-upstream-check.yml` | daily automated check for upstream releases, version bumps, and build dispatch |
| `.github/workflows/repo-safety.yml` | required manifest, test, archive, spec, and workflow checks |
| `.pre-commit-config.yaml` | local JSON format + README/backlog consistency hooks |
| `scripts/check_upstream_updates.py` | check upstream GitHub releases/tags against `manifest.json` |
| `scripts/bump_manifest_from_upstream.py` | fetch upstream Cargo.toml, check Nu compat, and bump `manifest.json` |
| `scripts/package_plugin.py` | normalize a built binary into a `.tar.gz`/`.zip` |
| `scripts/gen_spec.py` | emit a `numan-registry` `kind:binary` spec (no sha256) |
| `scripts/release_transaction.py` | claim, verify, finalize, or clean up an owned draft release |

## Build matrix

`x86_64`/`aarch64` Linux (gnu), `x86_64`/`aarch64` macOS, `x86_64` Windows.
Linux aarch64 cross-compiles via `taiki-e/setup-cross-toolchain-action`; the
rest build on native runners.

## Automated Upstream Bumping

The `.github/workflows/daily-upstream-check.yml` workflow runs on a daily schedule at 05:00 UTC (and via manual dispatch):
1. **Detection**: `scripts/check_upstream_updates.py` queries upstream GitHub repositories for newer tags and releases.
2. **Compatibility & Bump**: `scripts/bump_manifest_from_upstream.py` inspects upstream `Cargo.toml` dependencies to derive compatible Nushell version constraints, verifies source assets, and updates `manifest.json`.
3. **Automated Branch & Build**: Pushes a bump branch (`chore/auto-bump-plugins-*`), runs matrix validation, and opens a PR or dispatches release builds.

## Manual Flow (per plugin)

1. Add the plugin to `manifest.json` `active[]` (repo, immutable upstream
   `source_commit`, human-facing tag, bin, Nu version compat).
2. Run the **build-plugins** workflow manually with a non-empty `only=` package
   list. It verifies every tag-to-commit mapping, builds all expected targets,
   refuses pre-existing releases/assets, publishes `<name>-<version>`, and
   uploads a `spec-<name>.json` artifact. Pushes and pull requests cannot
   publish.
3. Drop `spec-<name>.json` into `numan-registry/specs/`, run
   `python scripts/add-package.py --spec … --write` there (computes every
   sha256, merges + schema-validates the index).
4. Lifecycle-prove on a clean `NUMAN_ROOT`
   (`search → info → install → activate → doctor → list → remove → gc`) on each
   target OS against a real Nu binary.
5. Open the registry PR; staging signs ephemerally, production signs with the
   trust root and publishes.

## Currently active

- `FMotalleb/nu_plugin_desktop_notifications` @ `v0.116.0` → `nu_plugin_desktop_notifications` 0.116.0
- `FMotalleb/nu_plugin_port_extension` @ `v0.116.0` → `nu_plugin_port_extension` 0.116.0
- `FMotalleb/nu_plugin_image` @ `v0.116.0` → `nu_plugin_image` 0.116.0
- `rhino-linux/nu_plugin_nutext` @ `0.6.2` → `nu_plugin_nutext` 0.6.2
- `Euphrasiologist/nu_plugin_plot` @ `commit 5a1ca2a` → `nu_plugin_plot` 0.103.0
- `Euphrasiologist/nu_plugin_bio` @ `commit 49ab341` → `nu_plugin_bio` 0.104.0
- `WindSoilder/nu_plugin_mongo` @ `commit 47854d9` → `nu_plugin_mongo` 0.1.14
- `kik4444/nu_plugin_mime` @ `commit 8e5872a` → `nu_plugin_mime` 0.114.1
- `yybit/nu_plugin_x509` @ `commit 15518dd` → `nu_plugin_x509` 0.1.8
- `oderwat/nu_plugin_logfmt` @ `commit 892c4f9` → `nu_plugin_logfmt` 0.1.2

The six commit snapshots above passed the full registry lifecycle on Windows
x86_64 on October 18, 2026. Exact tested Nu versions are recorded in
`manifest.json`; logs and artifact checks are in the registry's
[`lifecycle evidence`](https://github.com/numan-cli/numan-registry/blob/main/docs/evidence/2026-10-18-lifecycle/summary.json).
`verified_with` is recorded globally but evidence is Windows x86_64 only;
Linux and macOS targets remain unverified. The logfmt snapshot
requires Nu 0.101.x; its previous 0.100.x constraint was contradicted by the real
plugin protocol handshake and corrected after a successful Nu 0.101.0 lifecycle.

## Pending first build

These plugins are in `manifest.json` but have not yet been built by CI. They will
move to "Currently active" once the build succeeds and `verified_with` is populated.

- `cptpiepmatz/nu-plugin-highlight` @ `v1.4.18+0.117.0` → `nu_plugin_highlight` 1.4.18 _(bumped from 1.4.17)_
- `fdncred/nu_plugin_regex` @ `v0.26.0` → `nu_plugin_regex` 0.26.0 _(bumped from 0.25.0)_
- `dead10ck/nu_plugin_dns` @ `v4.0.15` → `nu_plugin_dns` 4.0.15 _(bumped from 4.0.14)_
- `idanarye/nu_plugin_skim` @ `v0.32.0` → `nu_plugin_skim` 0.32.0 _(bumped from 0.31.0)_
- `fdncred/nu_plugin_file` @ `v0.29.0` → `nu_plugin_file` 0.29.0 _(bumped from 0.28.0)_
- `Yethal/nu_plugin_hcl` @ `0.117.0` → `nu_plugin_hcl` 0.117.0 _(bumped from 0.116.1)_
- `drbrain/nu_plugin_prometheus` @ `v0.15.0` → `nu_plugin_prometheus` 0.15.0 _(bumped from 0.14.0)_
- `fdncred/nu_plugin_emoji` @ `v0.26.0` → `nu_plugin_emoji` 0.26.0 _(bumped from 0.25.0)_
- `fdncred/nu_plugin_json_path` @ `v0.27.0` → `nu_plugin_json_path` 0.27.0 _(bumped from 0.26.1)_
- `fdncred/nu_plugin_parquet` @ `v0.27.0` → `nu_plugin_parquet` 0.27.0 _(bumped from 0.26.0)_
- `Kissaki/nu_plugin_bson` @ `v26.1170.1` → `nu_plugin_bson` 26.1170.1 _(bumped from 26.1170.0)_
- `fnuttens/nu_plugin_hmac` @ `0.28.0` → `nu_plugin_hmac` 0.28.0 _(bumped from 0.27.0)_
- `fdncred/nu_plugin_jwalk` @ `v0.31.0` → `nu_plugin_jwalk` 0.31.0 _(bumped from 0.30.0)_
- `fdncred/nu_plugin_strutils` @ `v0.26.0` → `nu_plugin_strutils` 0.26.0 _(bumped from 0.25.0)_
- `fdncred/nu_plugin_query_git` @ `v0.27.0` → `nu_plugin_query_git` 0.27.0 _(bumped from 0.26.0)_
- `lizclipse/nu_plugin_ulid` @ `v0.26.0` → `nu_plugin_ulid` 0.26.0 _(bumped from 0.25.0)_
- `tonythethompson/nu_plugin_qr_maker` @ `v1.2.0` → `nu_plugin_qr_maker` 1.2.0 _(fork: bumped from Nu 0.94)_
- `tonythethompson/nu_plugin_explore` @ `v0.114.1` → `nu_plugin_explore` 0.114.1 _(fork: bumped from Nu 0.102)_
- `hulthe/nu_plugin_msgpack` @ `commit 38eb492` → `nu_plugin_msgpack` 0.90.1
- `galuszkak/nu_plugin_bigquery` @ `v0.6.0` → `nu_plugin_bigquery` 0.6.0
- `idanarye/nu_plugin_handlebars` @ `v0.4.0` → `nu_plugin_handlebars` 0.4.0
- `JosephTLyons/nu_plugin_units` @ `v0.1.9` → `nu_plugin_units` 0.1.9
- `kaathewisegit/nugins` @ `commit 2fe5276` → `nu_plugin_endecode` 0.114.1
- `wangjiawen2013/charton` @ `v0.9.0` → `nu_plugin_charton` 0.9.0 _(workspace member crate; built via cargo_package)_

## Registry-side follow-up

Generated specs include the schema's `source` block with the immutable upstream
commit in `source.rev`. Registry intake must preserve that provenance in the
signed index and independently download and hash every release asset.

## Development

Local checks mirror CI:

```bash
python3 -m pip install PyYAML==6.0.3
python3 scripts/format_json.py --check
python3 scripts/check_repo_consistency.py
python3 -m unittest discover -s scripts -p "test_*.py" -v
python3 scripts/check_workflows.py
python3 scripts/validate_manifest.py --verify-upstream
```

Optional: `pip install pre-commit && pre-commit install` to run the
JSON format and consistency hooks on commit.

## PR review

Reviewers follow [`REVIEW.md`](REVIEW.md) for severity labels, trust-boundary
invariants, and the review checklist.

## Security

See [SECURITY.md](SECURITY.md) for how to report issues in this build pipeline.
Signed-index and client issues go to
[numan-registry](https://github.com/numan-cli/numan-registry/blob/main/SECURITY.md)
and [numan](https://github.com/numan-cli/numan/blob/main/SECURITY.md).

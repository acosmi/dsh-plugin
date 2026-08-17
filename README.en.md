# dsh-plugin

Community plugin collection for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH).

> 中文文档：[README.md](README.md)

> **Community plugins — not DeepSeek official products.** There is no official endorsement, review, or store listing for these plugins. DeepSeek Harness is in developer preview; compatibility can break at any time. Pin versions and never install `latest`.

## Plugins

| Plugin | Version | Status | Build / test |
| --- | --- | --- | --- |
| [dsh-session-supervisor](plugins/dsh-session-supervisor/README.en.md) | `0.1.0-beta.0` | developer preview | self-contained pnpm package |
| [dsh-dream-reflection](plugins/dsh-dream-reflection/README.md) | `0.1.0-rc.1` | release candidate (local development) | built and tested inside a DeepSeek Harness checkout |
| [dsh-browser-automation](plugins/dsh-browser-automation/README.en.md) | `0.1.0-rc.1` | Local acceptance passed (not on npm) | Self-contained pnpm workspace; per-file 100% coverage gate; real-harness install acceptance |
| [dsh-llm-local-token](plugins/dsh-llm-local-token/README.md) | `1.2.0` | latest release (npm publish in progress) | self-contained Node.js package; git URL install works today |

### dsh-session-supervisor

A durable, bounded lifecycle supervisor with scheduled evaluation for live DeepSeek Harness sessions. Maintenance transactions, an incident state machine, budget accounting, and durable receipts over session lifecycle facts. See [README.en.md](plugins/dsh-session-supervisor/README.en.md) (中文：[README.md](plugins/dsh-session-supervisor/README.md)).

Self-contained pnpm package — development and CI run from the plugin directory:

```sh
cd plugins/dsh-session-supervisor
pnpm install
pnpm run typecheck
pnpm run test          # vitest; `pnpm run coverage` enforces the 100% gate
pnpm run build
```

Compatibility baseline: npm-pinned `@deepseek-ai/dsh-*` `0.1.0-rc.6`, Node `^22.19.0 || >=24.0.0`, pnpm ≥ 10. See [docs/compatibility.md](plugins/dsh-session-supervisor/docs/compatibility.md).

### dsh-dream-reflection

Scheduled dream-reflection plugin: bounded, redacted, quarantine-reviewed memory cards over workspace sessions. Cards enter quarantine first; only cards approved by a human via `/dream approve` become dynamic context. See [README.md](plugins/dsh-dream-reflection/README.md) (Chinese-only docs).

This package is developed and tested **inside a DeepSeek Harness checkout** as an out-of-tree plugin: its `tsconfig.json` and `vitest.config.ts` resolve the harness source plane (`../../tsconfig.base.json`, `../../vitest.shared.ts`), and its `node_modules/@deepseek-ai/*` are symlinks into the harness packages. Build and test commands therefore run from the harness checkout, as documented in [CONTRIBUTING.md](plugins/dsh-dream-reflection/CONTRIBUTING.md). Compatibility baseline: harness `0.1.0-rc.5`, Node `^22.19 || >=24`.

### dsh-browser-automation

Isolated public-web browser automation plugin family: open public pages, read bounded semantic snapshots, perform controlled interactions, and capture screenshots inside an isolated Chromium context — without inheriting the user's logins, profiles, or secrets. Four packages (Service Definition / Playwright provider / tool Consumer / profile bundle) form a complete capability seam; write actions require one-shot human approval with TOCTOU re-verification at the action site, full-chain egress, and operation-scoped network leases. See [README.en.md](plugins/dsh-browser-automation/README.en.md) (中文：[README.md](plugins/dsh-browser-automation/README.md)).

Self-contained pnpm workspace — development and acceptance run from the plugin directory:

```sh
cd plugins/dsh-browser-automation
pnpm install
pnpm run typecheck
pnpm run test          # vitest; includes real-Chrome integration (self-skips without Chrome)
pnpm run test:coverage # per-file 100% hard gate
pnpm run build
node scripts/exports-check.mjs
```

Real-harness acceptance (run inside a DeepSeek Harness checkout, isolated DSH_HOME): `node plugins/dsh-browser-automation/scripts/acceptance.mjs` — CLI install → composed dump → official boot() mount assertions → tarball pack/install → keyless read-only call → uninstall; the whole chain exits 0. Compatibility baseline: harness local `master` (`47f94385`), Node `^22.19.0 || >=24.0.0`, pnpm 11 (corepack-pinned), Chrome 151 (verified on macOS); other platforms per [docs/compatibility.md](plugins/dsh-browser-automation/docs/compatibility.md).

### dsh-llm-local-token

LLM provider / model routing / credentials-and-auth plugin: serves LLM calls with the OAuth tokens your local Codex CLI and Claude Code already hold, without a separately configured API key. It contributes `openai-codex` and `anthropic` provider routes plus a subscription-usage badge for the currently selected provider. See [README.md](plugins/dsh-llm-local-token/README.md) (中文：[README.zh.md](plugins/dsh-llm-local-token/README.zh.md)).

Self-contained Node.js package, installable from git today; npm package `dsh-llm-local-token` is being published:

```sh
dsh plugin --profile web add https://github.com/tianxia--/dsh-llm-local-token.git
```

Compatibility baseline: Node `>=22.13.0` and a DSH profile containing `dsh-base` (which provides `@deepseek-ai/dsh-llm-pi-ai` and `@earendil-works/pi-ai`). Requires a signed-in local Codex CLI or Claude Code; routes with missing credentials are skipped.

## Repository layout

```
plugins/                        one directory per plugin; each is a self-contained package
  dsh-session-supervisor/       pnpm package; .github/ keeps its standalone CI config
  dsh-dream-reflection/         source package (build/test plane lives in a harness checkout)
  dsh-browser-automation/       self-contained pnpm workspace (four packages + acceptance script)
  dsh-llm-local-token/          self-contained Node.js package (OAuth provider routes + usage badge)
.github/workflows/              collection-level CI (root-level workflows only)
```

**CI note.** GitHub Actions executes only workflows under the repository-root `.github/workflows`. Each plugin keeps its own standalone CI configuration under its directory for the day the plugin is extracted into its own repository; the operative collection-level pipeline for `dsh-session-supervisor` is [.github/workflows/session-supervisor-ci.yml](.github/workflows/session-supervisor-ci.yml). The `test:profile-install` smoke step is intentionally not part of the collection pipeline: it drives the real `dsh` CLI from an adjacent harness source checkout — run it locally with `DSH_BIN` pointing at a real `dsh` executable.

## Security

Each plugin handles security issues according to its own docs: [SECURITY.md](plugins/dsh-session-supervisor/SECURITY.md) / [threat model](plugins/dsh-session-supervisor/docs/threat-model.md) for dsh-session-supervisor; [SECURITY.md](plugins/dsh-dream-reflection/SECURITY.md) / [THREAT_MODEL.md](plugins/dsh-dream-reflection/THREAT_MODEL.md) for dsh-dream-reflection; [SECURITY.md](plugins/dsh-browser-automation/SECURITY.md) / [threat model](plugins/dsh-browser-automation/docs/threat-model.md) for dsh-browser-automation; use the upstream issue flow for dsh-llm-local-token. Do not file public issues with exploit details.

## License

Each plugin is licensed under its own terms — all four are MIT. See the `LICENSE` file inside each plugin directory. The repository-level files are MIT-licensed as well (`LICENSE` at the root).

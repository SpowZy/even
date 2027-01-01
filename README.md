# even

<p align="center">
  <img src="apps/web/public/icon.svg" alt="even logo" width="72" height="72" />
</p>

<p align="center"><strong>Every agent action, accounted for.</strong></p>

<p align="center">
  <a href="https://even-receipts.vercel.app">Live demo</a> ·
  <a href="https://github.com/SpowZy/even">GitHub</a>
</p>

<p align="center">
  <a href="https://github.com/SpowZy/even/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/SpowZy/even/actions/workflows/ci.yml/badge.svg" /></a>
  <img alt="tests" src="https://img.shields.io/badge/tests-52%20passing-brightgreen" />
  <img alt="license: MIT" src="https://img.shields.io/badge/license-MIT-blue" />
</p>

even is an open-source receipt layer for AI agents. Every tool call and LLM
call an agent makes produces a signed, hash-chained receipt: a double-entry
ledger for autonomous work. It gives you per-action cost attribution, policy
guardrails with a budget limit, tamper-evident chain verification,
crash-resume via idempotency, and a live dashboard.

## The receipt

```json
{
  "seq": 7,
  "prevHash": "9f2c…a1",
  "hash": "4bd7…e3",
  "signature": "Zm9vYmFy…",
  "cost": { "inputTokens": 812, "outputTokens": 154, "usd": 0.0041 }
}
```

One receipt per action. Each receipt embeds the previous receipt's sha256 hash
(genesis = 64 zeroes); the hash is computed over canonical JSON (keys sorted
recursively, no whitespace) of the receipt minus `hash`/`signature`. Each
receipt is signed ed25519; the run's public key is stored on the `Run` and
verifies the whole chain. Every receipt carries a policy verdict (`ALLOW`,
`BLOCK`, `REVIEW`) with reasons, and an idempotency key: replaying a completed
call returns its stored output without re-executing.

## Why receipts, not logs

Logs are mutable. They can be edited, truncated, rotated, or lost, and nothing
notices. Receipts are evidence:

- **signed**: ed25519 per receipt, one keypair per run; a forged receipt
  fails signature verification
- **chained**: each receipt commits to its predecessor's hash; altering a
  receipt, or deleting one that has receipts after it, breaks the chain
- **verifiable**: anyone holding the run's public key can verify the full
  chain offline and get the exact `seq` of the first broken link

A log tells you what the system says happened. A receipt chain proves what was
recorded, in what order, and whether any of it was edited since. It has one
blind spot: receipts removed from the end (see [Security model](#security-model)).

## How it compares

Existing observability tools are good at traces, prompts, and dashboards. even
is not a replacement; it adds the layer they don't have: tamper-evidence and
per-action financial accountability.

| tool      | what it does well                                   | what even adds                                                        |
| --------- | --------------------------------------------------- | --------------------------------------------------------------------- |
| LangSmith | deep LangChain tracing, evals, debugging            | receipts that stand on their own: signed, hash-chained, exportable    |
| Langfuse  | open-source LLM observability, cost tracking        | a budget check on every call that throws as soon as a run goes over   |
| Helicone  | proxy-based LLM logging, caching, rate limits       | per-action policy verdicts (blocked tools, PII redaction) in the trail |
| AgentOps  | agent session replay and analytics                  | cryptographic proof that recorded actions were not edited afterward   |

## Quickstart

```bash
pnpm install && pnpm build && pnpm dev
```

Open http://localhost:3000/app and click **Run demo agent**.

The demo walks through the four moments that matter:

1. **live run**: receipts stream in as the agent works, each with cost,
   latency, and a policy verdict
2. **blocked injection**: a tool call the policy forbids is stopped before
   execution; the `BLOCK` receipt is still written to the chain
3. **tamper**: click *Simulate tampering*; chain verification turns red and
   names the exact `seq` of the broken link
4. **crash-resume**: implemented in the SDK and proven by tests: re-attach
   to a crashed run and completed calls replay from stored outputs instead of
   re-executing (the demo's exact-duplicate invoice exercises the same path)

## Workspace layout

```
packages/core    receipt types, canonical JSON, sha256, ed25519, redaction,
                 policy evaluator, chain verifier (pure, zero-dependency)
packages/store   Store interface + MemoryStore, JsonlStore (local durability),
                 PostgresStore (append-only enforced by trigger + constraints)
packages/sdk     wrapAgent: redact -> policy -> sign -> append, idempotency,
                 crash-resume, pricing table
packages/demo    scripted finance-ops agent over fixtures/ (200 invoices,
                 mixed formats, PII, one prompt injection, exact duplicates)
apps/web         Next.js 16 landing + operations dashboard + API routes
fixtures/        vendors.json, invoices.json (deterministic generator:
                 pnpm --filter @even/demo gen:fixtures)
docs/            ARCHITECTURE, THREAT-MODEL, FAILURE-ANALYSIS, design system
```

**Cross-package imports use built `dist`.** Each `@even/*` package builds with
`tsc` (`main`/`types` → `dist`, `declaration: true`) and consumers import the
package name only (`import { wrapAgent } from "@even/sdk"`), never deep paths
into `src`. The Next app consumes the built output the same way (no
`transpilePackages`). Consequences:

- after editing `packages/*`, run `pnpm build` (or let `pnpm dev` do it; its
  `predev` builds core/store/sdk first)
- `pnpm install` runs `postinstall`, which builds all packages once
- tests resolve the same built output, so they exercise exactly what consumers
  get

## Security model

- **Hash chain**: sha256 over canonical JSON; altering a receipt, or deleting
  one that has receipts after it, fails verification at that point
- **Not detected: receipts removed from the end.** The remaining chain is
  still valid, so verification passes. `PostgresStore` rejects `DELETE` on
  receipts; to catch it in any store, keep the latest `seq` and `hash`
  somewhere else and compare them
- **Budget**: checked after each call, once its real cost is known. The call
  that goes over has already run: it gets a `BLOCK` receipt and throws
  `BudgetExceededError`. Later calls in that run also execute before they
  throw, so stop the agent on that error. To keep a tool from running at all,
  put it in `blockedTools`
- **Signatures**: ed25519 per receipt; one keypair per run; the private key
  is returned once at creation and never stored by the store
- **Append-only**: the store rejects seq gaps, prevHash mismatches, duplicate
  idempotency keys, and writes to closed runs
- **Single writer per run**: the SDK serializes tail-read → sign → append
  under a per-run mutex; one `WrappedAgent` per run at a time
- **Redaction at the edge**: common formats of emails, phone numbers, IBANs,
  card numbers, AWS and OpenAI keys are scrubbed before anything is persisted;
  other formats can pass through
- **Write auth**: mutating API routes require
  `Authorization: Bearer $EVEN_API_TOKEN`

## Scripts

| command      | what it does                                  |
| ------------ | --------------------------------------------- |
| `pnpm dev`   | build packages, then Next dev server          |
| `pnpm build` | build all packages and the web app            |
| `pnpm test`  | Vitest suites in every package                |
| `pnpm lint`  | `tsc --noEmit` in every package               |
| `pnpm e2e`   | Playwright (chromium) against the dev server  |

## Roadmap

- Python SDK

The hosted demo runs on `PostgresStore` backed by serverless Postgres
(Neon): receipts persist across deployments and cold starts, and the
append-only trigger is enforced by the database itself. Store selection is
automatic: `DATABASE_URL` set -> Postgres, otherwise in-memory
(`apps/web/src/lib/server/store.ts`). Migrations: `pnpm db:migrate`.

## License

MIT

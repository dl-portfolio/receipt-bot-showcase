<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" alt="Receipt Bot: photograph a receipt, get line-level spending data. Card numbers never leave the OCR step." width="100%">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.14-3776AB?logo=python&amp;logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/tests-1%2C825-16a34a" alt="Tests: 1,825">
  <img src="https://img.shields.io/badge/architecture-hexagonal%2C%20enforced-0284c7" alt="Architecture: hexagonal, enforced">
  <img src="https://img.shields.io/badge/decisions-24%20ADRs-7c3aed" alt="24 architecture decisions">
  <img src="https://img.shields.io/badge/source-private-64748b" alt="Source: private">
</p>

**Photograph a shopping receipt, get line-level spending data, without card numbers ever leaving the OCR step.**

A private Telegram bot for a two-person household: send a receipt photo, check the summary, tap Save. Every line
item, discount and total lands in a versioned data contract that a separate budget project reads.

It runs in production on a small self-hosted server. The interesting part is less the OCR than what surrounds it:
financial data, LLMs and a chat platform, built so that a mistake in any one of them can't leak or corrupt the data.

> [!NOTE]
> **This is a showcase repository.** The bot handles real household spending data, so its source, deployment and
> internal security working stay private. What is here: the design, the security approach, and a few short,
> representative [code excerpts](docs/code-excerpts.md).

**Contents:** [How a receipt flows](#how-a-receipt-flows) · [Design highlights](#design-highlights) ·
[By the numbers](#by-the-numbers) · [How it was built](#how-it-was-built) ·
[What I'd do differently](#what-id-do-differently) · [Skills demonstrated](#skills-demonstrated) · [Read more](#read-more)

## How a receipt flows

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/flow-dark.svg">
    <img src="docs/assets/flow-light.svg" alt="Receipt flow, top to bottom: photo, allowlist gate, intake, OCR, redaction (no card data past this point), code parse, referee, LLM proposal loop when the numbers don't add up, summary and save, versioned store, data contract export." width="680">
  </picture>
</p>

Most receipts never touch an LLM. Deterministic parsing plus an arithmetic check (the **Referee**) handles them.

The LLM is called only when the numbers don't add up, and even then it can only *propose* a corrected draft. That
draft goes back through the same Referee before anything is saved.

<details>
<summary><b>The same flow as text</b></summary>

1. **Receipt photo.** A household member sends it in Telegram.
2. **Allowlist gate.** Every Telegram update kind is checked before any handler runs. Anyone else gets silence: no reply, no error.
3. **Intake.** HEIC is converted to JPEG, metadata is stripped, and the image lives in a temp file only.
4. **OCR.** Google Vision reads the image.
5. **Redact.** Card and payment data are removed. Only `redact()` can produce the `RedactedOcrResult` that every later step accepts, so nothing below this point can see card data.
6. **Code Parse.** A deterministic parser turns the text into line items, with money in integer pence.
7. **Referee.** Checks that line items minus discounts equal the total, to the penny.
8. **Adds up?** If not, an LLM with read-only tools proposes a corrected draft, which goes back to step 7.
9. **Summary and Save.** The member checks the summary in chat and taps Save.
10. **Versioned store.** SQLite; every correction is a new revision.
11. **Data contract export.** A versioned schema that the budget project reads.

</details>

## Design highlights

| | What | Why it matters |
|---|---|---|
| 🛡️ | **Redaction enforced by the type system** | OCR adapters return `OcrResult`; only `redact()` can produce the `RedactedOcrResult` every downstream port accepts. Card numbers can't reach storage, traces, logs or an LLM by accident. [See the code](docs/code-excerpts.md#1-a-type-only-redact-can-produce) |
| 🤖 | **LLMs return proposals, never actions** | Agents have read-only tools and return a validated draft. Application code applies it as a versioned write and re-runs the Referee. A prompt injection in receipt text can't save, send or call anything. [See the code](docs/code-excerpts.md#4-the-agent-reads-and-proposes-nothing-more) |
| 🚪 | **One gate in front of everything** | An allowlist checks every Telegram update kind before any handler runs; strangers get silence, not an error. [See the code](docs/code-excerpts.md#2-the-allowlist-gate-fails-closed) |
| 🧮 | **Money is integer pence** | No floats from parser to export; the Referee identity holds to 1p. [See the code](docs/code-excerpts.md#3-the-referee-arithmetic-in-integer-pence) |
| 🧱 | **Hexagonal, and enforced** | Pure `domain`, ports in `app`, adapters that never import each other: three [import-linter](https://github.com/seddonym/import-linter) contracts fail the build if a layer leaks. Every port has a fake. [See the contracts](docs/code-excerpts.md#5-the-architecture-is-a-build-check) |
| 📦 | **Boring, pinned delivery** | Actions pinned by commit SHA, read-only containers with no capabilities, image-only deploys from a tagged release, and a CI job that runs the last release's tests against a database migrated by the new code. |

## By the numbers

| 1,825 | 3 | 24 | 43 |
|:---:|:---:|:---:|:---:|
| tests: unit, end-to-end, migration | enforced architecture contracts | recorded architecture decisions | threats modelled and checked against the build |

## How it was built

| Area | Choices |
|---|---|
| **Language and runtime** | Python 3.14 with type hints throughout, `uv` with a hash-locked lockfile |
| **Architecture** | Hexagonal (ports and adapters), pure domain model, 24 Architecture Decision Records (ADRs) |
| **Telegram** | `python-telegram-bot` on the Telegram Bot API, long polling (no inbound port) |
| **OCR and LLMs** | Google Cloud Vision OCR; Pydantic AI agents with structured, validated outputs and read-only tool calling |
| **Data** | SQLite with additive, snapshotted migrations; a data contract in JSON Schema 2020-12 with semantic versioning |
| **Observability** | OpenTelemetry tracing into a private, authenticated Arize Phoenix instance; heartbeat monitoring and alerting |
| **CI/CD and delivery** | GitHub Actions pinned by commit SHA, Docker images pinned by digest, Docker Compose deploys from tagged releases only, Dependabot updates |
| **Testing and quality gate** | `pytest` (unit, end-to-end and migration tests), `ruff`, `import-linter`; synthetic fixtures only, never real receipts |

The project was built story by story with AI-assisted, agent-driven development: a written spec per story, then
implementation and code review by separate models, with every architectural decision recorded before code depended
on it.

## What I'd do differently

- **Start with configuration-only membership.** The first version had an in-bot invite flow. Every defect the review
  found in membership lived in that path, so it was cut in favour of two IDs in configuration.
- **Test alerts against the real library, not its documentation.** The first polling alert counted errors that the
  library never actually reports. The fix came with a test that drives the library's real polling loop.
- **Put real receipts through the parser on day one.** The first day of real shopping found parsing bugs that
  synthetic fixtures hadn't. Every missed receipt now becomes an anonymised parser test.

## Skills demonstrated

| Area | Shown by |
|---|---|
| **AI and LLM engineering** | LLM agents with structured outputs and least-privilege tool calling; prompt injection defence; human-in-the-loop approval; LLM cost controls |
| **Application security** | Threat modelling (STRIDE, OWASP Top 10 for LLM Applications); secure by design; defence in depth; PII redaction enforced by types; security review |
| **Privacy engineering** | Data minimisation, transient image handling, metadata stripping, bounded retention |
| **Software architecture** | Hexagonal architecture, domain-driven boundaries, ADRs, data contracts, enforced dependency rules |
| **Backend engineering** | Python, async I/O, Telegram Bot API, OCR, image processing (HEIC, Pillow), SQLite and schema migrations |
| **DevSecOps and supply chain** | CI/CD with GitHub Actions, pinned dependencies and actions, container hardening, Docker, release engineering |
| **Testing** | 1,825 automated tests: unit, end-to-end, migration and architecture tests, with in-memory fakes for every port |
| **Operations** | Observability with OpenTelemetry, monitoring and alerting, runbooks, production support |

## Read more

| Document | What's in it |
|---|---|
| [Security design](docs/security.md) | **Start here.** How the bot is attacked in principle, the controls that answer each threat, and how they are proven |
| [Code excerpts](docs/code-excerpts.md) | Five short pieces of the real code: the redaction type, the gate, the Referee, the agent instructions and the architecture contracts |

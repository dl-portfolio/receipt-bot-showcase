# Security design

How a private Telegram bot that reads financial documents with LLMs gets attacked, and how Receipt Bot is built so
those attacks don't land.

> [!TIP]
> **In short**
> - **The threat work came first.** Public attack evidence was gathered, a threat model was written from the
>   requirements *before* reading the code, then every control was checked against the build and tests.
> - **Eight design decisions carry the security.** All eight held up; the review tightened detail around them.
> - **Controls are proven, not described.** Each one has a test that fails if it regresses, from the gate's handling
>   of every Telegram update kind to the redaction of card numbers in every shape OCR produces.
> - **The review found real bugs, and they were fixed.** Two are written up [below](#what-the-review-caught).

**Contents:** [How bots like this are attacked](#how-bots-like-this-are-attacked) ·
[How the review worked](#how-the-review-worked) · [The eight decisions](#the-eight-decisions) ·
[What the review caught](#what-the-review-caught) · [Trade-offs made on purpose](#trade-offs-made-on-purpose)

## How bots like this are attacked

The review started with a survey of public evidence on Telegram and LLM bots, ranked by likelihood times impact for
a two-person private deployment:

| Rank | Threat | Why it matters here |
|:---:|---|---|
| 1 | **Bot token theft** | The token is a bearer credential: whoever holds it *is* the bot. It leaks through repos, CI logs, image layers and log lines, and Telegram's file download URLs embed it. |
| 2 | **Allowlist bypass through message shape** | Telegram has many update kinds (forwards, channel posts, callbacks, reactions, business messages). A gate that reads the wrong identity field can be fooled. |
| 3 | **Leakage into traces and logs** | Observability tools hold a full copy of what flows through the bot. |
| 4 | **Supply chain** | Malicious packages aimed at Telegram bot developers exist, and the 2025 tj-actions/changed-files compromise (CVE-2025-30066) showed what a mutable CI dependency can do. |
| 5 | **Exposed dashboards and ports** | On a shared host, Docker port publishing can bypass the host firewall. |
| 6 | **Receipt text reaching a downstream LLM** | The export is read later by another LLM-driven project, so receipt text is data a model will read: a second-order injection path. |
| 7 | **Denial of wallet, decoder bugs, data kept too long** | Paid API loops, image-decoder CVEs, and financial data lingering in places it shouldn't. |

Ranked lower: prompt injection by the senders themselves (they are trusted household members), and webhook spoofing
(the bot uses long polling and has no inbound port).

## How the review worked

```mermaid
flowchart LR
    A["Threat landscape<br/>public evidence, ranked"] --> B["Threat model<br/>from requirements only,<br/>before reading code"]
    B --> C["Security plan<br/>every control checked<br/>against code and tests"]
    C --> D["Fixes and new tests"]
    D --> E["Independent review<br/>by two different models"]
    E --> D
```

- **Threat model:** 14 assets, 7 trust boundaries, 43 threats, each classified by STRIDE category and against the
  OWASP Top 10 for LLM Applications (prompt injection, sensitive information disclosure, improper output handling,
  excessive agency, unbounded consumption). Each threat is either answered by a named requirement or recorded as a
  gap.
- **Writing it before reading the code** made it say what the design *requires*, not what the code happens to do.
- **The security plan** then checked each control against the code, tests and deployment files, with evidence for
  each.
- **Two models reviewed the result independently**, and their findings were fixed before the work merged.

## The eight decisions

| # | Decision | What it answers | How it is proven |
|---|---|---|---|
| 1 | [Allowlist gate as the trust boundary](#1-the-allowlist-gate-is-the-trust-boundary) | Allowlist bypass, strangers, floods | Every Telegram update kind, sent as a stranger and as each member |
| 2 | [Membership from configuration only](#2-membership-comes-from-configuration-only) | Invite abuse, stale access | Startup refuses an empty allowlist |
| 3 | [Redaction before the LLM and storage](#3-redaction-happens-before-the-llm-and-before-storage) | Card data in storage, traces, LLMs | Type guard plus synthetic card numbers in every OCR shape |
| 4 | [Read-only LLM agents and a human Save](#4-llm-agents-have-read-only-tools-and-a-human-presses-save) | Prompt injection, bad output, cost | Tool list pinned to three; hard caps on paid calls |
| 5 | [SQLite and a versioned export](#5-sqlite-and-a-versioned-export) | Injection, corruption, schema drift | Parameterised SQL; schema hash frozen in a test |
| 6 | [Tracing reachable only on a private network](#6-tracing-is-private) | Exposed dashboard, trace leakage | Tests fail on any other published port |
| 7 | [Hardened containers](#7-hardened-containers) | Container escape, decoder bugs | Hardening settings pinned by a test |
| 8 | [Releases by digest](#8-releases-are-pinned-end-to-end) | Supply chain | Tests check SHA pinning and write scope |

### 1. The allowlist gate is the trust boundary

- One handler, first in the chain, sees every update. It lets through only an allowlisted member in a private
  chat, and drops everything else silently.
- Identity is `effective_user` only, never a sender chat, forward origin or inline-bot field. No user or no chat
  means reject, and an exception inside the gate also rejects.
- The bot asks Telegram for only the three update kinds it handles, and pins that on every start.
- **Proof:** an end-to-end test sends every update kind the installed library defines, for a stranger, the owner
  and the second member. A library upgrade that adds a kind fails until someone covers it.

### 2. Membership comes from configuration only

- At most two Telegram user IDs, set in configuration. No invite codes, no in-bot add or revoke.
- An earlier in-bot invite flow was removed after review: every defect found lived in that path (a revoked member
  still messaged, a stale cache after a revoke, an invite limit usable for lock-out). With membership fixed before
  polling starts, none of them can happen.
- Startup refuses an empty allowlist and logs which member labels loaded (labels only, never IDs).

### 3. Redaction happens before the LLM and before storage

- Privacy by design: data minimisation starts at the first step that sees the data.
- Payment card and loyalty-card numbers (sensitive personal data) are removed at the OCR boundary, and the type system makes it impossible to skip
  ([see the code](code-excerpts.md#1-a-type-only-redact-can-produce)).
- Photos are transient: memory-backed temp storage only, deleted in a `finally` block, with metadata stripped before
  the OCR provider sees a re-encoded JPEG.
- **Proof:** tests assert that card and loyalty digits reach no stored text, summary or trace span. The rules cover
  OCR's real failure modes: card numbers split across rows, spaced out, or with look-alike letters (`O` for `0`,
  `l` for `1`).

### 4. LLM agents have read-only tools and a human presses Save

- Least privilege for LLM agents: they return validated proposals only, with three read-only tools, no write,
  send or network tool, and redacted text only ([see the code](code-excerpts.md#4-the-agent-reads-and-proposes-nothing-more)).
- The damage a prompt injection can do depends on what the agent can do. Here, the worst case is a wrong proposal
  that a person sees and the Referee checks.
- Output is bounded: amounts and fields are validated, and control and bidirectional characters are stripped before
  storage, because the export is read later by another model.
- Cost is bounded per photo (one paid run, two attempts, a timeout) and by hard daily caps per member, with an alert
  when a cap is hit.

### 5. SQLite and a versioned export

- One SQLite file with a single writer. Every query is parameterised.
- Receipts are append-only: a correction is a new revision, and a delete leaves a deletion marker.
- Migrations are additive and snapshotted. CI runs the *previous* release's store tests against a database migrated
  by the new code.
- The export follows a public, versioned data contract whose schema hash is frozen in a test. It is written
  atomically and pulled read-only by the budget project with a key that can run exactly one command.

### 6. Tracing is private

- The tracing UI is the only published port, bound to a private network address, with authentication on and
  bounded retention.
- **Proof:** tests fail on any other published port, an all-interfaces binding, or a Docker socket mount.
- Spans carry stage names, counts and redacted text; never file URLs, tokens, photos or raw OCR text. HTTP
  auto-instrumentation is deliberately not installed, because file download URLs contain the bot token.

### 7. Hardened containers

- Non-root, read-only filesystem, all capabilities dropped, `no-new-privileges`, memory and process limits, and no
  Docker socket.
- Only the JPEG, PNG and HEIF decoders are opened, with a pixel check on the header before decoding, a decode
  timeout and a limit of two photos decoded at a time.
- **Proof:** a test pins the hardening settings.

### 8. Releases are pinned end to end

- Software supply-chain security: container images and base images pinned by digest; dependencies hash-locked; CI
  actions pinned by commit SHA; Dependabot proposes updates after a cooldown.
- Only the release job can write packages, it publishes only tags on `main`, and it never re-pushes a version.
- A digest pins the image but not the file that says how to run it, so deploys read the compose file from the
  release tag and cross-check the image digest, and refuse a compose file that asks for host access.
- **Proof:** tests check SHA pinning and the release job's write scope; a test fails on any token- or key-shaped
  string in tracked files.

## What the review caught

> [!IMPORTANT]
> **A message kind slipped past the handlers.** The new update-kind test showed that a `business_message` reached
> the fallback handlers, which matched any update. Telegram wouldn't actually deliver one, because the bot only
> subscribes to three kinds, so this was defence in depth rather than an exploitable path. The handlers now match
> only plain messages, and the test pins it for every kind.

> [!IMPORTANT]
> **The polling alert didn't cover what it claimed.** It counted errors the library's error handler saw, but the
> library never reports timeouts or a revoked token there, so a dead poller left the heartbeat green. Both
> reviewing models flagged it as blocking. The heartbeat now requires a completed poll in the last two minutes, and
> a test drives the library's real polling loop through timeouts, a revoked token and healthy empty polls.

## Trade-offs made on purpose

Some risks are inherent to the product and were accepted with mitigations rather than engineered away:

- **The OCR provider sees the photo before redaction.** Redaction has to happen after OCR. Only the metadata-free,
  re-encoded image is sent.
- **A Telegram account is a member.** The allowlist authenticates an account, not a person, so the mitigation is
  two-step verification and a passcode lock on both members' phones.
- **Deleting a receipt isn't instant everywhere.** Traces and encrypted backups age out on fixed schedules, and the
  delete confirmation tells the member how long other copies last.

> [!NOTE]
> This was a design and evidence review, not a penetration test. It records what was built and how it is proven; it
> is not a claim that the bot cannot be attacked.

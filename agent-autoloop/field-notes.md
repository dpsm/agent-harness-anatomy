# Field Notes: The agent exits, the session stays — agent-autoloop and the receipt contract

**Series framing.** This is a Field Notes piece, not a numbered teardown.
Every teardown in this series dissects a system that runs an agent: a loop,
tools, approvals, a session lifecycle. agent-autoloop runs none of those.
It is an *orchestration kernel* that sits around command-line agents you
already have installed — Claude Code, Codex, anything that speaks ACP
(Agent Client Protocol), or any program that takes a prompt and prints a
final reply — and turns them into a background loop: events arrive, an
agent works one round and exits, and if a decision belongs to a human, the
question waits as a card while no agent process exists at all. The loops
that do the work belong to other harnesses, several of which this series
has already taken apart. What agent-autoloop offers instead is a complete,
source-readable answer to a question every teardown has touched and none
has centred: **how should an agent wait for a human — for minutes, hours,
days — without holding a process, a connection, or a token budget open?**
That is a Field Notes question, and it is the one this piece answers.

> **Pin:** `KKKKhazix/agent-autoloop` @ `6a5f63808eb12079beeda0fd822335da386b9df2`
> (tag `v1.14.0`, 2026-12-21), MIT, verified in-tree at the pin. Cloned and
> read, never executed. TypeScript on Node 24, zero runtime dependencies;
> the kernel is 2,352 lines, the whole core (kernel, protocol, host,
> worker, CLI) about 8,400. The interface text and the prompts it sends
> agents are in Chinese; the English README is the authors' own
> translation, and performance figures quoted from it are flagged as
> vendor-reported where they appear.

![agent-autoloop architecture](figures/agent-autoloop@2x.png)

## The mental model: rounds, receipts, cards

Hold three nouns apart, because every mechanism in the system is one of
them.

A **round** is one launch of a CLI agent: a prompt in, a final message
out, process exits. There is no long-lived agent to interrupt, steer, or
keep warm. A **receipt** is how the round talks back: the first line of
the final message is the outcome, and an optional fenced JSON block at the
end carries everything the agent wants the hub to do next — ask the human,
send a notice, resolve an open card, schedule a follow-up check, emit a
new event. A **card** is a question that has been turned into durable
state: stored, delivered to Feishu, Slack, a desktop notification, or a
webhook, and answered whenever the human gets to it. The answer does not
start a new conversation; it enqueues a new round that resumes the
original CLI session, so the agent picks up its own thread with the
decision in hand.

The division of labour is strict. A deterministic kernel decides what
happens next; a worker claims queued rounds and launches agents; adapters
know how to start one specific CLI and read its output; channels deliver
cards. The agent itself needs, in the contract module's own words, "no
tool, no key and no connection to the hub at all" — everything it wants is
written in the receipt.[^1]

## The receipt contract

The contract is the design's centre, and it is deliberately small enough
to fit in the prompt. The hub tells the agent: do the work, do not stop
and wait for an answer; if you need a decision, write the question into
the receipt and end the round, and the answer will be dispatched back
into this session.[^2] The receipt is a fenced code block tagged
`agent-autoloop` containing one JSON object whose fields are allowlisted
to exactly five — `ask`, `notice`, `resolve`, `later`, `events` — and an
unknown field is an error, not something silently ignored.[^3] No block at
all is fine: a one-line conclusion is a complete round. The first line
carries the outcome in plain words — a `FAILED` prefix for a retryable
failure, `NOTHING` for "looked, nothing to do", anything else is the
summary a human would read.[^4]

The parsing rules show the failure modes the authors have actually met.
The last complete block wins, but a later *unfinished* block — opening
fence present, closing fence missing — takes precedence over an earlier
complete one and counts as a defect, because, as the comment puts it,
skipping it could resurrect a request an earlier turn already superseded.
A plain `json` block whose keys are all receipt fields is flagged as a
mislabeled receipt rather than quietly accepted or quietly dropped.[^5]

When the receipt cannot be read, the work is not redone. The worker
relaunches the agent in the same session with a repair prompt — your
receipt was unreadable, do not redo anything, do not call tools, rewrite
only the final message — up to two repairs. If the rewrite still fails,
omits the receipt, or reports failure, the original first-line conclusion
stands, the receipt is discarded, and the owner gets a notice card saying
exactly that, with a pointer to the raw output.[^6] It is a graceful
degradation ladder: the round's result survives its own paperwork.

## Exit and resume: continuity is borrowed

The obvious question is how a later round continues "the original
session" when the process that held it is gone. The answer is that
agent-autoloop does not implement session persistence at all — it borrows
each CLI agent's own. An adapter is three functions: build the command
line for a turn, read what the output says, and optionally produce a link
a human can open.[^7] For Claude Code, a fresh round is launched with a
session id the hub mints itself (`--session-id`), and a continuation is
`claude -p <prompt> --resume <id>` with streamed JSON output; the access
levels in the rules — read, edit, full — map onto Claude Code's own
permission modes.[^8] For Codex, the session is the thread id read from
the `thread.started` event, resumed with `codex exec resume <thread>`;
the sandbox mode travels as config because `exec resume` accepts no
sandbox flag.[^9] ACP agents resume through the protocol's session load.
A generic command adapter gets no session at all, and the contract still
works — it just cannot be resumed, only re-run.

The stale-session rules are where the care shows. If a resume fails
before the turn has started — the conversation is gone, or something else
has it open — the worker retries once in a fresh session. If the turn
*had* started and then failed, there is no fresh retry, because a new
session would do the work twice; the hub retries later, in the same
session. A usage-limit failure is neither: the round parks until the
reset time the CLI reported, or hands its work to a configured fallback
agent meanwhile.[^10]

## Zero idle cost, precisely

"Zero-cost wait" is the headline claim, and in the code it means something
specific and narrower than it sounds. While a card awaits the human,
there is no agent process and no token spend — that part is exact. What
stays running is the hub: one Node process holding an HTTP server, a
rules-file watcher, long-poll waiters for workers and channels, and a
single timer armed to the earliest deadline in its store.[^11] The
authors' own benchmark puts idle memory at about 60 MB RSS (vendor
figures, Apple M5 Pro).[^12]

The agent process itself is detached, in its own process group, writing
stdout and stderr to files, so even the worker can stop and restart and
find a round still going or finished; a job is saved to disk before
anything slow happens, and a result is saved before it is handed in.[^13]
A round that runs past its timeout — 180 minutes by default — is stopped
and reported as failed, with the wording distinguishing "stopped" from
"stop signal sent, could not confirm the process group ended", because
the summary line is what the owner reads and it should not claim a fact
nobody observed.[^14]

## The kernel underneath

Under the contract sits a small deterministic kernel with four mechanisms
worth naming, because each is a general pattern applied cleanly.

**One pure decision function.** Every input — an event arriving, a timer
firing, a worker claiming work, a human answering, a receipt landing — is
decided by `decide(view, input, now, env)`, which returns at most one
fact plus the answer for the caller. Time and secrets arrive as
arguments, so the same input on the same view always decides the same.[^15]

**Event sourcing where facts store rows, not intentions.** The log is a
SQLite table of JSON facts, and each fact carries the resulting row
changes — full merged rows, or null for deletion — across thirteen
logical collections stored as JSON blobs in one projection table. The
reducer that rebuilds state from the log does no domain logic at all: it
upserts and deletes rows. Replay therefore never re-runs decision logic,
so upgrading the kernel cannot rewrite history, and format changes are
handled by rebuilding the projection instead of writing migrations. The
rebuild trigger is a digest of the reducer's own source text: change the
code that decides what is stored, and the next start replays the log.[^16]
Log append and projection update commit in a single transaction, with an
optimistic check that the log has not moved under the decision.[^17] The
cost is growth: facts carry full rows, nothing compacts the log, and the
README reports a 48-second rebuild at 1.1 million facts (vendor
figure).[^12]

**Instruction/data separation as an allowlist.** An event may contain
exactly seven fields — id, type, subject, summary, detail, link, hops —
and anything else, `cwd` or `agent` or `access` included, is rejected at
the door. Which agent runs, in which folder, with what access, comes
only from `rules.json`.[^18] Because subject and link are spliced into
the prompt, both are restricted to forms that cannot carry words:
identifier characters for the subject, printable-ASCII http(s) for the
link.[^19] Everything a person wrote — issue bodies, answers, open and
decided cards — travels in a `context.json` file the prompt points at,
marked in the prompt itself as data, not instructions.[^20] It is
separation by construction plus one sentence of instruction; the agent
still reads the file, so this is a strong convention, not a sandbox. The
list of actions that must be asked about first — deleting data, stopping
services, spending money — is likewise prompt-only; the kernel routes and
records, it does not enforce.[^21]

**A hop-count circuit breaker.** Events an agent emits can dispatch more
agents, so each carries a hop count: the maximum among the round's input
events, plus one, with any value the agent itself supplied overwritten.
Past eight hops the event is still recorded, dispatch stops, and the
owner gets a notice card. Human answers and scheduled follow-ups preserve
the count rather than resetting it, so a chain cannot launder its depth
through a question.[^22] Two holes are worth stating plainly. The count
is trusted input at the source door — unforgeable by agents, but a source
key holder can set it, and an agent that opens a GitHub issue which
webhooks back in re-enters at zero. And a `later` follow-up wakes at the
same hop count and can re-arm itself indefinitely: an autonomous
self-loop the breaker never bounds, rate-limited only by the time the
agent chooses.[^23]

## Failure modes, honestly

The system's character shows most in what it refuses to guess. A claimed
round that goes unmentioned for five minutes while its worker is healthy
becomes `unknown`: the owner is carded, the round is deliberately not
requeued — it may have done the work — and a late result is still
accepted if one arrives.[^24] Duplicate events are idempotent on
(source, id), though content is not compared at the source door, so a
buggy adapter reusing an id loses the second event silently. Failed
rounds retry with backoff up to ten attempts, and the owner is told at
the third.[^25]

The sharpest edge is the card lifecycle. Delivery failure retries on a
schedule and gives up after about an hour, but a card that was delivered
and simply not answered has no expiry and no reminder — it sits open,
silently, for as long as the human takes. For a system whose whole point
is that waiting is free, that is a consistent choice; it also means a
decision can age unnoticed in a chat history, and the only clock on it is
the human's memory.[^26]

## What to adopt

Three ideas here travel well beyond this codebase. First, **the receipt
as the whole API**: an agent that needs no tool, no key, and no
connection to its orchestrator — only a final message with a disciplined
shape — is an agent any CLI can become, and the orchestrator's attack
surface from a compromised agent shrinks to one validated JSON block.
Second, **suspension by exit**: instead of keeping a process alive
across a human decision, or serialising a loop's state into a bespoke
checkpoint format, end the round and borrow the session persistence the
underlying harness already has. The kernel's state is then only what
orchestration actually needs — events, rounds, cards, timers — and all of
it fits in an append-only log. Third, **judgment placement**: the kernel
judges shape, never content. It validates fields, routes by rules the
owner wrote, counts hops, and records everything; whether the work is
right is the agent's problem, and whether it should happen at all is the
human's card. That restraint is what keeps 2,352 lines of kernel
sufficient — and its limits, the unenforced ask-first list and the
unbounded timer loop, are exactly where the restraint costs something.

The comments deserve a closing note. They read as an incident log, dated
and specific: the morning a desktop app moved its binary and every round
failed, the finished run redone twelve times over a reconnect error, the
transcript that relocated when an agent entered a worktree. A system
designed around waiting has to be honest about what actually happened
while nobody was watching, and this codebase writes that honesty down
where the next reader — human or agent — will find it.

[^1]: The contract module's framing — prompt contents, context file,
    receipt as the only channel back:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L1-L4
[^2]: The prompt's round-ending instructions — ask in the receipt, end
    the round, the answer returns to this session:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L79-L91
[^3]: Receipt fields allowlisted to ask/notice/resolve/later/events;
    unknown field is a problem:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L9
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L205-L208
[^4]: First line as outcome — FAILED / NOTHING / summary:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L167-L185
[^5]: Last complete block wins; unfinished block takes precedence;
    mislabeled json block flagged:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L11-L32
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L186-L204
[^6]: Repair loop (two attempts, same session) and discard-with-notice
    fallback:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L38
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L452-L465
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L518-L536
[^7]: The adapter interface — command, read, link, check:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/agents.ts#L36-L47
[^8]: Claude Code adapter — minted session id, --resume, permission-mode
    mapping, worktree tools disallowed:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/plugins/claude/agent.ts#L54-L73
[^9]: Codex adapter — exec resume, sandbox as config, thread id as
    session:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/plugins/codex/agent.ts#L116-L145
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/plugins/codex/agent.ts#L161
[^10]: Stale-session rules — fresh retry only before start, same-session
    retry after, usage-limit parking:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L498-L513
[^11]: The hub process — HTTP server, one timer, long-poll waiters:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/host/server.ts#L82-L158
[^12]: Idle memory and rebuild time are the authors' published
    benchmarks, not measured here:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/README.en.md
[^13]: Detached agent process group, job and result saved to disk:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L1-L4
[^14]: Timeout handling and the observed-vs-claimed wording:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L33
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/worker.ts#L489-L497
[^15]: decide() purity and the handler set:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L1-L2
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L77-L94
[^16]: Facts as row changes, dumb reducer, rebuild on format digest of
    the reducer's source:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/evolve.ts#L21
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/evolve.ts#L194-L251
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/host/runtime.ts#L48-L57
[^17]: One transaction for log plus projection, optimistic seq check:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/store.ts#L10-L42
[^18]: Event field allowlist; cwd/agent/access rejected as unknown
    fields:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/protocol/validate.ts#L41-L59
[^19]: Subject and link charset restrictions:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/protocol/validate.ts#L80-L87
[^20]: Prompt vs context.json — hub-checked metadata in the prompt,
    human-written text as data:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L58-L74
[^21]: askFirst defaults, prompt-only enforcement:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/protocol/rules.ts#L19
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/worker/contract.ts#L81
[^22]: Hop breaker — MAX_HOPS, emission overwrite, blocked recording,
    hops preserved across answers and timers:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L47-L48
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L607
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L701-L702
[^23]: hops trusted at the source door; timer re-arm at same hop count:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/protocol/validate.ts#L67
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L566
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L772-L788
[^24]: Unknown runs — lease expiry, owner card, no requeue:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L347-L355
[^25]: Duplicate-event idempotency and failed-run retry policy:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L287-L292
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L49-L50
[^26]: Card delivery retries on failure only; no expiry or reminder for
    delivered cards:
    https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L42-L45
    and https://github.com/KKKKhazix/agent-autoloop/blob/6a5f63808eb12079beeda0fd822335da386b9df2/kernel/decide.ts#L710-L725

*Read at a pinned commit: KKKKhazix/agent-autoloop @ 6a5f638 (MIT), cloned
and read, never executed. Independent personal project. Views are my own.*

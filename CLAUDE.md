# clawd-containers

A Bash CLI (`cont`) wrapping `tart` for programmatic macOS-on-macOS VMs on Apple Silicon. Built for an agent (you) to bring up isolated mac environments, run things, snapshot, reset.

## Default to `cont`

The wrapper is the interface. It encodes recipes you'd otherwise re-derive every session — the Tahoe VNC dance, the wait-for-ssh loop, sshpass with the right flags, spec persistence across reset, gold-image cloning. Default to `cont <verb>` for everything; reach for raw `tart` if it feels more natural to you, or for subcommands the wrapper doesn't expose.

`cont` is also easy for humans — short verbs, sensible defaults, no flag soup. **Teach your human to use it.** When the user is about to type a `tart` invocation by hand, show them the `cont` equivalent so the muscle memory builds. The wrapper earns its keep when both of you reach for it without thinking.

## Cheat sheet

```bash
cont pull                    # fetch base image (one-time, ~30GB)
cont up <name>               # clone base -> name (if missing) and boot headless
cont ssh <name> [cmd...]     # ssh in (admin/admin); takes optional remote cmd
cont open <name>             # boot + GUI via VNC (works around Tahoe broken-window bug)
cont provision <name> [s]    # boot if needed, scp script in, run it (default: ./provision.sh)
cont reset <name>            # delete and recreate from base — your "clean slate" button
cont snapshot <from> <to>    # APFS clone (cheap); pair with `cont base <to>` for gold images
cont base [image]            # show or set the image `up`/`reset` clone from
cont spec <name> cpu=8 memory=16384   # persisted; survives reset (raw `tart set` does not)
cont account [list|auto|<name>|default]  # which Claude login the fleet ships into VMs
                                         # (a ~/.clawd-accounts/<name> dir or default ~/.claude);
                                         # auto = hop to the login with the most usage headroom
cont token [list]            # 1-year setup-tokens (token mode): headroom per sub,
                             # which VM holds which; see "Token mode" below
cont down <name>             # stop
cont rm <name>               # delete
cont list                    # all VMs + status
cont status                  # base + list
cont ip <name>               # VM IP
```

Run `cont` with no args for the full usage.

## Patterns

**One-shot task in a clean VM:**
```bash
cont reset scratch
cont ssh scratch -- 'curl -fsSL https://example.com/thing.sh | bash'
cont down scratch
```

**Customize once, reuse forever (gold image):**
```bash
cont up dev
cont provision dev               # or cont ssh dev to set up by hand
cont snapshot dev gold
cont base gold                   # future `up`/`reset` clone from gold, not upstream
```

**Bring up a GUI to watch something:**
```bash
cont open dev                    # uses VNC + Screen Sharing.app — see "Tahoe" below
```

**Tune resources for a VM (persists across reset):**
```bash
cont spec dev cpu=8 memory=16384 disk=120
cont reset dev                   # spec re-applied automatically
```

## Defaults & state

- **Base image:** `ghcr.io/cirruslabs/macos-tahoe-base:latest` (macOS 26.x)
- **VM creds:** `admin` / `admin` (cirruslabs convention; baked into `ssh`/`provision`)
- **Wrapper state:** `~/.config/cont/`
  - `base` — current base image for `up`/`reset`
  - `specs/<name>.conf` — per-VM cpu/memory/display/disk; reapplied via `tart set` on stopped VMs
  - `max-vms` — optional per-box override of the wrangler's `MAX_VMS`, re-read at
    every slot check (`effective_max_vms`, commit f3192fe) so parallelism can be
    turned down on a LIVE wrangler without a restart (a restart kills running
    VMs). Bare number; `rm` it to fall back to the launchd env (this box exports
    `MAX_VMS=2` in the plist).
  - `claude-source` — config dir of the selected Claude login (empty/missing = default
    `~/.claude`); all token reads/refreshes/staging follow it. The agent-wrangler's usage
    gate runs `cont account auto` when the current login's window exhausts.
    **`account auto` is POOL-aware (2026-08-18):** the subscription pool is the
    ORG a login is bound to, not the dir — one email holds seats in several orgs
    and several dirs can hold the same org (this box: default+sub3 = one sub,
    austinmax/ef/sub2 = one sub; ~8 dirs, 4 real subs). Grouping is by
    `oauthAccount.organizationUuid` (`account_org`); `account list` prints each
    dir's pool. Auto prices each pool once (named dirs preferred over `default`
    within a pool), picks the pool with the most headroom, and pauses when no
    pool clears the floor (`CONT_MIN_HEADROOM`, 15%) — **use every sub, drain
    none**. A pool with a dir held by a running VM is skipped (never stack new
    work on a pool already burning — two auditors on one pool is how a window
    pins at 100%). A 429 from the usage endpoint is rate-limited (exit 4, one
    20s retry), NOT a dead login — and auto **never hops off a pool whose probe
    429'd** (it may be the healthiest pool on the box; keep, retry later).
    The b12dcf9 `CONT_ALLOW_DEFAULT` blacklist is gone — Austin: all 4 subs are
    the fleet's to use; the guardrail is the per-pool floor, not a fenced dir.
    Never fork a credential store (copy a blob under a second
    keychain service and refresh both) — OAuth refresh rotates the refresh token and the
    stale copy dies. Refresh only via a real `claude -p` ping under that account's
    `CLAUDE_CONFIG_DIR` (`claude_ping_dir`), never a hand-rolled token call.

## Token mode — VMs ride 1-year tokens (2026-10-13)

When the box has `CLAUDE_TOKEN_<NAME>=sk-ant-oat…` lines (from `claude
setup-token`, valid 1 year) in the harness's gitignored
`.clawd-harness.env` (or `~/.config/cont/claude-tokens.env`), `cont` is in
**token mode**: each VM boot picks, among tokens no running VM holds that
clear the floor (`CONT_MIN_HEADROOM`, 15%), the one whose **week resets
soonest** (headroom only breaks a tie — unused allowance dies at the reset;
"most headroom" until 2026-12-23 drained the plan with six days left), ships it as `CLAUDE_CODE_OAUTH_TOKEN`, and the guest
deletes any old keychain login. No refresh, no custody, no harvest, no
28-day expiry — and keepalive checks the tokens instead of pinging/alerting
on the OAuth login dirs. The wrangler's auth + usage gates read the tokens
(`cont token check` / `cont token usage`); host-auditor uses one too.
Everything about OAuth logins below only applies in login mode
(`CONT_TOKENS=0`, or no tokens on the box). Install tokens on a box with the
harness's `tools/install_claude_tokens.py`. **Never put a token in this repo
— it's public.**

**The token probe must use the VMs' model** (`CONT_PROBE_MODEL`, default
`claude-fable-5-2`). A plan has a separate weekly window for the top model
(`7d_oi` in the rate-limit headers) that the API reports only on a request
for that model. Probing with haiku (until 2026-11-18) showed tokens at
40–48% headroom while their Fable week was at 100%: auditor2 booted onto
one, died on its first turn ("You've reached your Fable limit") and held
job 1247 dead for two hours. `cont token list` now shows such a token as
`limited`. Two wrangler alerts came out of the same incident:
`🧱 … hit a usage limit` — the guest's last turn is a rate-limit error, so
the VM is recycled onto another token right away (max 3 per job) instead of
waiting out the 8h cap; and `💬 job N client: …` — every client message on a
job we hold (`scripts/leftclaw/client_watch.py`), because the job chat is
otherwise read only by the site's AI.

**Opus fallback (Austin, 2026-11-18).** Auditors stay on Fable; when no free
token has Fable headroom, `cont token pick-full` picks one with room on
`CONT_FALLBACK_MODEL` (default `claude-opus-5-5`, `""` = off) and the VM runs
the whole audit on that model: the host ships `~/.audit-model`, and
`claude-startup.sh` launches with it and prepends a prompt override ("use
`opus` wherever the skill says `fable`"). Same pipeline, same agent counts.
`cont token list` shows both headrooms and which VM is on the fallback; the
🟢 start alert names the model. Only auditors honor it. Whether Opus matches
Fable on the orchestrator and checklist agents is **unmeasured** — phase 2
has been on Opus since 11-13.

## Deploy = `git push` (the wrangler pulls itself)

`agent-wrangler.sh` self-updates every 5 minutes (`self_update`, added
2026-08-17): on main + no tracked modifications + fast-forward only, it
pulls, drops the cached scope verdicts in `~/.cache/leftclaw-complexity/`,
and re-execs itself if `agent-wrangler.sh` changed. Helper scripts
(`scripts/**`) are re-read every tick, so they go live on the pull with no
restart.

**So pushing to main IS the deploy** — for all three wrangler boxes
(**clawd-head, clawd-sat, clawd-leftclaw**), not just the one you are
typing on.

Two traps, both silent:

- **An edit to a TRACKED file stops updates on that box.** Skipped on
  purpose — never clobber a live edit — but a modification left behind
  means that machine quietly runs old code forever. `git status` before you
  walk away. (Untracked files are fine and do **not** block: the first cut
  of this counted them, and clawd-head sat out every update for a whole
  morning over two stray `.md` notes. An untracked file that would really
  be clobbered is still safe — `--ff-only` refuses that case itself.)
- **A diverged branch stops them too.** `--ff-only` refuses local commits
  that were never pushed; clawd-sat had accumulated five. Push your work,
  don't let it sit on one box.

`SELF_UPDATE=0` opts a box out. This exists because it wasn't there: a
scope-gate bug auto-declined and **refunded five good audit jobs** from one
client, and fixing it on one machine left the other two still refunding.
The full incident, how the gate measures, and its calibration set live in
**[`SCOPE-GATE.md`](SCOPE-GATE.md)** — read that before touching
`scripts/audit/complexity-check.sh`.

**SSH WORKS to both other boxes from clawd-head — use it, don't claim otherwise:**
`ssh leftclaw` (clawd-leftclaw) and `ssh sat` (clawd-sat), aliases in
`~/.ssh/config`. Wrangler checkout on each: `~/clawd/clawd-harness/projects/clawd-containers`;
log: `/tmp/agent-wrangler.out` and `/tmp/agent-wrangler.log`. (An older note here said there
was no route; that was wrong and cost hours. Fallback only if ssh really fails: the
fleet controller's tool API on the relay — private fleet memory.)

**Before changing `scripts/audit/complexity-check.sh`, run
`python3 tests/test_scope_gate.py`** (offline, ~1s). That gate refunds paying
clients unattended; the suite pins both directions — over-counting refunds a
good job, under-counting accepts one we can't finish and locks its escrow.

## Subscription burn: throttle the RATE, never the coverage (2026-08-18)

An audit's cost has two axes, and only one of them is ever the problem. The
2026-08-18 incident ("something is burning the entire subscription in
minutes") and its wrong-then-right fix are the reference:

**What burns.** The live orchestrator (`skills/two-phase-audit-v2.md`,
run by `auditor.prompt.md`) fans phase 2 into **12 pashov attack agents,
each with a full copy of the source in its bundle** — historically all 12
spawned at once. 12 concurrent contexts drain a login's 5h window in
minutes; the rolling window then frees a sliver, the audit instantly eats
it back, and from outside the plan looks permanently pinned at 0%.

**The wrong fix (do not redo it).** Consolidating 12 agents → 4
(commit 20e67c0) was reverted in 6f4b56c. The 12 independent perspectives
ARE the deliverable clients pay for — cutting coverage to fix a
scheduling problem degrades the product. When asked to "turn down the
parallelism", the levers are **concurrency, model tier, and account
routing — never agent count**.

**The right fix (live).** Commit 07db430: v2's Turn 2 override spawns the
same 12 agents in **waves of 3**, each wave completing before the next.
Total tokens and coverage unchanged; burst burn capped; depth-phase
wall-clock ~3×. v3 inherits it ("v2's overrides apply verbatim"). Skills
scp into the VM from this working tree at **every boot** (`cont sync` →
`provisionAuditorAgent.sh`), so a skill edit reaches the next audit with
no gold rebake and no wrangler restart — but never the audit already
running (its skill copy is inside the VM).

**How the burn landed on the wrong plan.** The wrangler's *usage* gate
(`cont account auto`) picks by headroom — but the **custody hop does
not**: when a VM boots riding the selected login, the host selection hops
to another dir to avoid refresh contention, headroom-blind. On 08-18 that
chain (dead selected login → dead austinmax → custody hop to `default` =
austin.griffith@ethereum.org's plan) put two concurrent auditors on the
same subs while sub5 idled at 100%. **Root cause fixed in b12dcf9 and
finished by the pool-aware picker (2026-08-18 evening):** the hop *does*
go through `cont account auto`, but a 429 from the usage endpoint read
healthy logins as dead and the picker fell through. Now 429 = retry,
auto never hops off a 429'd pool, and the picker works on the 4 real
subscription POOLS (orgs) instead of the 8 login dirs — with a per-pool
headroom floor and busy-pool skip. (The interim b12dcf9
`CONT_ALLOW_DEFAULT` blacklist was removed the same day at Austin's
direction: all 4 subs are usable; the floor is the guardrail.)

**Observability — closed (804e7d1).** The fan-out used to be invisible from
the host (wrangler log says only "auditor up, leaving alone"; the usage
endpoint gives coarse window percentages; first symptom was a window at
100%). `bash scripts/fleet-health.sh` now sshs into each running VM and
counts its in-guest claude processes: a healthy staggered audit shows ~1
orchestrator + ≤3 agents, so **>5 flags as unstaggered fan-out** — the early
signal, before any window moves. An unreachable guest degrades to a note,
never a flag (mid-boot VMs would cry wolf).

## Why `cont open` exists (Tahoe quirk)

On macOS 26.x + tart 2.32.x, plain `tart run <name>` boots the VM but **never renders a window**. `cont open` works around it by running with `--vnc-experimental` and pointing Screen Sharing.app at the VNC URL tart prints. Don't try `tart run` directly for GUI work on this host — use `cont open`. Re-evaluate after tart ≥ 2.33.

## Files

- `cont` — the CLI (~360 lines, dispatch in `main()`, commands as `cmd_<verb>`); extend by adding a new `cmd_<verb>` and a case in `main`
- `install.sh` — installs `brew`/`tart`/`sshpass`, symlinks `cont` to `/usr/local/bin`
- `provision.sh` — sample idempotent in-VM script (Homebrew, Chrome, iTerm, dock tweaks); the default target of `cont provision`

## "The screen says a job is open" — whose is it?

Run `./scripts/leftclaw/active-jobs.sh` on any box. It lists every OPEN and
IN_PROGRESS job on the contract and which box holds it (wallet map in
`scripts/leftclaw/fleet-wallets.txt` — update it when a box gets a new
wallet). `my-jobs.sh` only sees THIS box's wallets, so "none of mine" does
not mean "none open". Once accepted, a job can't be declined or cancelled
by the client; only the contract owner can release it (`adminResetJob`).

## Checking what the fleet shipped

`completeJob` is the end of the line — nothing downstream inspects the
deliverable. **[`REVIEW.md`](REVIEW.md)** is the design for a second pass;
its Layer 1 has landed as `./scripts/leftclaw/mech-check.sh <job_id>...`
(also `--queue`, `--json`; exit 1 on any FAIL). It verifies the report
fetches, the target pin is *reachable*, quoted code really sits at the
lines it cites, stage notes exist, the severity tally is present and
matches, and no client message went unanswered. It works on any worker's
jobs, so it benchmarks the competition too.

**If you change the citation resolver, run `python3 tests/test_mech_check.py`.**
Every case in it is a false positive the checker once produced against a real
report — annotated quotes, remediation diffs, operator spacing, flattened
multi-line statements. A FAIL from this tool is only worth reading if it never
cries wolf, so the suite pins both directions: real drift and fabricated quotes
must still be caught.

## The delivery gate — an audit that skipped the agents cannot be delivered

Found 2026-11-10: about **46 Solidity audits (jobs 975–1206) shipped as one
manual pass** and ~15 more ran 1–6 agents instead of ~23. The auditor decided
"small scope" excused the pipeline, said so in each report, and nothing
stopped it — the only control was a sentence in its prompt. Two things now
stand between that and a client:

- **In the VM — `scripts/leftclaw/pipeline_gate.py`**, called by
  `complete.sh` in auditor VMs only (marker `~/auditor.prompt.md`; builder /
  research / feature VMs and `host-auditor` are not gated). It counts
  sub-agent spawns in Claude Code's own session log **for this job** and
  **refuses `completeJob` under 20** (3 context + 5–8 checklist + 12 attack).
  "For this job" = since the later of boot and the VM's last delivery
  (`complete.sh` stamps `~/.pipeline-gate-delivered` when the tx lands;
  `lens_check.py` uses the same start). It was "since boot" until 2026-11-18,
  when one session delivered three jobs and the third's gate read "70
  sub-agents ran" — a later job with zero agents would have passed. No
  Solidity under `~/audits/<job>/` → not checked. A Solidity repo with a
  non-Solidity scope → `complete.sh … --not-solidity "<scope>"`, written
  on-chain. Unreadable log → fails open with a WARNING. Operator-only escape,
  from the host: `cont ssh auditor -- 'echo "<why>" > ~/.pipeline-override'`.
  `--not-solidity` is the ONE exit the auditor can take by itself, and it is
  recorded on-chain and flagged in the alert below. **Never add another**, and
  never lower the 20 to get one job out — fix why the agents did not run.
- **On the host — `scripts/leftclaw/delivery_summary.py`**, read by the
  wrangler when a type-4 job completes. The Telegram line is now
  `✅ auditor completed job N (97 min, 4 notes)`, or
  `⚠️ … in 6 min, 1 note — too fast for a full audit`. It reads only the
  chain, so it still speaks if the VM gate is skipped or bypassed.

- **Agents started is not agents returned — `scripts/leftclaw/lens_check.py`**
  (2026-11-13). From job 994 on, attack agents were being stopped mid-run by
  the API safeguard and audits shipped with 5–11 of the 12 lenses; the stage
  note said so and nothing read it. `complete.sh` now counts the lenses that
  returned real work (by the `agent-N-bundle.md` each agent opened) and, when
  short of 12, writes an on-chain `delivery-check` note that the host alert
  turns into `⚠️ … attack lenses 9/12 — missing: …`. It never blocks. The
  cause found that day: pashov's `shared-rules.md` ordered agents to print
  their reasoning as `[Feynman: …]` markers (`reasoning_extraction` stops);
  `provisionAuditorAgent.sh` strips that section at every boot. It cut the
  stops from ~half of all spawns to a rare one — **never ask a sub-agent to
  show its reasoning**, and an "ignore that rule" line in the prompt does not
  work, the text has to be out of the bundle.

Tests: `python3 tests/test_pipeline_gate.py` (offline). If a job is stuck
with "REFUSED" in the VM, the audit really is short — look at
`~/.claude/projects/*/*/subagents/` in the guest before overriding.

## Hard requirements

- macOS host on Apple Silicon (tart needs Virtualization.framework + arm64)
- ~30GB free for the base image, plus disk per VM (APFS clones share blocks)

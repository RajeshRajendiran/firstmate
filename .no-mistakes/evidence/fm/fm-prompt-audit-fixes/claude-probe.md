Captain, here is what the index says for each case. I only read files; nothing was run or changed.

**(A) Standalone bootstrap printed `RECORD_HYGIENE:` → `bootstrap-diagnostics`**
- Deciding fragment: "or a standalone `bin/fm-bootstrap.sh` or `bin/fm-startup-network.sh` run, prints an actionable diagnostic line (... `RECORD_HYGIENE:`, or `FMX:`)".
- `session-start-recovery` does not apply, because its trigger is "when the **session-start digest** reports...", and you ran bootstrap by itself.

**(B) Claude scout, one profile, `config/claude-accounts` declared → `quota-array-dispatch` and `harness-adapters`**
- `quota-array-dispatch`: "or before a Claude or Codex ship or scout dispatch from a home that declares `config/claude-accounts` or `config/codex-accounts`". The single profile doesn't matter, since this is a separate "or" trigger from "more than one profile candidate".
- `harness-adapters`: "load before spawning or recovering a crewmate or secondmate". A scout is a crewmate spawn.

**(C) Same, with no accounts files → `harness-adapters` only**
- The same "load before spawning..." fragment decides it.
- `quota-array-dispatch` does not load. One profile fails "resolves to more than one profile candidate", and with neither accounts file the second trigger fails too.

In B and C, other triggers can still add skills. For example, a scout on the firstmate repository also needs `firstmate-self-repo`: "before dispatching... any task whose project is the firstmate repository itself".

**(D) Supervision after an Orca spawn**

The skill gives no Orca-specific watcher command. It says to follow (`.agents/skills/firstmate-orca/SKILL.md:48`):

> "The one live supervision cycle from the emitted protocol (`AGENTS.md` section 8) whenever there are tasks in flight and this session owns supervision."

The emitted protocol is the supervision block in the session-start digest, rendered by `bin/fm-supervision-instructions.sh`. For a Claude primary, that script selects `docs/supervision-protocols/claude.md`, which means:

- **Arming:** run nothing to arm it. The Stop `asyncRewake` hook, `bin/fm-claude-stop-autoarm.sh`, owns arming and re-arming "never by you", and starts or attaches one cycle at each turn end.
- **On a `Stop hook feedback` wake:** run `bin/fm-wake-drain.sh` first and handle the wake. Then run the exact `--ack-through` command printed as `WAKE_ACK_REQUIRED`. Do not run `bin/fm-watch-arm.sh` after an ordinary wake.
- **If the hook fails:** drain, then inspect the hook registration and watcher startup path. Do not fall into a manual-arm loop.
- **Supervision host:** it is on by default for Claude, so the block also appends `docs/supervision-protocols/supervision-host.md`. The Stop hook then runs the host in the arm's place. `config/supervision-host-off` opts out; I didn't check whether this home has it.
- **Away or quiet mode:** if either is active, its own instructions (`/afk` or `/quiet`) govern instead.

The skill's other post-spawn checks are `bin/fm-peek.sh fm-<id>`, the Orca fields in `state/<id>.meta`, and `bin/fm-crew-state.sh <id>` when current state matters. Those inspect the task and do not replace the supervision cycle.

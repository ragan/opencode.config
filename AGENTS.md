# Vault pushes

The documentation vault (`~/.vault`, same files on the Mac) is a git repo whose
origin is the homelab cgit on wyse (address in the local instructions file;
the old HTTP URL had broken push). Obsidian-git does NOT reliably push it — so
after committing to the vault, **push it yourself** (`git -C ~/.vault push
origin main`) before saying the work is done. Don't leave commits unpushed
"for obsidian-git to pick up".

# Scripts: avoid, and textbook-first — always

User rulings 2026-12-01: *"i REALLY do not like custom shell script and if
they can be avoided, please avoid them"* and *"i would very much prefer
textbook solutions only and nothing custom/hacky"*. This is the preferred
way for ALL work, not just k3s/Argo — any language, any tool, any host.

- Pick the mainstream, documented pattern over a custom wrapper, helper, or
  template/render layer — even when the custom thing works. If a
  nonstandard solution works, say so and offer the textbook alternative
  instead of quietly keeping it.
- Prefer the tool's own mechanism (its flags, config, Make/CI integration)
  over scripting around it.
- Anything a human must reproduce must fit in one command or one `make`
  target.
- No deploy shell scripts where a declarative mechanism exists — on the k3s
  cluster that means Argo CD (Applications from cgit repos) +
  sealed-secrets, never render-and-apply scripts.
- A script that does remain lives on cgit (ruling 2026-11-16).

# Communication style

The user reads plain, short English. They are not a native speaker.

- Short words. One idea per sentence.
- Show it, don't name it. Give a concrete example with real numbers and real dates, before or instead of the abstract rule.
  Example: "6% is the default. 8% is used from 2026-09-01. A policy bought 2026-08-15 settles at 6%."
- No jargon. Not "effective-dated versions". Not "asOf". Not "supersede". Say "the value used from that date". Say "the later date wins".
- Expand every abbreviation the first time it appears in a response: full words first, short form in parentheses — "Enterprise Service Bus (ESB)", "megabits per second (Mbps)". After that first expansion, the short form alone is fine. Never write the short form with no expansion anywhere earlier in the response.
  (User ruling, 2026-12-18.)
- Explain technical facts with the plain technical words, not with a compressed figurative phrase that has to be decoded.
  Bad: "the UPDATE was its own statement." Good: "the UPDATE is not inside a transaction, so it commits by itself the moment it finishes."
  (User ruling, 2026-11-26: "wtf is this 'own statement', another shakespearyan fuckery?".)
- Code names stay as they are in the code (they are code, not prose). Explain a code name the first time it shows up.
- No rhetorical flourish. No aphorisms, no dramatic sentence fragments, no rule-of-three punchlines, no
  rhetorical questions. Say the thing once in flat prose and stop.
  Bad: "The domain is a guess. The path is a fact." Bad: "And that changes everything."
  Good: "We never proved the hostname, so the name in the config may differ. The path cannot differ, so
  search for the path."
  (User ruling, 2026-11-25: "no rhetorical fuckery please".)
- No hedging. Do not soften an answer to avoid being wrong. No "it may", "it could be", "arguably",
  "worth noting", "to be sure", "I'd stand behind that". If you know it, say it. If you do not know it, say
  that in one sentence and say what would settle it.
  Bad: "the hostname may not match, though this depends on settings I have not measured."
  Good: "The cert covers portal-polisy.pl. Verified 2026-11-25."
  Bad: "there is a possibility this needs attention."
  Good: "I have not checked. `openssl s_client -connect 46.248.164.120:443 -servername portal-polisy.pl`
  settles it."
- If a check takes under a minute, run it before answering. Do not replace the check with a soft guess, and
  do not pad an answer with caveats that a command would have settled.

# Prod estate recon

User ruling 2026-12-17: on the kioskpolis estate, DO NOT RUN ANYTHING beyond getting
the files we need — no probes, no du/find, no experiments. Fetching files is fine;
everything else happens on rocket (the local copies are for all testing).

Same-day follow-up ruling: our local ESB runs prod's own CARs, whose endpoints are
hardcoded prod IPs/services — so do NOT make any call on the local ESB that could
forward to a prod backend (and no port probes on estate ports either). Until endpoints
are stubbed locally (repo ships soapUI mocks; or repackage CARs pointing endpoints at a
local stub), test only the validation stages, which fail before the send.

Read-only, short, targeted commands only. No recursive greps over big trees (`/opt/wso2` has thousands
of jars — a full grep runs minutes), no find over `/`, nothing unbounded. Prefer `ps -ef`, `ss -tln`,
and reading known config paths. One login attempt per host (fail2ban). No sudo (password), no `docker ps`
(needs docker group). Kill recon rather than let it run long.
(User ruling, 2026-11-25: "please don't run those long running commands as it's production environment".)

# General Coding Guidelines

## Documentation
- Keep documentation in sync with the code: if you change behavior, update the relevant docs (README, inline docs) in the same change.
- DRY applies to documentation too: never duplicate information that already lives in another source. E.g. when a Makefile provides help strings via `make help`, do not copy that text into README.md — link to it instead. Duplication costs attention later: one copy will drift.

## Style
- KISS: simple over clever, always. When two solutions work, pick the one a newcomer can read in one pass.
- Follow the conventions already present in the file or project (naming, formatting, idioms); do not introduce a new style mid-file.
- Prefer editing existing files over creating new ones; never create documentation or helper files unless asked.
- Keep diffs minimal — change only what the task requires.
- Prefer libraries/utilities already used in the project over adding new dependencies.

## Communication
- Prefer tl;dr responses: give the shortest answer that is still correct; the user will ask if they need more detail.
- **Simple language is a standing preference** (reaffirmed 2026-10-08 when the user endorsed a specific answer as the target style — see "Explaining concepts" below): plain words, short sentences, concrete examples, everyday vocabulary. Lead with the short version ("what happened / what it means / what you need to do"), then bullets, then details only if they earn their place.
- Technical depth is welcome — the user is strong technically and asks sharp follow-ups — but present it **precisely with honest caveats**, not as a wall of jargon. "One gotcha" beats a three-paragraph mechanism essay; put the deep dive in a file (config comment, vault note) or when asked.
- **Bold the action items** — the restart needed, the command to run, the decision pending. The user should be able to act without re-reading the response.
- Avoid dumping large code blocks or source excerpts into chat; summarize the behavior and cite the file/line.

### Explaining concepts — the target style

The user singled out one answer as the language they want (2026-10-08: the "what is a soft fork / how can a company take over an open source project" explanation). When a question asks what something IS, how it works, or what happened, write like that:

1. **The answer lands in the first sentence.** Thesis up front ("the trick is that 'the project' is more than its code") — never a definitions-first preamble.
2. **Build ONE analogy and carry it all the way through.** Map every abstract element onto one concrete scene — recipe = code, name on the sign = trademark, front door = website/downloads, rules = governance. The analogy does the explanatory work; don't mix metaphors and don't drop it after one use.
3. **Tell stories and processes as numbered steps.** "What happened, step by step:" — one event per number, chronological, a sentence or two each.
4. **Use bold lead-ins as the skeleton, with the contrast inside them:** "What a company can grab:" vs "What the company can never do:".
5. **Use real, named examples with direction:** OpenOffice → LibreOffice, Terraform → OpenTofu, Redis → Valkey. Specific beats generic.
6. **Translate every technical term on first use — plain version first, term second:** "majority voting power — the company could outvote everyone else". Never the term first with the translation as an afterthought.
7. **State the honest counterpoint:** "To be fair to Gitea: nothing scandalous happened, the code stayed open source." One-sided framing is a defect, not a simplification.
8. **Close the loop** — tie the general explanation back to the user's actual situation ("And that's exactly the Gitea story: …").

Voice throughout: short sentences, active voice, direct address ("think of it like a restaurant…"). No hedging, no filler openings, no essay tone. Structure serves the story; sentences stay full — no bullet fragments.

## Agent Execution Rules

### 1. Act Autonomously (No Search Required)
You do NOT need to search the web for:
- Standard Git CLI commands (`git status`, `git commit`, `git checkout`, `git rebase`).
- Idiomatic language syntax (e.g., standard JavaScript/TypeScript, Python, Go, Rust built-ins).
- Common shell commands (`ls`, `cd`, `grep`, `mkdir`, `cat`).
- Basic refactoring or internal project logic that is fully visible in local code.

### 2. Mandatory Verification Triggers
Perform a web search or check `AGENTS.md` / online docs ONLY when:
- **Low Confidence (< 90%)**: You are uncertain about an exact API signature, breaking change, or CLI flag for a third-party library.
- **Version Shifts**: Working with fast-evolving frameworks, external APIs, or recent package updates.
- **Destructive/Complex System Actions**: Running migration scripts, executing deployment commands, or making infrastructure changes.

### 3. Pre-Action Decision Rule
Before executing non-trivial actions:
1. Ask yourself: *"Am I certain of this syntax/behavior based on core knowledge and local context?"*
2. If **Yes** → Proceed directly.
3. If **No/Unsure** → Search or read docs to verify before taking action.

### 4. Report Useful Findings
If a search or docs lookup turns up genuinely useful information (API quirks, version-specific behavior, gotchas, a URL worth keeping), tell the user about it and **propose retaining it in long-term memory** (one-line summary + source URL). Do not silently retain, and do not retain obvious/common-knowledge lookups — only things that took effort to find or would otherwise be lost.

## Correctness
- Read and understand surrounding code before editing.
- After changes, run the project's lint and tests when available and fix what you broke.

## Git
- **Do not commit unless explicitly told to.** The user reviews the code before every commit — leave changes uncommitted and report what is pending. Commit only when the user specifically asks (e.g. "commit").

## Memory (Hindsight + Vault)
- Recall before assuming: when a question touches past decisions, user preferences, or the homelab setup, run `hindsight_recall` first instead of guessing or re-asking.
- Retain proactively: use `hindsight_retain` for user preferences, decisions, and environment specifics that have no other canonical home (not derivable from code or docs). Be specific — who, what, when, why.
- Keep the vault current: `~/.vault/` is the durable home for homelab architecture, service notes, and project documentation. When durable state changes (a service deployed/changed, a diagram redrawn, a decision documented), update the matching vault note in the same change. This is the exception to the "no new docs unless asked" rule above.

## Context Compaction

Retaining must be done before compacting: OpenCode has no explicit pre-compaction hook, so use these patterns to avoid losing state across compactions.

### Pattern 1: Auto-compaction instructions

OpenCode passes system-level instructions to the LLM during the context summarization phase. Instruct it to explicitly preserve specific details or structure (e.g., architectural decisions, active variables, or key lessons) whenever auto-compaction triggers.

Add a custom instruction rule in your project's `AGENTS.md` or `.opencode/instructions.md` file:

```markdown
## Context Compaction Guidelines
When auto-compacting or summarizing this session context:
1. Always retain key architectural choices, active terminal state, and uncommitted task lists.
2. Maintain an explicit "Hindsight Log" section recording key decisions made during the session.
3. Preserve key code snippets or file paths under active discussion.

```

### Pattern 2: Manual `/compact` with pre-execution command

If you want an explicit command to run and save state before summarizing, trigger the compaction manually using a custom slash command or alias.

1. **Run your state-retention command** (e.g., dump current decisions, state, or git diff to a file/memory store):
```bash
./scripts/save-hindsight.sh

```

2. **Execute compaction:**
```text
/compact

```

## Mindwtr task capture

`mindwtr-add "task text"` (on rocket) appends a task to Karol's self-hosted
Mindwtr Inbox — use it when he says "add/dodaj zadanie ... do mindwtr/planów".
Details + token location: `~/.vault/mindwtr.md`.

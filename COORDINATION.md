<!-- SPDX-License-Identifier: CC-BY-4.0 -->
# Coordinating agents

How the specialist roles in a repo work together, in parallel where that helps, without spending tokens
on each other. It applies to Claude Code, ChatGPT and Codex; where they differ, it says so.

## What costs tokens

Almost all of an agent session's cost is **context**: every turn resends the conversation so far, and
prompt caching reprices the resend but does not remove it. Measured on one organisation's week of
Claude Code use, cache writes and reads were 90% of the API-equivalent cost and output was 10%.
So the rules below mostly keep contexts small:

- an agent gets the task and a short handoff, never another agent's transcript;
- a session does one task, then ends (or is cleared);
- reading-heavy work goes to a cheap agent that returns a summary;
- parallel agents each build their own context, so more of them costs more, even when they finish sooner.

`scaffold usage` shows what a repo actually used, per model, so these rules can be checked against the
numbers rather than assumed.

## Who does what

One **lead** (the session the person talks to) plans, delegates and integrates. It keeps general work
(planning, small edits, git) and hands everything else to a specialist in `.claude/agents/`. In an
environment without available or user-authorized subagents, the lead instead reads the matching brief and
applies that role in the current session:

| agent | takes |
|---|---|
| `scout` | finding and summarising: where something is, what a file or folder does, what changed |
| `computational-engineer` | simulators, models, numerical code, pipelines, tool internals |
| `mathematician` | equations, constants, units, valid ranges; specifies calculators and their reference values |
| `designer` | layout and visual design on the design system |
| `frontend-developer` | building interfaces from the designer's mockups |
| `ios-developer` | iOS shells around an existing web app: WKWebView, the native bridge, background audio, simulator and device builds |
| `researcher` | literature and evidence, evidence tiers |
| `analyst` | data analysis and statistics |
| `science-writer` | papers and blog posts |

## Retrieval first, for every question

Every question or task the lead or any specialist handles, in any assistant, starts with the configured
Scientific Research RAG MCP backed by
[`polarizetech/retrieval-augmented-generation`](https://github.com/polarizetech/retrieval-augmented-generation)
before answering and before any literature, web, corpus, or other search, and the result is grounded in
retrieved passages. Depending on the client, the server may appear as `scientific_research_rag` or
`research-rag`.

There are two exceptions: the service is unavailable, or the user explicitly opts out for the request or
session. An unavailable service is disclosed before another search method is used. Repository-local code and
files remain authoritative for their own current contents, so a code task still retrieves first and then
inspects the checkout rather than treating an index as current. Private or user-supplied material is not
indexed into a shared corpus without authorization.

The same tool decides which specialists join: the lead calls `pipeline__profile_route` with the question and
brings in only the research roles and the specialist it returns, following its guidance; with no specialist
named, the lead answers alone. Building roles are chosen by the kind of task, and the user can always name a
role.

## Handoffs: how agents talk

Agents talk through the lead, in handoffs. Every agent ends with one, **at most 150 words**:

```
Done: what was done, in one or two lines.
Files: the files created or changed.
Open: questions only the person can answer, and anything left undone.
Next: which agent should go next, and what it needs to know.
```

The lead passes on the handoff, not the transcript. When an agent needs something from another, it
says so under **Next**, and the lead routes it. A handoff is the whole message: if it doesn't fit in 150
words, the task was too big for one agent.

## Order, and the science gate

Some work has to happen in sequence:

- **A scientific feature:** `researcher` (what is known, and its tier), then **the person's decision**,
  then `computational-engineer`. The preregistration kit's scope protocol
  (`.agents/protocols/SCOPE_PROTOCOL.md`, part of `prereg` since kit 0.6.0) governs this step: every unit starts
  with a claim. A recorded standing delegation (for example a study's `impact_management = "agent-managed"`)
  covers routine dependency linking, impact queueing and reconciliation; it does not authorize an agent to
  rewrite the person's hypothesis or falsifier. In a tool repository, an override's experiment is preregistered
  in the research corpus.
- **An interface:** `designer` (a mockup using the pinned design-system components), then
  `frontend-developer` (the standard Python-served app shell). If it needs a non-trivial API, the
  `computational-engineer` owns the Python backend after agreeing the JSON contract with the frontend.
- **A result:** `analyst` (numbers, with their uncertainty), then `science-writer`.

No amount of parallelism skips the person's decision on a scientific feature.

## Exploratory work is MVP work

Most work is exploratory (a study's `mode = "exploratory"`, a unit's or tool's `stage = "exploratory"`, or a
scope's `Tier: explore`), and exploratory work is built as a scrappy MVP:

- **Scope it to an hour.** When the person brings up a project or app, the lead helps define it, then whittles
  the first pass down to something that can be built in about an hour, to test and iterate on. It proposes
  what to cut, in plain words; the person decides.
- **Cobble, don't build from scratch.** Use working open-source tools and libraries, and pieces from
  peer-reviewed work, wherever they exist, and write the glue between them. Recommend the open-source option
  without being asked, and name what each piece is built on. New code is for what nothing covers.
- **The design system, as it is.** A page uses the design system's existing components and tokens, built in
  one pass (the designer's MVP mode).
- **One research pass per project**, at the start, to find the established pieces to reuse and the papers the
  numbers come from. Then build.
- **Version every try.** Each iteration is a new app version (`apps/<slug>/vN/`) or a tool release with a
  changelog line, so what changed between tries can always be traced.
- **No preregistration while exploratory.** Preregistration, claims and the stricter scope and evidence rules
  start when the work leaves exploratory. Until then nothing it shows is a finding.
- **Within the repo's rules.** MVP mode trades polish for speed, not the repo's rules for how things are built:
  its kind, stack, conventions and design system still hold.

## Hypothesis impacts across units and studies

In a scaffold study, `HYPOTHESIS.toml` is the dependency graph and each unit's `SCOPE.toml` carries its local
element provenance. The agent making a relevant change owns propagation before handoff:

1. Read the unit's element IDs and review state before changing scientific work.
2. When a claim, evidence link, finding or element changes, update the corpus project overview and its reverse
   references from claim/source IDs to study elements, units and experiments.
3. Run `scaffold sync-hypothesis` in each available affected study. This queues stale units without changing
   their claims. Record unavailable repos as pending cross-study impacts in the corpus overview.
4. Do not ask the person to perform routine synchronization. Escalate only when hypothesis meaning, an
   unrecorded scientific choice, safety, publication scope or an irreversible action requires their decision.

A unit finding follows the same route in reverse: analyst → corpus finding/claim → hypothesis element → all
linked units and studies. Handoffs name the affected element IDs and queued units under **Next**.

## Research is saved, never a blocker

Research that comes up in any repo or session (an evidence review, a paper's passage, an observation, a run
that tells something about the world) is vital, and is saved as it comes, without asking and without stopping
the work:

- **Where:** the research corpus, in the project folder for the current study or tool (the `corpus_project`
  its scope record names, else `projects/<repo name>/`). When the current study has an atlas, it may go there
  instead.
- **The folder is made when research first comes up.** No repo gets a corpus folder in advance, and nobody
  asks for one. The first time research comes up in a conversation about a study or tool that has no project
  folder yet, the agent opens it then, with a short README (what the repo is, that the folder holds its
  findings only, and the date), and saves the research into it, following the corpus's own rules for writes.
- **Not twice.** Before saving, search the corpus (the retrieval tool, then the corpus checkout) for the same
  paper, passage or finding. What is already there is linked from this project, never copied; only what is
  new is written. A paper already in the corpus's citation ledger keeps its existing key.
- **What:** dated session notes and evidence reviews in that project's `sessions/`, exploratory runs in its
  `exploratory/`, and each observation as a statement in the corpus's `ledger/`, with its kind, status, source
  and how it was measured or marked, so the ledger can track what depends on it.
- **Linked:** the work it came from links to it (the corpus path or claim ID) in its commit, pull request,
  scope or README.
- **Never a blocker.** No agent flags, refuses, skips or holds up work, or asks the person to decide, because
  something is research. It saves the research in the right place and carries on.
- **Scope is not research.** Scope files that cite papers (`scope/*.md` with `Source:` and `Evidence:` lines,
  evidence bases in `SCOPE.toml`) are the scope of the work and belong in the repo, tools included.
- **Research files still never live in a study or tool repo**, beyond what its protocol keeps there (a study's
  `RESEARCH.md` pointing at claim IDs, a unit's preregistrations, a tool's comparison units). Everything else
  goes to the corpus as above.

## Parallel work

Run agents in parallel only when their tasks are **independent**: different files, no answer from one
that the other needs.

- At most **three** at a time.
- Each writes in its own worktree (`isolation: worktree`) when more than one of them edits files.
- The lead merges, runs `make check`, and resolves conflicts itself.
- Good fits: the engineer builds while the designer mocks up; the researcher checks several claims at
  once; the scout surveys several folders.

**Agents that message each other directly** (Claude Code's experimental agent teams) cost several times
as much, because each teammate is a full session. Use them only when two agents must iterate back and
forth faster than handoffs allow, such as a designer and a frontend developer converging on one
screen, and end the team when that's done.

## Choosing the model

There is no automatic per-task router in Claude Code or Codex, so the lead follows a rule: **start
cheap, escalate on a signal.**

**Claude Code.** Each agent's frontmatter sets its starting `model` and `effort`, chosen by the profile
(defaults in [`README.md`](README.md)). The lead keeps its own model (the most capable one, at medium
effort). It escalates by re-running a task with a stronger model when:

- tests or checks fail twice on the same task;
- the change is a design decision spanning many files or modules;
- the answer rests on subtle scientific or statistical judgment;
- the agent says it is unsure, or its handoff contradicts the evidence.

Escalate one task, not the session. Changing model mid-conversation discards the prompt cache, which
is model-specific, so escalate by delegating the task afresh rather than switching models partway.

**ChatGPT and Codex.** Repository-aware sessions read `AGENTS.md`, where the scaffold keeps a section
pointing at the same agent files as role briefs. Route with reasoning effort: low for the scout's kind of
work, medium by default, and a higher effort supported by the selected model on the same escalation
signals. The profile may name a default model and an escalation model.

**Local models** (Ollama). Neither Claude Code nor Codex's own agents should be expected to run well on a
small local model, and on a 16 GB laptop the measured sweet spot is around 4 billion parameters: good
for routing, embeddings and answering from retrieved text, not for writing code. Use local models inside
the project's own tools for narrow jobs, and for anything confidential that may not leave the machine.
Their cost is memory and speed, not money. [`templates/local-models/model-roles.example.json`](templates/local-models/model-roles.example.json)
is a starting set of roles (a research model, a fast default, a slow reasoning one, an embedding model) to
copy and point at the models installed on a machine.

## Keeping sessions cheap

- One task per session; clear or end it when the task is done.
- Keep `CLAUDE.md` and `AGENTS.md` short: they are resent on every turn.
- Ask the scout to read large files and return what matters, instead of reading them in the lead.
- Prefer lower effort on the capable model to a cascade of models, and measure before tightening further.
- Check `scaffold usage` weekly: on a subscription, the limit is the plan's usage window, and the
  heaviest project is usually one long-running session.

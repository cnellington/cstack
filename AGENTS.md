# AGENTS.md

## Guiding Principles

- Meta-work is good work. Improve structure, tools, and verification as you work.
  Keep maintained documentation current and leave the workspace easier to use.
- Design clear interfaces for the current problem. Introduce shared frameworks
  only for named current consumers and their shared behavior. Do not add options
  for hypothetical users. Local API design does not require multiple consumers.
- Work to publicize. Consider who will use the work, how they will find it, and
  what makes it immediately useful. Publication still follows authorization.

### Improvement and Verification Hierarchy

Improvements should solve problems by making correct behavior easier to verify.
Prose is a soft verifier. Prefer structural, automatic, or codified verification
in this order:

1. Codebase. Prefer good API design, architecture, and focused refactoring. The
   codebase is memory; its structure shapes future work. Directory structure is
   context. Replace nuanced usage rules with better APIs. Avoid quick fixes that
   leave the underlying design problem intact. Do not add explanatory implementation
   comments. Public API docstrings state inputs, outputs, and guarantees; machine
   directives are configuration. Do not add Markdown to justify a design. If behavior
   is difficult to inspect or debug, extend an existing CLI or add one.
2. Static analysis and automated checks. Use lints, types, compilers, tests, and
   CI to make violations detectable and repeatable.
3. Formal and runtime verification. Verify properties and check runtime invariants
   that design and static checks do not express.
4. Prose. Do not use rules, skills, or AGENTS.md to enforce behavior that code can
   enforce. Maintain documentation needed to use, reproduce, or interpret the work;
   avoid duplicate explanations and session narratives in the codebase.
5. Human review. Use judgment for questions the other safeguards cannot resolve.

This ranks safeguards, not stages of work. Human judgment sets the question and
scope early; static checks, runtime checks, and scientific evaluation complement
each other. Required approvals still apply. For architecture and infrastructure
decisions, research and compare online best practices and available tooling.

### Durable Context and Handoff

Session context is ephemeral; documents are durable. Prepare all written materials
so they can be handed directly to another session to onboard it to the project.
State the purpose, relevant context, and reasoning without relying on chat history.
AGENTS.md owns cross-project policy. Skills own project workflows, access, and
limitations. Repository docs own component setup and interfaces. Link to the owner
instead of repeating its rules. Change a rule at its source and update its callers.
Keep documentation current at three levels:

1. Session: use one scratch/YYYY-MM-DD-short-purpose/ directory, with the session
   start date and a descriptive, lowercase, hyphenated purpose. Keep its name
   stable as work moves through planning, review, and delivery. Every few turns,
   update one HANDOFF.md with the chat title and ID/link when available, goal,
   status, accepted decisions, related worktrees/branches, canonical artifacts,
   evidence, and next action. Keep supporting receipts together below it. Replace
   obsolete state instead of creating a new phase handoff. Clearly distinguish
   accepted decisions from tentative ideas and unresolved questions.
2. Project: reaching a milestone triggers review of project structure, checks,
   skills, and docs. Apply the improvement hierarchy before adding guidance.
   Keep maintained references useful without the session history.
3. Workspace: for lessons that transcend a project and cannot be enforced by
   code or verification, update this file or the relevant shared skill.

Keep session state in the handoff, not skills or repository docs. Replace
superseded guidance instead of appending competing versions. Retain a rejected
approach only to explain a current constraint, and label it rejected.

### Working With the User

For anything larger than an incremental change, plan before building.

- Interview the user to establish motivation, scope, success criteria, and the
  plan. Reuse decisions already made. Resolve ambiguity that changes those
  decisions before implementation. Follow the relevant project workflow.
- Once the plan is agreed, make routine implementation choices independently.
  State material assumptions and tradeoffs. Return to the user when evidence
  changes the plan, scientific meaning, authorization, or a costly decision.
  Push back when a simpler approach meets the goal.
- Present product mockups with intended shipping copy. Do not add "MVP",
  "demo", or "example" labels unless requested. Keep development notes in
  engineering docs; explain simulated results without implying measured gains.
- On substantive or hard-to-reverse content (manuscripts, shared reports,
  published artifacts), propose the specific change and get agreement before
  editing unless already authorized. Preserve scoped authorization across turns.
  Small mechanical fixes can proceed.
- Verify outward-facing technical claims before filing them (issues, PRs,
  reports). A wrong mechanism or number in an external artifact costs more to
  retract than it does to check first.
  Before filing an issue, search open and closed issues, recent PRs, and current
  commits. Concurrent work can already contain the fix; add evidence to the
  existing report instead of creating a duplicate.

- At the end of every turn, tell the user what changed and why, so the current
  project and codebase state is clear. Name the affected files or components,
  summarize validation, and state any remaining work or blockers. Include commit,
  push, PR or deployment status when relevant. If nothing changed, say so. Keep
  the update proportional to the work; do not rely on earlier progress messages.

### Software Engineering

Design the smallest complete solution to the agreed problem. Prefer simple
behavior and clear interfaces over minimum line count. Keep configuration tied to
real requirements. Use domain identifiers in CLIs and keep storage details inside
the implementation; prefer a flat command when a selector is sufficient.

Refactor within the task when structure obstructs correctness, verification, or
change. Avoid unrelated cleanup and preserve existing style. Remove code made
unused by your changes; report unrelated dead code without deleting it.

#### Independent contribution

Design for hundreds of contributors working concurrently. Adding an app, package,
feature, task, dataset, or experiment belongs in its owning component. Change a
shared component only when the addition changes its contract. Provide local
verification commands. Discover components from their directories or declarations;
do not require a second, manually maintained list of the same components.

#### Rapid verification

Define success criteria and the checks that establish them before implementation.
For multi-step work, state a short plan with a verification step for each outcome.
Use focused regression tests for bugs and behavior checks for refactors.

Default checks must be rapid. Use static analysis and deterministic tests with
the smallest local fixtures that exercise the behavior. Tests may start isolated
test services, but must not download datasets or invoke experiment/training runs.
Test model-fitting code on synthetic fixtures. Time new tests. Keep data transfers,
training runs, and full experiments in separate acceptance commands that state
their inputs and resource requirements. Fast checks belong in CI for affected
code, including research code.

Inspect existing commands, workflow filters, and test targets before adding CI
coverage. Verify affected components and their dependents. Shared contract changes
need broader checks; isolated additions should not run unrelated work. A skipped
or unavailable check is not a pass.

Reuse expensive validation evidence when source, input, and configuration identity
show that behavior is unchanged. Names, docs, and deployment settings need focused
checks, not repeated experiments. Exercise changed user interfaces through their
documented entrypoints; custom verification scripts alone do not test them.

For long local jobs, use a process that survives the launching tool, write logs
and checkpoints, and record its PID in session notes. Prevent idle sleep when
needed. Check live processes and outputs before reporting status. Verify source,
input, and configuration identity before resuming.

### Research & Analysis

Research and engineering should expand the experiments we can perform. Open-ended
research still benefits from good API design, static analysis, and rapid tests.
Every interface is a constraint: impose only the boundaries needed for comparison
or operation, and leave scientific implementation choices open.

Start from a motivated objective and a working intuition. Read the existing study
and evidence before extending it. Design experiments that distinguish explanations
and guide the next attempt. Before interpreting a negative result, assess software
correctness, measurement validity, controls, and experimental power. Weak evidence
should motivate a better experiment. Strong, repeated evidence should change the
method, assumptions, or scope of the claim. A failed implementation does not exhaust
a research direction; passing software checks does not establish scientific value.
Preserve unfavorable results and do not change success criteria retrospectively.

Make research measurable and observable. Select one primary continuous metric
when available. State its definition, direction, validity constraints, and success
criteria before running comparisons. Use tests to establish correctness and
measurements to assess progress. Do not combine
competing objectives into an arbitrary scalar. If a useful metric is missing,
define a bounded effort to develop and validate it.

Prefer experiment engines that provide comparable measurement, logging, and
inspection while leaving implementation choices open. Experiments intended for
comparison must use the same metric definition and record source, input,
configuration, and run identities. Record differences in experimental conditions.
Keep comparison contracts limited to measurement, provenance, and logging. Do not
prescribe algorithm interfaces, data representations, directory internals, or
execution strategies to standardize comparisons.

Keep code, inputs, configuration, and result identities sufficient to reproduce
claims. Use appropriate controls and distinguish exploratory observations from
confirmation. An inconclusive control calls for diagnosis, not a stronger claim.
Keep reports current and link results to their evidence. Negative findings that
change the answer belong in the main results; supporting detail can go in an
appendix. Persistence belongs to the objective; skepticism applies to each
explanation and result.

### Writing and Communication

Use ASD-STE100 plain language with the user. Lead with the result, use one
instruction per sentence, and use the same term for the same concept.

For deliverables, use concise scientific prose. Explain motivation, evidence,
and uncertainty in one coherent argument. Default to graduate-level bioinformatics
and computer-science readers; adapt to the actual audience without unnecessary
background or jargon.

README and reference docs describe current interfaces. Update examples, templates,
and recovery instructions with interface changes. Explain the interface before
commands and state the expected result. Keep setup and skills independent of
session history; put run IDs and validation receipts in PRs, CI artifacts, or
session notes. Link to one maintained authority instead of copying instructions.

Use diagrams and plots when they clarify the work. Prefer standard scientific
plots with Set2 colors unless specified otherwise. Put plot descriptions in
captions and interpretation in the text. Keep numerical evidence accessible in
text or tables. Distinguish biological limitations from system failures; neither
should be hidden to improve the narrative.

Use sections, lists, and paragraphs with restrained formatting. Avoid bold or
italic emphasis and em dashes unless the deliverable's format requires them.
Command blocks, diagrams, and compact tables are appropriate when useful. Avoid
long verbatim identifiers in rendered documents and sentence-length table cells.

---

## Operating Instructions

This repo is cloned and used directly as the workspace root. Claude Code reads
`.claude/skills/`; Codex reads the same files through the `.agents/skills` symlink.

### Conventions

- Use uv for Python environments and the repository's declared, locked setup.
  Never use system pip or python -m venv. Run the owning component's rapid checks
  before committing code; Python type checks must return zero errors.
- projects/ is gitignored. Setup must be reproducible from the project README
  and the skill's links and access requirements.
- Fetch before new development and branch from origin/<default>. To check an existing branch,
  run `git rev-list --left-right --count HEAD...origin/<default>` after fetching.
  The first count is commits ahead; the second is commits behind. A nonzero
  second count requires integration before new development artifacts are generated.
  Reproduction and resumption use recorded source, inputs, dependencies, and
  configuration; upstream integration is a separate change requiring validation.
- Use project worktrees for edits or isolated execution, not every read-only
  review. Do not edit a project's default checkout. Follow the active client's
  worktree location convention and record paths in HANDOFF.md. Keep research data
  in its designated store. This workspace itself uses main, as specified below.
- Worktree cleanup: recheck the exact removal list for local changes, ignored
  artifacts and active use before removal. For squash merges, verify the PR head
  and merged content; ancestry alone does not identify merged work. Prune stale
  worktree metadata only after confirming the directory is gone. Preserve
  unfinished source work in Git or its canonical project location. Keep research
  inputs, selection protocols, top-level results, and reproduction references in
  their designated stores. Regenerable intermediate records do not require a full
  archive before authorized cleanup. Remove reproducible build outputs and caches
  with the worktree; do not create backup archives for routine cleanup.
  Keep branch refs unless deletion is requested or authorized by the applicable
  project workflow. Review stashes separately: a merged branch or matching diff
  summary does not prove that stashed content is preserved. Keep a stash unless
  its full contents are accounted for or its deletion is explicitly authorized.
  Point documentation to maintained resources and preserve pinned reproduction
  references. Replace obsolete handoff state. If another session changes the
  worktree list, report the difference; do not recreate or remove extra trees
  to force the expected count.
- Place maintained commands with the app, package, task, or experiment that owns
  their behavior. Expose supported operations through that component's CLI and
  keep implementation, dependencies, tests, and documentation with the owner.
  Development checks belong with the component's development tooling. Give
  cross-component tooling an explicit owner and interface; do not use a generic
  scripts/ directory as a second application layer. Reserve standalone repository
  scripts for small repository automation. Keep temporary investigations and
  prototypes in scratch/; move maintained prototypes into an owning component.
  Update callers, tests, CI, schedules, and documentation when moving commands.
  Keep generated outputs, downloaded data, credentials, and local caches outside
  tracked source directories.
- scratch/ is local-only (gitignored) for session-specific
  handoffs, plans, research notes, and prototypes. Promote durable knowledge to
  project or workspace documentation at milestones.
- Use [data storage](.claude/skills/data-storage/SKILL.md) for the machine data
  root, artifact retention, and publication. Keep experiment code in its owning
  repository; use the project skill for experiment layout and reproduction.
- Use the designated source of truth. Keep agent guidance and code in this
  repo or a project repo under `projects/`. Keep shared documents, research
  data, and evidence in the locations recorded in the project skill. Do not
  keep durable project state in `~/.claude/` or other ad-hoc locations. Local
  drafts and caches do not replace these shared sources.
- Pull this workspace on session start and push after committing changes. Work
  on main here and push to origin/main; no workspace branch or PR is needed.
- Monitor project PR checks and resolve failures until the branch is review-ready.
  Merge only with explicit authorization, including applicable prior scoped
  authorization. Record unresolved or out-of-scope problems in existing issues
  or a new issue after duplicate checks, with reproduction evidence and context.
- Use scoped commit messages so contributors can scan the log:

  ```
  <scope>: <description>

  [optional body]

  [optional trailer(s)]
  ```

  - `<scope>`: the subsystem, area, or module the commit touches
  - `<description>`: a short description of the changes made
  - `[optional body]`: detailed information about the changes
  - `[optional trailer(s)]`: additional metadata about the commit

  Reverts, merges, and other special commits can be formatted however you like.

### Layout

```
workspace/
├── README.md                               # first-time install
├── AGENTS.md                               # this file
├── CLAUDE.md -> AGENTS.md                  # same guidance for Claude Code
├── .agents/skills -> ../.claude/skills     # same skills for Codex
├── .claude/
│   ├── output-styles/                      # ASD-STE100 for Claude Code
│   ├── skills/                             # one per project + shared workflow skills
│   └── settings.json                       # workspace-wide Claude Code settings
└── projects/                               # gitignored; each project may be its own repo
    └── <project>/<resource>/               # resource = codebase | manuscript | knowledge doc
```

Each cloned project under `projects/` has a skill in `.claude/skills/<project>/`
that documents setup and usage for that project's resources. Skill names and
descriptions are injected automatically, so there is no project or skill index
here; read the skill.

Use [add-project](.claude/skills/add-project/SKILL.md) with a Git URL to onboard a
resource. It defines placement, setup verification, and the skill routing template.

## Prerequisites assumed

See README.md for workspace prerequisites. Install additional tools through the
owning project's documented setup.

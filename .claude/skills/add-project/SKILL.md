---
name: add-project
description: Onboard a new codebase, manuscript, or knowledge doc into projects/. Decide placement, clone, build it, and write a project skill capturing setup, usage, and gotchas. Use when given a git URL for a new project that should live under projects/.
user-invocable: true
disable-model-invocation: false
---

# Add a project

Onboard a Git repository under projects/<project>/<resource>. The project is the
shared topic; the resource is the repository. A single-resource project repeats
its name. Code and its manuscript share a project skill.

## Workflow

1. Inspect projects/ and .claude/skills/ for the owning topic. State the placement.
   Ask if the choice changes project ownership or scope; otherwise proceed.
2. Clone the repository. Use --recurse-submodules when it declares submodules.
3. Read README.md, dependency manifests, lockfiles, .python-version, .gitmodules,
   and .env.example before running setup. Follow the declared setup; use
   uv sync --locked for a locked uv project. Apply the workspace's environment,
   worktree, and [verification rules](../../../AGENTS.md#rapid-verification).
4. Run the documented rapid checks. Repair setup failures within scope. Use
   [data storage](../data-storage/SKILL.md) for artifacts and shared documents.
   Record the remote location and access requirements in the project skill.
5. Create or update .claude/skills/<project>/SKILL.md using the template below.
   Link to maintained setup commands rather than copying them. Use the
   [improvement hierarchy](../../../AGENTS.md#improvement-and-verification-hierarchy)
   before adding a workaround as prose.
6. Verify every resource path and link. The description must name the repository,
   tools, and tasks users will mention. Do not add a separate project index.

## Skill layout

One project has one discoverable skill. For multiple resources, keep the root
SKILL.md as a router with frontmatter, resource paths, and selection instructions.
Put resource details in <project>/<resource>/SKILL.md without frontmatter. The
router links each resource skill. Update AGENTS.md only for a cross-project rule.

```markdown
---
name: <project>
description: <Repository, tools, purpose, and when to use this skill.>
user-invocable: true
disable-model-invocation: false
---

# <Project name>

<Why the project exists.>

## Resources

- <Repository URL> → projects/<project>/<resource>
- <Related paper or dashboard>

## Setup

<Link to repository setup. Add only access, environment, and data requirements
not covered there.>

## Usage

<Link to CLI, script, notebook, or manuscript build entrypoints.>

## Limitations

<Remaining constraints that code and checks cannot resolve.>
```

Omit sections without content. Keep incident details in session notes.

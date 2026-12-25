# workspace

An opinionated workspace for software engineering and research with Claude Code
or Codex. The workspace holds shared agent guidance, settings, and skills.
Each project's code and history stay in its own repository under the ignored
`projects/` directory.

[AGENTS.md](AGENTS.md) is the shared workspace guidance. CLAUDE.md links to the
same file. Start there for the rules on project worktrees, rapid verification,
and reproducible research.

## Workflow

```mermaid
flowchart LR
    A[Repository URL] --> B[Add Project]
    B --> C[Local project and setup skill]
    C --> D[Work and verify]
    D --> E[Improve]
    E --> F[Code, checks, and guidance]
    F --> D
```

1. Add Project clones a repository, checks setup, and records what future
   sessions need in a project skill.
2. Work in the project and verify the result. Keep one session HANDOFF.md under
   scratch/YYYY-MM-DD-short-purpose/ with the goal, decisions, status, evidence,
   and next action.
3. Run [Improve](.claude/skills/improve/SKILL.md) when a session exposes a
   recurring problem. Fix the interface or add a check where possible. Keep
   setup and usage instructions with the component that owns them.

Workspace changes go to main. Project changes use fresh worktrees and follow
the owning repository's review rules. Do not merge pull requests without approval.

## First-time install

### 1. Prerequisites

The commands below use a macOS, Linux, or WSL shell. This repository uses relative
symbolic links; Windows users can clone and run the workspace inside WSL.

Install [Git](https://git-scm.com/downloads) and
[GitHub CLI](https://cli.github.com/). Install
[Node.js and npm](https://nodejs.org/en/download) if a project needs them.
Use uv for Python project environments:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Choose an agent

Install either Claude Code or Codex. You can use both with the same guidance and
skills. Open a new terminal after installation if the command is not found.

Claude Code, using the [official installer](https://code.claude.com/docs/en/setup):

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
```

Codex, using the [official installer](https://learn.chatgpt.com/docs/codex/cli):

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex --version
```

Each version command should print the installed version. On first launch,
follow your chosen agent's sign-in prompts using your own account.

### 3. Create and clone your workspace

Select Use this template on GitHub to create your own repository, for example
workspace. Choose private visibility if you will store private project context.

Replace YOUR-ACCOUNT and the repository name below with your own values:

```bash
git clone https://github.com/YOUR-ACCOUNT/workspace.git "$HOME/workspace"
cd "$HOME/workspace"
```

Configure your own Git name and email. This repository does not set an identity.
Review AGENTS.md before you start your chosen agent from the workspace root.

### 4. Set up your first project

Start Claude Code:

```bash
claude
```

Or start Codex:

```bash
codex
```

In Claude Code, enter:

```text
/add-project <git-url>
```

In Codex, enter:

```text
$add-project <git-url>
```

Replace `<git-url>` with a repository you want to work on.
[Add Project](.claude/skills/add-project/SKILL.md) decides placement under
`projects/<project>/<resource>/`, clones the repository, runs the documented
rapid checks, and writes a project skill.

The projects directory is gitignored. Each project is cloned and configured
separately via its skill. A later workspace clone restores the instructions;
use the project skills to restore the projects you need.

## Data storage

Use the [data-storage skill](.claude/skills/data-storage/SKILL.md) for large files
and non-code projects, including documents, presentations, and reports, as well
as datasets, checkpoints, and embeddings. Git holds code, configuration,
text-based project documentation, and small results.

The skill uses GCS by default. Remote storage can instead use Box, Dropbox,
Google Drive, iCloud storage, or another service that fits your project. Record
the chosen service, remote location, and access instructions in the project skill.
Configure your own GCP project and bucket only if you use the GCS workflow.

Invoke /data-storage in Claude Code or $data-storage in Codex. This skill does
not require a GCP account just to clone or use the workspace for code-only work.

### Local data mirror

Use one WORKSPACE_DATA_DIR for the machine. The default is `~/.workspace-data`.
Bucket names are its top-level directories. All projects and worktrees reuse it.
For GCS, copy the workspace example once, then source your local configuration
explicitly in each shell that runs data commands.

```sh
test -f .env || cp .env.example .env
source .env
mkdir -p "${WORKSPACE_DATA_DIR:?Set WORKSPACE_DATA_DIR in .env}"
```

This creates the local directory. Follow the
[GCS access and sync instructions](.claude/skills/data-storage/SKILL.md#gcs-access-and-sync)
to preview a transfer for one resource.

## Shared agent configuration

The `.agents/skills` link points to `.claude/skills` so Claude Code and Codex use
the same skills. Edit skills in the shared directory. Claude Code uses the
[ASD-STE100 output style](.claude/output-styles/asd-ste100.md). The guidance
also asks both clients to use that writing style.

Project skills hold setup, paths, and operating instructions. Invoke Improve with
`/improve` in Claude Code or `$improve` in Codex. Neither client selects it
implicitly.

## License

This template uses the [MIT license](LICENSE). Repositories you add keep their
own licenses.

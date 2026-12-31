<div align="center">

# KaxaNuk-APM

**Microsoft APM-compatible AI scaffolding packages (instructions, prompts and skills) for use in KaxaNuk systems.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
![APM](https://img.shields.io/badge/Microsoft-APM-0078d4)
![common package](https://img.shields.io/badge/common-v0.1.1-informational)
![Dev container](https://img.shields.io/badge/dev%20container-python%203.14-3776ab?logo=python&logoColor=white)

[What's inside](#whats-inside) · [Installing APM](#installing-apm) · [Adding the dependencies](#adding-the-apm-dependencies) · [Updating](#updating) · [Development](#development-of-this-repo)

</div>

---

## Overview

KaxaNuk-APM packages reusable AI-agent primitives so every KaxaNuk repository can pull the same coding standards, prompts and skills through [Microsoft APM](https://github.com/microsoft/apm) (Agent Package Manager) instead of copying them by hand.

To use it you must first install APM, and then add as an APM dependency the package or its individual contents.

```mermaid
flowchart LR
    A["KaxaNuk-APM<br/>common package"] -->|"apm install"| B["Your repo<br/>apm.yml"]
    B -->|"apm config set target &lt;env&gt;"| C["Agent setup<br/>(e.g. .claude/)"]
```

---

## What's inside

Each subfolder in this repo containing an `apm.yml` file is its own APM package. Today there is one: [`common`](common/) (`kaxanuk-apm-common`, v0.1.1, see its [CHANGELOG](common/CHANGELOG.md)).

| Type | Primitive | What it does |
|---|---|---|
| Instruction | [`filesystem-boundaries`](common/.apm/instructions/filesystem-boundaries.instructions.md) | Limits how agents search or read files outside the project directory |
| Instruction | [`python-pep8`](common/.apm/instructions/python-pep8.instructions.md) | PEP 8 coding standard for `**/*.py` |
| Instruction | [`python-bloom-code`](common/.apm/instructions/python-bloom-code.instructions.md) | "Bloom Code" style guide, a strict superset of PEP 8 for legibility, maintainability and verifiability |
| Instruction | [`python-test-writing`](common/.apm/instructions/python-test-writing.instructions.md) | Test-writing guidelines for `**/tests/**/*.py` (pytest or similar) |
| Prompt | [`initialize-apm`](common/.apm/prompts/initialize-apm.prompt.md) | Sets up APM in the current repository: installs `apm-cli` as a dev dependency, runs `apm init`, edits `.gitignore` |
| Skill | [`apm-usage`](common/.apm/skills/apm-usage/SKILL.md) | Guidance for any action involving APM and the project's AI dev dependencies |
| Skill | [`devcontainer-aware-command-execution`](common/.apm/skills/devcontainer-aware-command-execution/SKILL.md) | Detects whether the dev container is running and routes shell commands (including CLI scripts) through `docker exec` when it is |
| Skill | [`propagate-mcp-env-vars`](common/.apm/skills/propagate-mcp-env-vars/SKILL.md) | Fixes MCP 401/403 errors when `${VAR}` references in MCP server URLs aren't resolved by the agent; ships a helper script |

---

## Installing APM

You can use either the automated or the manual way to install APM.

### Automated installation

Give this prompt to your AI assistant:

```text
Please run the command that you can find in https://github.com/KaxaNuk/KaxaNuk-APM/common/.apm/prompts/initialize-apm.prompt.md
```

### Manual installation

In case you want to execute the steps manually:

1. Install APM in your dev environment. Preferably add `apm-cli` to your pyproject dev dependencies.
2. `apm init` the repo if it doesn't have an `apm.yml` file at the root.
3. Install the parts you want from APM.
4. Recommended: add the following lines to your `.gitignore` file to keep your local AI setup from polluting the repo:

    ```gitignore
    # AI - managed by APM
    .agents/
    .claude/
    apm_modules/
    .mcp.json
    apm.lock.yaml
    ```

---

## Adding the APM dependencies

> [!TIP]
> Before installing dependencies, configure your target agent system with `apm config set target <env>`. For example, if using Claude:
>
> ```bash
> apm config set target claude
> ```
>
> You can check the available targets in the [APM target catalogue](https://github.com/microsoft/apm/blob/main/docs/src/content/docs/concepts/primitives-and-targets.md#target-catalogue).

### Add a specific package

For example, to add the `common` package to your project:

```bash
apm install KaxaNuk/KaxaNuk-APM/common
```

### Pick and mix

If you just want specific AI primitives without installing the rest, add the relevant folder (for skills) or `.md` file (for instructions, prompts, etc.):

```bash
# Skills require the folder:
apm install KaxaNuk/KaxaNuk-APM/common/.apm/skills/devcontainer-aware-command-execution
# Self-contained primitives just need the .md file:
apm install KaxaNuk/KaxaNuk-APM/common/.apm/instructions/filesystem-boundaries.instructions.md
```

### Add an MCP server

Run the following command, replacing `%YOUR_MCP_SERVER_URL%` with the URL of the MCP server:

```bash
apm install --mcp %YOUR_MCP_SERVER_URL%
```

---

## Updating

Every change to the AI primitives in this repo increments the packages' versions. APM pins dependencies to the versions it downloaded during install.

To update all the APM dependencies to the latest versions, run:

```bash
apm install --update
```

---

## Development of this repo

A [dev container](.devcontainer/) (Python 3.14-slim, with APM preinstalled from `requirements-dev.txt`) is included. To work on the host instead:

Install the Python dev dependencies:

```bash
pip install -r requirements-dev.txt
```

Install the APM dev dependencies:

```bash
apm install --dev
```

### Project structure

```
├── common/                 # the kaxanuk-apm-common APM package
│   ├── apm.yml
│   ├── CHANGELOG.md
│   └── .apm/
│       ├── instructions/   # coding standards and agent guardrails
│       ├── prompts/        # initialize-apm
│       └── skills/         # apm-usage, devcontainer-aware-command-execution, propagate-mcp-env-vars
├── .devcontainer/          # Dockerfile, docker-compose.yml, devcontainer.json
└── requirements-dev.txt    # apm-cli
```

---

## License

Released under the [MIT License](LICENSE). © 2026 KaxaNuk.

<div align="center">

Maintained by **Alan Vazquez, CFA** · [@alanvaa06](https://github.com/alanvaa06) · `common` package authored by Rinku Kazeno

</div>

# Galaxy Skills

[Português (Brasil)](README.md)

Galaxy Skills is my personal repository of skills for development and automation agents. It brings together reusable instructions for recurring tasks and keeps workflows and practices in one place.

## Available skills

| Skill | Description |
| --- | --- |
| [release](skills/release/SKILL.md) | Automates versioning, tests, GitHub release publishing, and GitHub Actions monitoring. |

## Installation

Install this repository's skills using the [skills.sh](https://skills.sh/) CLI:

```sh
npx skills add pedroaba/galaxy-skills
```

To install only the `release` skill globally in Codex, across all projects:

```sh
npx skills add pedroaba/galaxy-skills --skill release --agent codex --global
```

Open a conversation for the target project and invoke `$release`, for example:

> $release Publish the next version of this project and monitor builds until completion.

Each directory in `skills/` contains a `SKILL.md` file and optional supporting references. The CLI automatically discovers available skills.

## Structure

```text
skills/
└── release/
    ├── SKILL.md
    └── references/
        └── orbita.md
```

The skill instructions are maintained in Brazilian Portuguese. This collection will evolve as new workflows are developed and tested.

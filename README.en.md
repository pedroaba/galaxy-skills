# Galaxy Skills

[Português (Brasil)](README.md)

Galaxy Skills is my personal repository of skills for development and automation agents. It brings together reusable instructions for recurring tasks and keeps workflows and practices in one place.

## Available skills

| Skill | Description |
| --- | --- |
| [release](skills/release/SKILL.md) | Automates versioning, tests, GitHub release publishing, and GitHub Actions monitoring. |

## Installation

To install the `release` skill in Codex:

```sh
git clone https://github.com/pedroaba/galaxy-skills.git
mkdir -p "$HOME/.codex/skills"
cp -R galaxy-skills/skills/release "$HOME/.codex/skills/"
```

Restart Codex if the skill does not appear. Open a conversation for the target project and invoke `$release`, for example:

> $release Publish the next version of this project and monitor builds until completion.

Each directory in `skills/` contains a `SKILL.md` file and optional supporting references. To install additional skills, copy their respective directories into `~/.codex/skills/`.

## Structure

```text
skills/
└── release/
    ├── SKILL.md
    └── references/
        └── orbita.md
```

The skill instructions are maintained in Brazilian Portuguese. This collection will evolve as new workflows are developed and tested.

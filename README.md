# Galaxy Skills

[English](README.en.md)

Galaxy Skills é meu repositório pessoal de skills para agentes de desenvolvimento e automação. Reúne instruções reutilizáveis que facilitam tarefas recorrentes, mantendo procedimentos e boas práticas em um único lugar.

## Skills disponíveis

| Skill | Descrição |
| --- | --- |
| [release](skills/release/SKILL.md) | Automatiza o versionamento, os testes, a publicação de releases no GitHub e o acompanhamento das GitHub Actions. |

## Instalação

Para instalar a skill `release` no Codex, execute:

```sh
git clone https://github.com/pedroaba/galaxy-skills.git
mkdir -p "$HOME/.codex/skills"
cp -R galaxy-skills/skills/release "$HOME/.codex/skills/"
```

Reinicie o Codex caso a skill ainda não apareça. Em uma conversa dentro do projeto desejado, invoque `$release` e informe o objetivo, por exemplo:

> $release Publique a próxima versão deste projeto e acompanhe os builds até a conclusão.

Cada diretório em `skills/` contém um arquivo `SKILL.md` e, quando necessário, referências complementares. Para instalar outras skills, copie o diretório correspondente para `~/.codex/skills/`.

## Estrutura

```text
skills/
└── release/
    ├── SKILL.md
    └── references/
        └── orbita.md
```

As instruções das skills são mantidas em português brasileiro. O repositório evolui conforme novos fluxos de trabalho são desenvolvidos e testados.

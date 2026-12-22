# Galaxy Skills

[English](README.en.md)

Galaxy Skills é meu repositório pessoal de skills para agentes de desenvolvimento e automação. Reúne instruções reutilizáveis que facilitam tarefas recorrentes, mantendo procedimentos e boas práticas em um único lugar.

## Skills disponíveis

| Skill | Descrição |
| --- | --- |
| [release](skills/release/SKILL.md) | Automatiza o versionamento, os testes, a publicação de releases no GitHub e o acompanhamento das GitHub Actions. |

## Instalação

Instale as skills deste repositório com o CLI do [skills.sh](https://skills.sh/):

```sh
npx skills add pedroaba/galaxy-skills
```

Para instalar apenas a skill `release` globalmente no Codex, em qualquer projeto:

```sh
npx skills add pedroaba/galaxy-skills --skill release --agent codex --global
```

Em uma conversa dentro do projeto desejado, invoque `$release` e informe o objetivo, por exemplo:

> $release Publique a próxima versão deste projeto e acompanhe os builds até a conclusão.

Cada diretório em `skills/` contém um arquivo `SKILL.md` e, quando necessário, referências complementares. O CLI detecta as skills disponíveis automaticamente.

## Estrutura

```text
skills/
└── release/
    ├── SKILL.md
    └── references/
        └── orbita.md
```

As instruções das skills são mantidas em português brasileiro. O repositório evolui conforme novos fluxos de trabalho são desenvolvidos e testados.

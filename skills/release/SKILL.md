---
name: release
description: Prepara, publica e verifica releases versionadas no GitHub, incluindo testes, commits, tags, notas de versão, monitoramento das GitHub Actions e recuperação automática de falhas.
---

# Publicação de releases

Execute o fluxo completo quando o usuário solicitar a publicação. Respeite as instruções do repositório e suas convenções. Quando o pedido for apenas um rascunho ou avaliação, mantenha o trabalho nesse escopo. Envie atualizações durante a execução.

## 1. Identificar a versão

- Examine as instruções do repositório, estado do Git, branch, remoto, últimas tags e releases, manifests, scripts de empacotamento e workflows. Identifique as mudanças desde a última versão.
- Use a versão solicitada ou determine a próxima versão semântica conforme as mudanças e convenções. Mantenha manifests, arquivos de lock, metadados e changelog existentes consistentes.
- Trabalhe na branch autorizada ou na branch de release estabelecida. Preserve alterações alheias ao lançamento e confirme o destino remoto.
- Prepare notas de release no idioma do usuário com mudanças entregues, plataformas suportadas, instalação, limitações conhecidas e verificações manuais pendentes.

## 2. Preparar, validar e enviar

- Execute formatação, compilação e testes relevantes localmente quando possível. Para plataformas indisponíveis, utilize runners apropriados do GitHub Actions.
- Garanta que os workflows executem testes, gerem artefatos distribuíveis e publiquem releases por tag quando essa for a convenção do projeto.
- Crie commits seguindo as convenções do repositório, envie para a branch remota autorizada e registre o SHA exato.
- Identifique cada execução do Actions pelo SHA, workflow e referência.

Comandos úteis:

```sh
gh run list --commit <sha> --limit 10
gh run view <run-id> --json status,conclusion,jobs,url
gh run watch <run-id> --exit-status --interval 15
gh run view <run-id> --log-failed
```

## 3. Monitorar e corrigir falhas

- Acompanhe as execuções até o estado final, com intervalos de 15 a 60 segundos. Informe transições relevantes e bloqueios.
- Se uma execução falhar, analise os logs da etapa, reproduza quando possível, corrija a causa dentro do escopo, rode as verificações relevantes, crie um commit, envie as mudanças e acompanhe a nova execução pelo SHA.
- Repita até que as verificações necessárias tenham sucesso. Para falhas transitórias, tente novamente quando houver justificativa. Se a mesma causa persistir após duas tentativas e não houver outro caminho de correção, registre o bloqueio e avance nas partes independentes.
- Preserve os testes, requisitos de segurança, empacotamento e funcionalidades exigidas.

## 4. Criar tag e publicar

- Após a aprovação dos checks necessários, confirme o commit final e a disponibilidade da tag. Crie uma tag anotada (normalmente `vX.Y.Z`) e envie ao remoto. Use as notas preparadas como anotação quando o workflow utiliza `--notes-from-tag`.
- Se a tag disparar a publicação, acompanhe a execução específica até a compilação, envio dos artefatos e criação da release. Caso contrário, crie a release e anexe artefatos verificados do commit correspondente.
- Diagnostique falhas de publicação e verifique o estado existente antes de repetir operações. Preserve tags já publicadas. Para correções que exigem uma nova versão publicada, siga o versionamento do projeto.
- Verifique se a release foi publicada, se a tag aponta para o commit esperado e se os artefatos prometidos estão disponíveis para download. Confira nomes, versões, arquiteturas e metadados de instalação. Confira se as notas refletem o conteúdo entregue.

```sh
gh release view <tag> --json tagName,isDraft,isPrerelease,url,assets
git ls-remote --tags origin 'refs/tags/<tag>'
```

## 5. Entregar o resultado

Informe a versão, URL da release, links de download, SHA, resultado do Actions, testes, correções efetuadas e validações manuais pendentes. Se a publicação estiver bloqueada, informe a causa específica e o último estado confirmado.

## Projetos

Para o Órbita, consulte [references/orbita.md](references/orbita.md) e confira as convenções atuais no próprio repositório.

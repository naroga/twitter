---
name: implement-feature
description: Orquestra a implementação de uma story (criada por `/create-story`) na gem twitter (buzzmonitor) — divide em sub-tasks isoladas por arquivo, spawnea `backend-implementer` em ondas, valida o pipeline e abre um PR via `/open-pull-request`. Use quando o usuário pedir "/implement-feature <story-path-ou-id>" ou disser "vamos implementar a story X".
---

# implement-feature — twitter / buzzmonitor

## Princípio

O orquestrador **nunca edita código de aplicação**. Ele apenas:

- Cria/checa a branch de feature.
- Lê a story local.
- Decompõe em sub-tasks isoladas por arquivo, gravadas em `.claude/stories/<parent>/sub-<n>.md`.
- Spawnea agentes `backend-implementer` em ondas (paralelos dentro de uma onda, sequenciais entre ondas).
- Verifica o pipeline (`bundle exec rake`).
- Chama `/open-pull-request` ao final.
- Observa o feedback de review e spawnea agentes de fix conforme necessário.

## Argumento

Recebe o ID da story (ex.: `007`) **ou** o path do arquivo (`.claude/stories/007.md`).

Se nenhum for fornecido, liste as stories disponíveis em `.claude/stories/` e peça ao usuário para escolher.

## Storage de sub-tasks

Sub-tasks ficam em `.claude/stories/<parent>/sub-<n>.md` (também ignorados pelo git). Cada arquivo carrega:

```markdown
# Sub-task <n> — <titulo curto>

- **Story pai:** <id>
- **Wave:** <numero>
- **Status:** pending | in-progress | done | blocked
- **Arquivos a modificar:**
  - `lib/twitter/<arquivo>.rb`
  - `spec/twitter/<arquivo>_spec.rb`
- **Depende de:** <sub-task ids, se houver>

## Requisitos

<O que precisa ser implementado nesta sub-task, escopado aos arquivos acima.>

## Critérios de aceitação

- [ ] <critério>
- [ ] Specs locais passam.
- [ ] RuboCop limpo para os arquivos modificados.
```

## Fluxo

### Fase 1 — carregar e validar a story

1. Ler `.claude/stories/<id>.md`. Se não existir, abortar e instruir o usuário a rodar `/create-story` primeiro.
2. Validar que a story tem: contexto, API proposta, arquivos afetados, critérios de aceitação. Se algo crítico estiver faltando, perguntar ao usuário.
3. Confirmar a branch sugerida na story. Se o usuário aprovar, criar (ou checar) a branch a partir de `master`:
   ```
   git checkout master
   git pull --ff-only origin master
   git checkout -b <type>/<kebab-description>   # ou: git checkout <existing-branch>
   ```
   `naroga` é read-only em `buzzmonitor/twitter`. O fork pessoal está como remote `fork`. Não faça push para `upstream` (sferik/twitter).

### Fase 2 — decompor em sub-tasks (ondas)

Princípios da decomposição:

- **Isolamento de arquivos:** duas sub-tasks na mesma onda NÃO podem tocar o mesmo arquivo. Conflito de merge garantido.
- **Specs ficam com a implementação:** o spec de `lib/twitter/<foo>.rb` (`spec/twitter/<foo>_spec.rb`) vai na mesma sub-task que o `lib/`. Não separe spec e implementação.
- **Onda 1: fundações** — qualquer mixin novo, value object base, factory, fixture nova compartilhada. Antes do que depende deles.
- **Onda N+: features** — endpoints, métodos públicos, integrações que dependem das fundações.
- **Onda final: docs + housekeeping** — atualização de `README.md`, `examples/<topico>.md`, `CHANGELOG.md` (se aplicável). Pode ser feita em paralelo ao último spec se não houver conflito de arquivo.
- **Máximo 6 sub-tasks por story.** Se passar disso, a story está grande demais — sugira ao usuário quebrar antes de prosseguir.

Mostre o plano ao usuário antes de gravar os arquivos. Espere confirmação.

Ao confirmar, grave `.claude/stories/<id>/sub-<n>.md` para cada sub-task. Crie o diretório `.claude/stories/<id>/` se ainda não existir (já está no `.gitignore`).

### Fase 3 — executar ondas

Para cada onda:

1. Para cada sub-task da onda, spawnee **um agente novo** `backend-implementer` (fresh agent — nunca reaproveite entre ondas). Passe o path absoluto da sub-task no prompt.
2. Aguarde todos os agentes da onda concluírem. Cada agente:
   - Lê sua sub-task e a story pai.
   - Faz `git pull origin <branch>` se a branch já está pushed.
   - Implementa restrito aos arquivos da sua sub-task.
   - Roda `bundle exec rspec <spec-da-sub-task>` localmente e o trecho relevante de `bundle exec rubocop`.
   - Stage explícito + commit (formato `<type>(<scope>): <description>` em inglês) + push para `fork` (a primeira sub-task da branch faz `git push -u fork <branch>`).
   - Marca o `Status:` da sub-task como `done`.
3. Após a onda concluir, rode `bundle exec rake` (pipeline completo: spec + rubocop + verify_measurements) na branch agregada. Se passar, prossiga para a próxima onda. Se falhar:
   - Identifique qual arquivo causou a falha.
   - Spawnee um agente novo `backend-implementer` com a falha como contexto, restrito ao(s) arquivo(s) culpado(s).
   - Re-rode o pipeline.

### Fase 4 — abrir PR

Quando todas as ondas concluírem e `bundle exec rake` estiver verde:

1. Confirme com o usuário antes de abrir o PR.
2. Invoque `/open-pull-request`. Ele encarrega-se de:
   - Push final para `fork`.
   - Título + corpo em pt-BR.
   - Target = `buzzmonitor/twitter:master`.
   - Sem reviewers (read-only no buzzmonitor).
   - Footer `🤖 Gerado com [Claude Code](https://claude.com/claude-code)` se a story foi criada por IA.

### Fase 5 — loops de CI e review

Após o PR aberto:

- **CI loop:** o repositório usa `.travis.yml` legado e ainda não tem GitHub Actions em `master` (PR #3, ainda aberto, adiciona um workflow CI). Por enquanto, monitoramento de CI é manual: peça ao usuário para confirmar que o pipeline rodou local (`bundle exec rake`). Se o workflow CI já existir em `master` quando rodar esta skill, use `gh pr checks <pr-number>` para monitorar e, em caso de falha, spawnee um agente novo `backend-implementer` apontando para o arquivo culpado.
- **Review loop:** quando o usuário sinalizar que há comentários no PR, leia-os com `gh pr view <pr-number> --json comments,reviews` (ou `gh api repos/buzzmonitor/twitter/pulls/<n>/comments`). Para cada feedback acionável, spawnee um agente novo `backend-implementer` com escopo restrito. Re-push e re-verifique.

## Regras

- **Branch sai de `master`.** Não empilhar PRs contra branches de feature no GitHub. Se a branch depende logicamente de outra ainda não mergeada, rebase localmente para manter apenas seus commits.
- **Push vai para `fork`** (`origin` é read-only). Nunca push para `upstream`.
- **Stage por caminho explícito.** Nunca `git add .` ou `git add -A`. Mesmo no orquestrador (que em teoria não muda código, mas pode ajustar `.claude/stories/`).
- **Conventional commits em inglês**, prosa de story/PR em pt-BR.
- **Sem assinatura de IA** dentro de mensagens de commit a menos que o usuário peça.
- **Agentes frescos por sub-task.** Não reaproveite a mesma instância de `backend-implementer` em ondas distintas.
- **Sem agentes inexistentes.** Apenas `backend-implementer` foi scaffoldado neste repositório. Se uma sub-task parecer requerer um agente que não existe (frontend, database, infra), pare e diga ao usuário em vez de inventar.
- **Sem ferramentas MCP inexistentes.** Este projeto não tem MCP servers configurados; opere apenas com `git`, `gh`, `bundle exec rake`, RSpec, RuboCop.

---
name: open-pull-request
description: Abre uma pull request da branch atual contra `buzzmonitor/twitter:master`, com título e corpo em pt-BR, mensagens de commit em inglês, sem reviewers (acesso read-only). Use quando o usuário pedir "/open-pull-request" ou disser "abra o PR".
---

# open-pull-request — twitter / buzzmonitor

## Contexto fixo deste repositório

- Remote `origin` → `buzzmonitor/twitter` (read-only para `naroga`).
- Remote `fork` → `naroga/twitter` (read/write, pessoal). PRs partem **daqui**.
- Remote `upstream` → `sferik/twitter`. **Nunca tocar.**
- Target obrigatório: `buzzmonitor/twitter:master`.
- Sem reviewers — `naroga` não tem permissão para atribuir via `gh pr create --reviewer`.
- Não há issue templates nem labels `module:*` / `stack:*`. Labels válidas atuais: `bug`, `duplicate`, `enhancement`, `good first issue`, `help wanted`, `invalid`, `question`, `wontfix`. Apenas marque `bug` / `enhancement` quando claramente aplicável.

## Fluxo

### Fase 1 — coletar contexto

Rode em paralelo:

```
git status
git diff --stat master...HEAD
git log master..HEAD --oneline
git rev-parse --abbrev-ref HEAD
git remote -v
```

Verifique:

- Que está em uma branch de feature (não `master`).
- Que existem commits novos contra `master`.
- Que o working tree está limpo (sem mudanças não-commitadas).

Se algo falhar, pare e informe.

### Fase 2 — push, se necessário

Se a branch ainda não tem upstream em `fork`:

```
git push -u fork <branch>
```

Se já tem upstream mas há commits locais:

```
git push
```

Se a branch foi rebased depois de já ter sido pushed, e o usuário confirmou que pode forçar:

```
git push --force-with-lease fork <branch>
```

`--force` puro está proibido a menos que o usuário pedir explicitamente.

### Fase 3 — montar título e corpo

**Título:**

- Em pt-BR.
- Curto (idealmente < 70 caracteres).
- Prefixo conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `test:`. Decida a partir do commit principal ou da story (se houver `.claude/stories/<id>.md` linkado).
- Modo imperativo, sem ponto final.

**Corpo (template, em pt-BR):**

```markdown
## Resumo

<1-3 parágrafos do que muda e por quê.>

## Mudanças

- <bullet>
- <bullet>

## Contexto

<Opcional. Decisões de design, alternativas consideradas, links para a story local em `.claude/stories/<id>.md` se aplicável (esse path NÃO é resolvível por outros revisores — apenas mencione como working memory).>

## Compatibilidade

- API pública: preserva | quebra (justificar)
- Ruby alvo: `>= 2.3` mantido.
- Upstream (`sferik/twitter`): mudança específica do fork | candidato a propor upstream.

## Plano de teste

- [ ] `bundle exec rake` passa verde local.
- [ ] <verificações manuais específicas se houver>

🤖 Gerado com [Claude Code](https://claude.com/claude-code)
```

O footer `🤖 Gerado com [Claude Code]` fica **apenas** se a mudança foi gerada com assistência de IA. Caso contrário, omita.

**NÃO inclua linha `Co-Authored-By:`** a menos que o usuário peça explicitamente.

### Fase 4 — inferir labels

Inspeccione o diff e a story (se houver):

- Bug fix óbvio (mensagem de commit `fix:`, story tipo "fix") → label `bug`.
- Feature nova (mensagem de commit `feat:`, story tipo "feature") → label `enhancement`.
- Refactor, docs, chore, test → **sem label** (as labels disponíveis no repositório não cobrem essas categorias).

Confirme as labels propostas com o usuário antes de criar o PR.

### Fase 5 — criar o PR

```
gh pr create \
  --repo buzzmonitor/twitter \
  --base master \
  --head naroga:<branch> \
  --title "<titulo>" \
  --body-file <arquivo-temp-com-o-corpo> \
  [--label bug | --label enhancement]
```

Use `--body-file` (não `--body`) para preservar formatação multilinha com segurança.

**Não use `--reviewer`.** `naroga` não tem permissão para isso.

### Fase 6 — reportar

Reporte ao usuário:

1. URL do PR criado.
2. Labels aplicadas.
3. Se a story local correspondente existir, atualize seu `Status` para `pr-opened` e mencione no relatório.

## Regras

- **Target sempre `buzzmonitor/twitter:master`.** Sem PRs empilhados contra outras branches de feature. Se um PR depende logicamente de outro ainda não mergeado, isso vai no corpo do PR como nota — não como `--base <feature-branch>`.
- **Push sempre para `fork`.** Nunca para `origin` (read-only) nem `upstream` (proibido).
- **Mensagens de commit em inglês**, título/corpo de PR em pt-BR.
- **Sem reviewers**.
- **Stage explícito** se você precisar commitar qualquer coisa de última hora (ex.: erro de digitação no corpo do PR não conta — corpo é passado direto). Em geral, esta skill NÃO commita nada — só faz push e abre PR.
- **Confirme título, corpo e labels com o usuário** antes de chamar `gh pr create`.

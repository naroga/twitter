---
name: create-story
description: Cria uma story (especificação de feature/fix/refactor) para a gem twitter (buzzmonitor) em armazenamento local — `.claude/stories/<id>.md` — depois de explorar o código e entrevistar o usuário. Use quando o usuário pedir "/create-story <descrição>" ou disser algo como "vamos criar uma story para X".
---

# create-story — twitter / buzzmonitor

## Argumento

Recebe uma descrição livre da feature/fix/refactor pretendido. Ex.:
`/create-story adicionar suporte a paginação cursor em listas`.

Se nenhum argumento for fornecido, pergunte ao usuário o tema da story antes de prosseguir.

## Storage

Stories vivem em `.claude/stories/<id>.md`, **não** em issues do GitHub. O diretório `.claude/stories/` já está no `.gitignore` — stories são memória de trabalho, não código-fonte.

O `<id>` é gerado pela skill como um inteiro sequencial baseado nos arquivos existentes (`ls .claude/stories/*.md | wc -l + 1`, com fallback para `001` se o diretório estiver vazio). Mantenha 3 dígitos com zero-padding (`001`, `002`, …).

## Fluxo

### Fase 1 — exploração paralela do código (somente leitura)

Antes de entrevistar o usuário, lance até 3 agentes `Explore` em paralelo, cada um focado em uma frente:

1. **Módulo afetado** — identifique o(s) arquivo(s) em `lib/twitter/<area>/` mais provavelmente impactado(s) pela descrição. Ex.: feature de tweets → `lib/twitter/rest/tweets.rb` + `lib/twitter/tweet.rb` + `spec/twitter/rest/tweets_spec.rb`. Capture nomes de métodos, mixins (`Creatable`, `Identity`, `Entities`, `Enumerable`), e dependências (`Twitter::REST::Request`, `Twitter::Factory`).
2. **Features similares já existentes** — busque por padrões análogos em `lib/twitter/rest/` ou `lib/twitter/streaming/` para reuso. Liste os 2-3 endpoints/módulos mais próximos com paths.
3. **Camada de configuração e fixtures** — descubra que fixtures em `spec/fixtures/` cobrem o domínio, que classes de erro em `lib/twitter/error/` podem ser disparadas, e se há helpers em `spec/support/` relevantes.

Resuma os achados em ≤10 bullets antes de partir para a entrevista.

### Fase 2 — entrevista com o usuário

Use `AskUserQuestion` para preencher as lacunas. Questões são **dinâmicas** — só pergunte o que ainda não foi resolvido pela exploração. Categorias possíveis:

- **User story** — "Como `<papel>`, eu quero `<comportamento>`, para `<motivo>`."
- **Escopo** — o que está dentro? O que fica explicitamente fora desta story?
- **API pública** — assinatura proposta do método público? Nome, parâmetros, valor de retorno, exceções possíveis.
- **Compatibilidade retroativa** — esta mudança quebra alguma API pública existente em `lib/twitter/**`? Se sim, é intencional? (Lembrete: a gem é uma dependência de produção; `CLAUDE.md` exige preservar compat retro a menos que explicitamente quebrado.)
- **Cobertura de teste** — quais caminhos precisam de spec (happy path, validação, autenticação, erro)?
- **Documentação** — `README.md`, `examples/<topico>.md`, YARD doc-comments, `docs/<MODULO>.md` (se já existir em `master`).
- **Relação com upstream** — esta mudança faria sentido propor ao upstream (`sferik/twitter`), ou é específica do fork buzzmonitor?
- **Critérios de aceitação** — uma lista do que precisa estar verde para a story estar "done".
- **Importância/urgência** — alta/média/baixa (para priorização).

Não force uma checklist fixa; pare quando tiver o suficiente para escrever uma story útil.

### Fase 3 — montar o arquivo

Antes de gravar, mostre ao usuário um preview (título + corpo) e confirme. Use o template abaixo. Preserve `<placeholders>` literais — preencha-os com os achados.

```markdown
# Story <id> — <titulo curto, imperativo, em pt-BR>

- **Status:** draft
- **Criada em:** <YYYY-MM-DD>
- **Tipo:** feature | fix | refactor | docs | chore | test
- **Importância:** alta | média | baixa
- **Módulo:** `lib/twitter/<area>/`
- **Branch sugerida:** `<type>/<kebab-description>`

## Contexto

<1-2 parágrafos do porquê. Cite arquivos:linha quando útil.>

## User story

Como `<papel>`, eu quero `<comportamento>`, para `<motivo>`.

## Escopo

**Dentro:**
- <item>
- <item>

**Fora (explícito):**
- <item>

## API pública proposta

<Assinatura, parâmetros, retorno, exceções esperadas. Em código.>

## Arquivos provavelmente afetados

- `lib/twitter/<arquivo>.rb`
- `spec/twitter/<arquivo>_spec.rb`
- `spec/fixtures/<endpoint>.json` (novo)
- `README.md` (se afetar API pública)

## Critérios de aceitação

- [ ] <critério>
- [ ] <critério>
- [ ] `bundle exec rake` passa verde.

## Notas

- Relação com upstream: <propor ao upstream? só fork? indiferente?>
- Compatibilidade retroativa: <preserva | quebra (justificar)>
- Referências: <links/PRs/issues relacionadas se houver>
```

### Fase 4 — gravar

Crie o arquivo `.claude/stories/<id>.md` com o conteúdo confirmado. Se o diretório não existir, crie-o (o `.gitignore` já protege).

### Fase 5 — reportar

Reporte ao usuário:

1. Path absoluto do arquivo criado.
2. Próximo passo sugerido: `/implement-feature .claude/stories/<id>.md`.

## Regras

- **Nunca grave a story sem confirmação explícita do usuário.** Mostre preview, espere "ok".
- **Sem assinatura de IA** no corpo da story.
- **Sem URLs hardcoded** — quando referenciar PRs/issues, copie o link literal do usuário.
- **Stories são working memory, não código-fonte.** Não as commite no git (já está no `.gitignore`).
- Se o usuário não tiver `gh` autenticado, isso é **irrelevante** aqui — esta skill não toca o GitHub.
- Se a descrição inicial estiver muito vaga (uma frase), pergunte antes de explorar — não desperdice Explore agents.

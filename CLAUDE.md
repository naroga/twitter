# twitter (buzzmonitor) — Diretrizes para o Agente

Este arquivo restringe o comportamento do Claude neste repositório. Leia-o no
início de cada sessão. Quando houver incerteza, **pergunte** — não infira a
partir de conhecimento de treinamento nem assuma convenções locais.

> Esta é uma gem Ruby (cliente da API REST do Twitter), forkada do projeto
> original `sferik/twitter` pelo `buzzmonitor`. O remote `upstream` aponta
> para o repositório original — **não envie nada para `upstream`**. Mudanças
> vão para `origin` (`buzzmonitor/twitter`), via PR a partir do fork pessoal.

## Índice de documentação

- `README.md` — documentação pública da gem (instalação, uso, exemplos).
- `CONTRIBUTING.md` — fluxo histórico de contribuição do projeto upstream.
  Use este arquivo (`CLAUDE.md`) como fonte de verdade quando houver conflito
  com `CONTRIBUTING.md`.
- `CHANGELOG.md` — histórico de versões. Atualize ao lançar uma nova versão.
- `docs/` — ainda não existe. TBD: criar quando houver documentação interna
  do fork (decisões de arquitetura, divergências em relação ao upstream).

## Regras centrais de fluxo

### Antes de começar

- Procure por implementações existentes antes de escrever código novo.
  Duplicação custa mais caro do que reuso ligeiramente subótimo.
- Se a documentação (em `README.md`, `CHANGELOG.md` ou neste arquivo)
  contradiz o que está no código, **pergunte** o que fazer. Não alinhe um
  ao outro silenciosamente — a divergência pode esconder um bug real.
- Para mudanças não triviais, descreva o plano antes de implementar.
- Lembre-se que este repositório é um **fork**. Antes de adicionar uma
  feature, verifique se ela já existe no upstream (`git log upstream/master`)
  ou se um rebase/merge resolveria o problema sem código novo.

### Enquanto trabalha

- Siga as convenções do arquivo que está editando. Se o arquivo tem um
  estilo, mantenha-o.
- **Sem falhas silenciosas, sem fallbacks improvisados.** Coisas quebradas
  devem fazer barulho para serem consertadas. Não capture-e-ignore exceções;
  não esconda config faltante com defaults; não adicione `rescue` que
  engole erros sem logar contexto completo.
- **Postura de TDD:** pragmática. Escreva specs para qualquer lógica não
  trivial em `lib/twitter/**`. Exceções razoáveis: classes de valor
  triviais (apenas atributos), arquivos gerados, e scripts em `etc/`.
- Respeite o `.rubocop.yml`. Não desabilite cops localmente sem justificar
  no commit ou no PR.

### Antes de concluir uma tarefa

- Rode `bundle exec rake` e garanta que passa. Esse é o pipeline padrão:
  `spec` + `rubocop` + `verify_measurements` (cobertura de documentação
  via Yardstick). Se falhar por motivos não relacionados à mudança,
  sinalize — não contorne.
- Se mudou código referenciado em `README.md` ou em docs públicas
  (YARD), atualize a documentação na mesma mudança.
- Se introduziu uma nova regra ou processo que sessões futuras precisam
  seguir, adicione aqui em `CLAUDE.md`.

### Commits e PRs

- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `docs:`,
  `chore:`, `test:`. Assunto ≤72 caracteres, modo imperativo, em inglês
  (mensagens de commit ficam em inglês para alinhar com o histórico do
  upstream).
- **Sempre crie uma branch de feature** a partir de `master`. Nunca
  comite direto em `master` (convenção de time; `master` não é protegida
  no GitHub mas tratamos como se fosse).
- Faça `stage` por caminho explícito. Nunca `git add .` ou `git add -A` —
  eles arrastam estado sujo não relacionado.
- Um PR por mudança lógica. Não misture refatorações não relacionadas
  com feature work.
- **Todos os PRs apontam para `buzzmonitor/twitter:master`** (branch
  padrão do fork). Nunca empilhe PRs contra branches de feature no
  GitHub — rebase localmente para manter só os commits pertinentes
  antes de fazer push.
- **Títulos e corpos de PR em português (pt-BR)**, já que o time da
  buzzmonitor é brasileiro. Código, paths e mensagens de commit ficam
  em inglês; apenas a prosa do PR é traduzida.
- `naroga` tem acesso **read-only** ao `buzzmonitor/twitter`. PRs são
  abertos a partir do fork pessoal (`naroga/twitter`, remote `fork`)
  contra `buzzmonitor/twitter:master`. **Nunca envie nada para
  `upstream` (sferik/twitter)**.
- Não atribua revisores via `gh pr create --reviewer` — `naroga` não
  tem permissão para isso no `buzzmonitor/twitter`.

### Quando encontrar documentação desatualizada

Se encontrar docs que não batem com a realidade, **não atualize
silenciosamente**. Pergunte ao usuário qual lado está certo: o doc ou
o código. A divergência costuma esconder um bug ou um requisito perdido.

### Atualizando este arquivo

Quando adicionar uma nova regra, processo ou convenção que sessões
futuras precisem seguir, anexe a este arquivo. Quando adicionar um doc
novo em `docs/`, registre no índice acima. Mantenha este arquivo como
**única fonte de verdade** para comportamento de agente.

## Comandos da stack

- Testes: `bundle exec rspec` (ou `bundle exec rake spec`)
- Lint: `bundle exec rubocop`
- Documentação (YARD + Yardstick): `bundle exec rake verify_measurements`
- Pipeline completo (specs + rubocop + docs): `bundle exec rake`
- Cobertura: gerada por `simplecov` em `coverage/index.html` após rodar
  os specs.

## Contexto do projeto

- **Tipo:** gem Ruby — cliente da API REST do Twitter.
- **Maturidade:** produção. Este fork é usado por sistemas internos da
  buzzmonitor. Preserve compatibilidade retroativa de APIs públicas
  (qualquer coisa em `lib/twitter/**` que não seja `private`) a menos
  que receba instrução explícita para quebrar.
- **Ruby mínimo:** `>= 2.3` (vide `twitter.gemspec` e `.rubocop.yml`
  `TargetRubyVersion`).
- **Relação com upstream:** `upstream` aponta para `sferik/twitter`
  (somente leitura para nós). Não faça push para `upstream`. Para puxar
  mudanças do upstream, faça merge para `master` localmente e abra PR
  contra `buzzmonitor/twitter:master`.
- **CI:** `.travis.yml` está presente (legado). Não há GitHub Actions
  ainda — se um PR irmão adicionar workflow CI, ele se torna a fonte
  de verdade para checks de PR.

# Testes

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Framework e ferramentas

- **RSpec** como runner (`Rakefile:10-11`, `spec/helper.rb:13`).
- **WebMock** com `disable_net_connect!(allow: 'coveralls.io')`
  (`spec/helper.rb:20`).
- **SimpleCov + Coveralls** com cobertura mínima de 99.28%
  (`spec/helper.rb:1-10`).
- **Timecop** para travamento de tempo (`spec/helper.rb:16`).
- **WebMock** com fixtures sob `spec/fixtures/`.
- **rubocop** com `.rubocop.yml` (TargetRubyVersion 2.3) — também rodado pela
  task default (`Rakefile:14-15, 30`).
- **yardstick** para cobertura de YARD docs, threshold 58.7
  (`Rakefile:21-28`).

## Como executar

- `bundle exec rake` — roda spec + rubocop + verify_measurements
  (`Rakefile:30`).
- `bundle exec rake spec` ou `bundle exec rake test` — apenas RSpec
  (`Rakefile:11, 13`).
- `bundle exec rake rubocop` — apenas lint.
- `bundle exec rake yard` — gera documentação YARD (`Rakefile:17-19`).
- `bundle exec rake erd` — regenera o ERD em `etc/erd.svg` (requer
  Graphviz `dot` instalado) (`Rakefile:4-8`).

## Layout dos specs

```
spec/
├── helper.rb                    # configuração global de RSpec
├── support/
│   └── media_object_examples.rb # shared examples para Media::*
├── fixtures/                    # respostas JSON mockadas
└── twitter/
    ├── rest/                    # 1 spec por módulo REST
    ├── streaming/               # specs do client/connection/response/parser
    ├── entity/
    ├── geo/
    ├── media/
    └── *_spec.rb                # specs dos modelos de domínio
```

Cada modelo em `lib/twitter/*.rb` tem (na grande maioria) um
`spec/twitter/*_spec.rb` correspondente. Helpers globais `a_get`, `a_post`,
`a_put`, `a_delete` em `spec/helper.rb:30-45` montam URLs com
`Twitter::REST::Request::BASE_URL`.

## Matriz CI

`.travis.yml` define a matriz: Ruby 2.3, 2.4, 2.5, JRuby 9.1.9.0, JRuby head
(allow_failures), Ruby head (allow_failures).

## Invariantes / pontos importantes

- `WebMock.disable_net_connect!` está habilitado em todos os testes — testes
  não fazem chamadas reais à internet (`spec/helper.rb:20`).
- Cobertura é gate: queda abaixo de 99.28% derruba a suíte
  (`spec/helper.rb:9`).
- `spec/helper.rb:23-28` configura sintaxe `expect` (não `should`).

## Lacunas conhecidas

- TBD: o threshold 99.28 foi escolhido com base em quê? É frequentemente o
  ponto exato anterior, indicando que a cobertura caiu logo abaixo.
- TBD: como rodar specs individuais respeitando o threshold global? O gate
  fará tudo abaixo de 99.28% falhar.
- TBD: o repositório foi forkado para `buzzmonitor`; o Travis CI ainda está
  ativo neste fork ou foi migrado para outro provedor?

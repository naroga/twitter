# Comandos

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

Tarefas Rake definidas em `Rakefile`:

| Comando | Descrição | Origem |
|---|---|---|
| `rake` (default) | `spec` + `rubocop` + `verify_measurements` | `Rakefile:30` |
| `rake spec` | Roda a suíte RSpec | `Rakefile:10-11` |
| `rake test` | Alias para `spec` | `Rakefile:13` |
| `rake rubocop` | Roda o linter rubocop | `Rakefile:14-15` |
| `rake yard` | Gera documentação YARD em `doc/` | `Rakefile:17-19` |
| `rake verify_measurements` | Verifica cobertura de docs YARD (threshold 58.7) | `Rakefile:25-28` |
| `rake erd` | Gera `etc/erd.svg` (requer `dot` do Graphviz) | `Rakefile:4-8` |
| `rake build`, `rake install`, `rake release` | Tarefas padrão do `Bundler::GemHelper` | `Rakefile:1-2` |

## Pré-requisitos

- `bundle install` antes do primeiro uso (Ruby >= 2.3, conforme
  `twitter.gemspec:25`).
- `graphviz` (binário `dot`) somente para `rake erd`.

## Lacunas conhecidas

- TBD: pipeline de release no fork `buzzmonitor/twitter` — quem publica? a
  gem oficial `twitter` no rubygems.org pertence ao upstream.

# Índice da documentação

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Refine antes de tratar como autoritativo.

Documentação por unidade do gem `twitter`. Cada arquivo cita `arquivo:linha`
para qualquer afirmação concreta; pontos não confirmados aparecem como `TBD`.

## Visão geral

- `docs/ARCHITECTURE.md` – panorama do gem, layout de diretórios e fluxos
  REST/Streaming.

## Camadas

- `docs/REST.md` – cliente REST (`Twitter::REST::Client`), 16 módulos de
  endpoint e ciclo de uma requisição.
- `docs/STREAMING.md` – cliente streaming, `Connection`, `Response` e
  despacho de mensagens.
- `docs/AUTHENTICATION.md` – OAuth 1.0a, Bearer Token e seleção de header.
- `docs/ERRORS.md` – hierarquia de exceções, mapeamento HTTP→erro e rate
  limiting.
- `docs/DOMAIN_MODELS.md` – `Twitter::Base`, `Identity`, fábricas, modelos de
  domínio (Tweet, User, etc.).

## Operações

- `docs/COMMANDS.md` – tarefas Rake (spec, rubocop, yard, erd, release).
- `docs/TESTING.md` – RSpec, WebMock, SimpleCov, layout dos specs e matriz CI.

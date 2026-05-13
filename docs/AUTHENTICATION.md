# Autenticação

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Construir os cabeçalhos `Authorization` para cada requisição: OAuth 1.0a
(quando o cliente tem credenciais de usuário) ou Bearer Token (app-only).

## Superfície pública

- `Twitter::Client#consumer_key`, `#consumer_secret`, `#access_token`,
  `#access_token_secret` — atributos de credencial
  (`lib/twitter/client.rb:7`).
- `Twitter::Client#user_token?` — `true` quando ambos `access_token` e
  `access_token_secret` estão presentes (`lib/twitter/client.rb:24-26`).
- `Twitter::Client#credentials_hash` (TBD: confirmar localização e nome
  exatos — não auditado neste baseline; usado por `Headers`).
- `Twitter::REST::Client#bearer_token` (`lib/twitter/rest/client.rb:9`).
- `Twitter::REST::Client#bearer_token?`, `#credentials?`
  (`lib/twitter/rest/client.rb:12-19`).
- `Twitter::REST::OAuth` (`lib/twitter/rest/oauth.rb`, 65 LoC) — endpoints
  para `oauth2/token`, `oauth2/invalidate_token` e fluxo OAuth Echo.
- `Twitter::Headers` (`lib/twitter/headers.rb:6`) — monta o header conforme
  o tipo de credencial.

## Lógica de seleção do header

`Headers#auth_header` (`lib/twitter/headers.rb:37-45`):

1. Se `client.user_token?` → `oauth_auth_header.to_s` (OAuth 1.0a via
   `simple_oauth`) (`lib/twitter/headers.rb:23-25`).
2. Caso contrário, garante um bearer token (chamando `client.token` se
   ausente) e usa `bearer_auth_header` (`lib/twitter/headers.rb:40-42`).

`Headers#request_headers` trata o caso especial de uma requisição que
*emite* o bearer token (chamada a `oauth2/token`) via
`bearer_token_request?` (`lib/twitter/headers.rb:19-21, 27-33`).

## OAuth Echo / upload

Quando um endpoint chama `https://upload.twitter.com/...`, o `Request` ainda
usa `Twitter::Headers` para autenticar com OAuth 1.0a; ver
`lib/twitter/rest/request.rb:60` e `lib/twitter/rest/utils.rb:18-44`.

## Invariantes visíveis

- Bearer token não é compatível com algumas APIs que exigem contexto de
  usuário (DM, escrita) — o código não previne isso explicitamente;
  o servidor retornará 403/401 (que será mapeado por
  `Twitter::Error::ERRORS`).
- `bearer_token_credentials_auth_header` é usado apenas quando
  `bearer_token_request?` é verdadeiro (`lib/twitter/headers.rb:28-31`).

## Dependências

- `simple_oauth (~> 0.3.0)` para o cálculo da assinatura OAuth 1.0a
  (`twitter.gemspec:13`, `lib/twitter/headers.rb:3`).
- `base64` (stdlib) (`lib/twitter/headers.rb:2`).
- `addressable` para parsing de URL (`lib/twitter/headers.rb:1`).

## Lacunas conhecidas

- TBD: localizar `credentials_hash` em `Twitter::Client` — usado por
  `Headers#oauth_auth_header` (`lib/twitter/headers.rb:20`). Apenas a parte
  superior de `client.rb` foi auditada.
- TBD: o método `bearer_token_credentials_auth_header` em `Headers` (segunda
  metade do arquivo) não foi auditado.
- TBD: suporte a OAuth 2.0 com PKCE / API v2 — provavelmente ausente nesta
  gem.

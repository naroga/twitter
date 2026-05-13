# Erros e Rate Limiting

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Hierarquia de exceções customizadas e extração de informação de rate limit
dos cabeçalhos HTTP do Twitter. Todas as classes ficam sob `Twitter::Error`
(`lib/twitter/error.rb:5`).

## Hierarquia de exceções

```
Twitter::Error  (StandardError)
├── ClientError                   # 4xx genérico
│   ├── BadRequest                # 400
│   ├── Unauthorized              # 401
│   ├── Forbidden                 # 403
│   │   ├── AlreadyFavorited
│   │   ├── AlreadyRetweeted
│   │   └── DuplicateStatus
│   ├── NotFound                  # 404
│   ├── NotAcceptable             # 406
│   ├── RequestEntityTooLarge     # 413
│   ├── UnprocessableEntity       # 422
│   └── TooManyRequests           # 429
└── ServerError                   # 5xx genérico
    ├── InternalServerError       # 500
    ├── BadGateway                # 502
    ├── ServiceUnavailable        # 503
    └── GatewayTimeout            # 504
```

Definições em `lib/twitter/error.rb:13-59`.

## Mapeamento HTTP → exceção

`Twitter::Error::ERRORS` (`lib/twitter/error.rb:61-74`) é o lookup primário
usado por `Twitter::REST::Request#error` (`lib/twitter/rest/request.rb:90-96`)
e por `Twitter::Streaming::Response#on_headers_complete`
(`lib/twitter/streaming/response.rb:22-25`).

## Reclassificação de 403

Mensagens específicas dentro de um 403 são reclassificadas pelo
`FORBIDDEN_MESSAGES` proc (`lib/twitter/error.rb:76-97`):

- `/duplicate.*status/i` → `DuplicateStatus`
- `/already favorited/i` → `AlreadyFavorited`
- `/already retweeted|Share validations failed/i` → `AlreadyRetweeted`

A reclassificação é orquestrada por `forbidden_error`
(`lib/twitter/rest/request.rb:98-105`).

## Atributos das exceções

- `#code` — código HTTP retornado (`lib/twitter/error.rb:7`).
- `#rate_limit` — instância de `Twitter::RateLimit` extraída dos cabeçalhos
  (`lib/twitter/error.rb:9`).
- Métodos de construção a partir da resposta: `from_response` (TBD: confirmar
  assinatura exata no restante de `error.rb` não auditado).

## Rate Limit

`Twitter::RateLimit` (`lib/twitter/rate_limit.rb`) — encapsula os cabeçalhos
`x-rate-limit-*`:

- Instanciado em todo retorno bem-sucedido de `Request#perform`
  (`lib/twitter/rest/request.rb:82`).
- Também instanciado em respostas de erro via `from_response`
  (referenciado em `lib/twitter/error.rb:9` e em
  `lib/twitter/rest/request.rb:90-96`).

## Invariantes visíveis

- Em respostas REST com `code` em `ERRORS`, a exceção é levantada antes do
  retorno (`lib/twitter/rest/request.rb:80-82`).
- `Forbidden` recebe tratamento especial: a mensagem é inspecionada antes de
  re-erguer um subtipo (`lib/twitter/rest/request.rb:98-108`).
- No streaming, erros são detectados no handshake (cabeçalhos), não no corpo
  (`lib/twitter/streaming/response.rb:22-25`).

## Lacunas conhecidas

- TBD: `Twitter::Error#from_response` — assinatura completa, e como mensagens
  multilíngues do Twitter são tratadas em `FORBIDDEN_MESSAGES`.
- TBD: existe lógica de retry/backoff em 429 (`TooManyRequests`)? Não foi
  encontrada nos `Request`/`Connection`. Talvez delegada ao consumidor.
- TBD: cabeçalhos `x-rate-limit-*` mais recentes (v2 da API) — `RateLimit`
  precisa de ajuste?

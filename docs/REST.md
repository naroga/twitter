# REST

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Cliente HTTP síncrono para a Twitter REST API v1.1. Cada área da API
(`https://dev.twitter.com/doc`) é exposta como um módulo separado, todos
agregados em `Twitter::REST::API` e incluídos no `Twitter::REST::Client`
(`lib/twitter/rest/api.rb:23-39`, `lib/twitter/rest/client.rb:8`).

## Superfície pública

- `Twitter::REST::Client` — cliente OAuth com suporte a bearer token
  (`lib/twitter/rest/client.rb:6`).
  - `#bearer_token`, `#bearer_token?`, `#credentials?`
    (`lib/twitter/rest/client.rb:10-19`).
- `Twitter::REST::API` — mixin que injeta todos os módulos de endpoint
  (`lib/twitter/rest/api.rb:23`).
- `Twitter::REST::Request` — wrapper sobre a gem `http` que monta URL,
  cabeçalhos, multipart e converte respostas (`lib/twitter/rest/request.rb:13`).
  - Constante `BASE_URL = 'https://api.twitter.com'`
    (`lib/twitter/rest/request.rb:15`).
- `Twitter::REST::Utils` — helpers compartilhados pelos módulos de endpoint
  (cursores, threading, normalização de IDs) (`lib/twitter/rest/utils.rb:11`).
- `Twitter::REST::UploadUtils` — upload em chunks para vídeos
  (`lib/twitter/rest/upload_utils.rb`, ver também `lib/twitter/rest/utils.rb:17-44`).

## Módulos de endpoint

Cada módulo expõe métodos correspondentes a um agrupamento da API do Twitter:

| Módulo | Arquivo | Linhas |
|---|---|---|
| `DirectMessages` | `lib/twitter/rest/direct_messages.rb` | 225 |
| `Favorites` | `lib/twitter/rest/favorites.rb` | 129 |
| `FriendsAndFollowers` | `lib/twitter/rest/friends_and_followers.rb` | 269 |
| `Help` | `lib/twitter/rest/help.rb` | 56 |
| `Lists` | `lib/twitter/rest/lists.rb` | 497 |
| `OAuth` | `lib/twitter/rest/oauth.rb` | 65 |
| `PlacesAndGeo` | `lib/twitter/rest/places_and_geo.rb` | 83 |
| `SavedSearches` | `lib/twitter/rest/saved_searches.rb` | 90 |
| `Search` | `lib/twitter/rest/search.rb` | 37 |
| `SpamReporting` | `lib/twitter/rest/spam_reporting.rb` | 26 |
| `SuggestedUsers` | `lib/twitter/rest/suggested_users.rb` | 48 |
| `Timelines` | `lib/twitter/rest/timelines.rb` | 196 |
| `Trends` | `lib/twitter/rest/trends.rb` | 58 |
| `Tweets` | `lib/twitter/rest/tweets.rb` | 351 |
| `Undocumented` | `lib/twitter/rest/undocumented.rb` | 43 |
| `Users` | `lib/twitter/rest/users.rb` | 429 |

## Ciclo de uma requisição

1. `Request#initialize` — normaliza URL absoluta vs. relativa
   (`lib/twitter/rest/request.rb:25-32`).
2. `set_multipart_options!` — converte `:multipart_post`/`:json_post` em
   `:post` real e prepara cabeçalhos (`lib/twitter/rest/request.rb:55-63`).
3. `Headers` calcula o cabeçalho OAuth ou Bearer
   (`lib/twitter/headers.rb:21-31`).
4. `perform` envia via `http` gem; o corpo JSON é parseado e tem chaves
   convertidas em símbolos por `Utils#symbolize_keys!`
   (`lib/twitter/rest/request.rb:35-39`).
5. Códigos de erro são mapeados em `Twitter::Error::ERRORS`
   (`lib/twitter/error.rb:61-74`).

## Invariantes visíveis no código

- Toda requisição passa por `Twitter::REST::Request`; não há outro caller de
  `Headers` no diretório `lib/twitter/rest/`.
- O `:options_key` muda conforme o verbo: `get`/`delete` usam `:params`,
  `json_post` usa `:json`, demais usam `:form`
  (`lib/twitter/rest/request.rb:31`).
- Multipart upload trata `StringIO` como `video/mp4` por padrão
  (`lib/twitter/rest/request.rb:47-49`).
- `content_type` decide tipo MIME pelo nome do arquivo
  (`gif`/`jpe?g`/`png`, senão `application/octet-stream`)
  (`lib/twitter/rest/request.rb:67-77`).
- `RateLimit` é instanciado dos cabeçalhos a cada resposta bem-sucedida
  (`lib/twitter/rest/request.rb:82`).

## Dependências

- `addressable` para parsing de URI (`lib/twitter/rest/request.rb:1`).
- `http` (~> 3.0) e `http-form_data` para HTTP/multipart
  (`lib/twitter/rest/request.rb:2-3`).
- `simple_oauth` em `Twitter::Headers` para OAuth 1.0a (`lib/twitter/headers.rb:3`).
- `Twitter::Utils`, `Twitter::Error`, `Twitter::Headers`, `Twitter::RateLimit`
  (`lib/twitter/rest/request.rb:6-9`).

## Lacunas conhecidas

- TBD: `Undocumented` agrupa endpoints sem documentação oficial — quais
  ainda funcionam contra a API atual do Twitter/X?
- TBD: o limite `Metrics/ModuleLength` no rubocop está em 150 com TODO para
  baixar a 100 (`.rubocop.yml:21`); `users.rb` (429) e `lists.rb` (497)
  excedem — por que estão isentos?
- TBD: existe retry/backoff nativo em caso de `TooManyRequests` (429)?
  Não foi encontrado no `Request`.

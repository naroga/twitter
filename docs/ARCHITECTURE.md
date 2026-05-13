# Arquitetura

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Visão geral

Gem Ruby que fornece uma interface para a API do Twitter (versões REST 1.1 e
Streaming). O ponto de entrada da biblioteca carrega todos os modelos de
domínio e ambos os clientes (REST e Streaming) (`lib/twitter.rb:1-34`).

A gem expõe duas portas principais para o consumidor:

- `Twitter::REST::Client` (`lib/twitter/rest/client.rb:6`) — chamadas HTTP
  síncronas para `https://api.twitter.com` (`lib/twitter/rest/request.rb:15`).
- `Twitter::Streaming::Client` (`lib/twitter/streaming/client.rb:12`) — conexão
  persistente ao endpoint `https://stream.twitter.com:443` para filtros,
  firehose, sample e user stream (`lib/twitter/streaming/client.rb:40`).

Ambos herdam de `Twitter::Client` (`lib/twitter/client.rb:5`), que mantém as
credenciais (`access_token`, `access_token_secret`, `consumer_key`,
`consumer_secret`, `proxy`, `timeouts`) (`lib/twitter/client.rb:7`).

## Layout do diretório (níveis 1-2)

```
.
├── etc/                     # geração de ERD via Graphviz (etc/erd.rb)
├── examples/                # snippets de uso em Markdown
├── lib/
│   ├── twitter.rb           # entrypoint, requires globais
│   └── twitter/
│       ├── base.rb          # superclasse de objetos de domínio
│       ├── identity.rb      # Base + Equalizer por :id
│       ├── client.rb        # cliente abstrato (credenciais)
│       ├── entity/          # entidades inline em tweets
│       ├── geo/             # Point, Polygon
│       ├── media/           # Photo, Video, AnimatedGif, VideoInfo
│       ├── rest/            # cliente REST + 16 módulos por área da API
│       └── streaming/       # cliente streaming + parser de mensagens
├── spec/                    # RSpec + WebMock
└── twitter.gemspec
```

## Fluxo de uma requisição REST

1. Consumidor chama um método no `REST::Client` (ex.: `client.user("sferik")`)
   exposto via módulos incluídos em `Twitter::REST::API`
   (`lib/twitter/rest/api.rb:23-39`).
2. O módulo monta um `Twitter::REST::Request`
   (`lib/twitter/rest/request.rb:13`).
3. `Twitter::Headers` calcula o cabeçalho OAuth via `simple_oauth`, ou usa um
   bearer token se presente (`lib/twitter/headers.rb:36-45`).
4. `Request#perform` envia via `http` gem e converte chaves do JSON em símbolos
   (`lib/twitter/rest/request.rb:34-39`).
5. Códigos HTTP 4xx/5xx são mapeados para subclasses de `Twitter::Error`
   (`lib/twitter/error.rb:61-74`); mensagens específicas (`duplicate`,
   `already favorited`, etc.) são reclassificadas em `FORBIDDEN_MESSAGES`
   (`lib/twitter/error.rb:76-97`).
6. Em caso de sucesso, o corpo é construído em objetos de domínio (Tweet,
   User, etc.) — frequentemente através de `Cursor` para paginação
   (`lib/twitter/cursor.rb:6`).

## Fluxo de uma conexão Streaming

1. `Streaming::Client#filter|firehose|sample|user` faz `request(:verb, url)`
   (`lib/twitter/streaming/client.rb:40-93`).
2. `Streaming::Connection` abre TCP + SSL, envia o pedido e faz `IO.select`
   sobre o socket e um pipe de controle (`lib/twitter/streaming/connection.rb:16-32`).
3. Cada chunk é alimentado a `Streaming::Response`, que usa `Http::Parser`
   e `BufferedTokenizer` para separar linhas JSON
   (`lib/twitter/streaming/response.rb:11-33`).
4. Cada linha JSON passa por `Streaming::MessageParser.parse`, que escolhe o
   tipo de objeto (Tweet, Event, DirectMessage, FriendList, DeletedTweet,
   StallWarning) (`lib/twitter/streaming/message_parser.rb:10-27`).

## Camadas / contratos importantes

- **Objetos de domínio** estendem `Twitter::Base` (`lib/twitter/base.rb:8`),
  que adiciona `attr_reader` baseado em hash de atributos, geração de
  predicados `*?`, e suporte a `object_attr_reader` para conversão de
  sub-hashes em outros objetos do domínio.
- **`Twitter::Identity`** (`lib/twitter/identity.rb:5`) — extensão de `Base`
  que exige `:id` no construtor e mistura `Equalizer.new(:id)` para igualdade
  por ID.
- **`Twitter::Enumerable`** (`lib/twitter/enumerable.rb:2`) — paginação
  preguiçosa para `Cursor` e `SearchResults`, fazendo `fetch_next_page` até
  `finished?` ou `reached_limit?`.

## Dependências externas (gemspec)

`addressable`, `buftok`, `equalizer`, `http (~> 3.0)`, `http-form_data`,
`http_parser.rb`, `memoizable`, `multipart-post`, `naught`, `simple_oauth`
(`twitter.gemspec:5-14`). Ruby mínimo `>= 2.3` (`twitter.gemspec:25`).

## Lacunas conhecidas

- TBD: como o repositório `buzzmonitor/twitter` difere do upstream `sferik` /
  `LaercioSantana`? Não há changelog específico do fork.
- TBD: o endpoint de Streaming foi descontinuado pelo Twitter/X; quais módulos
  ainda funcionam contra a API atual?

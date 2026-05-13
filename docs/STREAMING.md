# Streaming

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Cliente para a Streaming API do Twitter (`https://stream.twitter.com:443`).
Abre uma conexão TCP/SSL persistente e entrega objetos Ruby ao bloco do
chamador conforme o servidor envia linhas JSON
(`lib/twitter/streaming/client.rb:38-90`).

## Superfície pública

- `Twitter::Streaming::Client` — herdada de `Twitter::Client`
  (`lib/twitter/streaming/client.rb:12`).
  - `#filter(options, &block)` — `POST /1.1/statuses/filter.json`
    (`lib/twitter/streaming/client.rb:40-42`).
  - `#firehose(options, &block)` — `GET /1.1/statuses/firehose.json` (requer
    permissão especial) (`lib/twitter/streaming/client.rb:50-52`).
  - `#sample(options, &block)` — `GET stream.twitter.com/1.1/statuses/sample.json`
    (`lib/twitter/streaming/client.rb:58-60`).
  - `#site(*follow, &block)` — `GET sitestream.twitter.com/1.1/site.json`
    (`lib/twitter/streaming/client.rb:75-79`).
  - `#user(options, &block)` — `GET userstream.twitter.com/1.1/user.json`
    (`lib/twitter/streaming/client.rb:92-94`).
  - `#before_request(&block)` — registra callback executado quando a conexão
    é estabelecida (`lib/twitter/streaming/client.rb:97-104`).
- `Twitter::Streaming::Connection` — socket TCP+SSL gerenciado via `IO.select`
  e um pipe de controle para interrupção (`lib/twitter/streaming/connection.rb:7`).
- `Twitter::Streaming::Response` — parser HTTP + tokenizer de linhas
  (`lib/twitter/streaming/response.rb:8`).
- `Twitter::Streaming::MessageParser.parse(data)` — função de despacho que
  decide o tipo de objeto a instanciar (`lib/twitter/streaming/message_parser.rb:10`).

## Tipos de mensagem emitidos

| Tipo | Critério no JSON | Classe |
|---|---|---|
| Tweet | `data[:id]` presente | `Twitter::Tweet` (`message_parser.rb:11`) |
| Event | `data[:event]` presente | `Twitter::Streaming::Event` (`message_parser.rb:13`) |
| DirectMessage | `data[:direct_message]` | `Twitter::DirectMessage` (`message_parser.rb:15`) |
| FriendList | `data[:friends]` | `Twitter::Streaming::FriendList` (`message_parser.rb:17`) |
| DeletedTweet | `data[:delete][:status]` | `Twitter::Streaming::DeletedTweet` (`message_parser.rb:19-21`) |
| StallWarning | `data[:warning]` | `Twitter::Streaming::StallWarning` (`message_parser.rb:22-23`) |

## Tipos auxiliares

- `Streaming::Event` (`lib/twitter/streaming/event.rb`) — wraps eventos como
  `follow`, `block`, etc. (~35 LoC).
- `Streaming::DeletedTweet` (`lib/twitter/streaming/deleted_tweet.rb`).
- `Streaming::FriendList` (`lib/twitter/streaming/friend_list.rb`).
- `Streaming::StallWarning` (`lib/twitter/streaming/stall_warning.rb`).

## Loop de leitura

`Connection#stream` (`lib/twitter/streaming/connection.rb:16-32`):

1. Abre socket (`connect`).
2. Cria `IO.pipe` para sinalizar desligamento via `@write_pipe`.
3. `loop` com `IO.select([read_pipe, client])`:
   - Se vier dado do cliente: `response << client.readpartial(1024)`.
   - Se vier dado do pipe: encerra o laço e fecha o socket.

`Response#on_body` usa `BufferedTokenizer.new("\r\n")` para separar linhas e
`JSON.parse(line, symbolize_names: true)` antes de invocar o bloco
(`lib/twitter/streaming/response.rb:29-33`).

## Invariantes

- Erros HTTP no handshake disparam imediatamente: `on_headers_complete`
  consulta `Twitter::Error::ERRORS[status_code]` e faz `raise`
  (`lib/twitter/streaming/response.rb:22-25`).
- Linhas vazias (keep-alive) são ignoradas (`response.rb:31`).
- `Connection` aceita injeção de `tcp_socket_class`/`ssl_socket_class` para
  testes (`lib/twitter/streaming/connection.rb:10-11`).

## Dependências

- `http/parser` (gem `http_parser.rb`) e `buftok`
  (`lib/twitter/streaming/connection.rb:1`, `lib/twitter/streaming/response.rb:1-2`).
- `openssl`, `resolv` (`lib/twitter/streaming/connection.rb:2-3`).
- `Twitter::Headers`, `Twitter::Arguments`, `Twitter::Utils`
  (`lib/twitter/streaming/client.rb:2-8`).

## Lacunas conhecidas

- TBD: a Streaming API do Twitter v1.1 foi descontinuada; este módulo ainda é
  utilizável no produto buzzmonitor? Se sim, contra qual host?
- TBD: o método `request` no `Streaming::Client` (chamado por `filter`,
  `firehose`, etc.) não foi auditado neste baseline — confirmar comportamento
  de reconexão e backoff.
- TBD: `before_request` é chamado apenas uma vez ou também em reconexões?

# Modelos de domínio

> **Baseline** — gerado automaticamente a partir do código em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como autoritativo.

## Propósito

Conjunto de classes de valor que envolvem os hashes JSON retornados pela API
do Twitter. Todas descendem (direta ou indiretamente) de `Twitter::Base`
(`lib/twitter/base.rb:8`) e expõem leitores tipados de atributos derivados do
hash `@attrs`.

## Hierarquia principal

```
Twitter::Base
├── Twitter::Identity  (exige :id, igualdade por id)
│   ├── BasicUser
│   │   └── User
│   ├── DirectMessage
│   ├── DirectMessageEvent
│   ├── List
│   ├── SavedSearch
│   └── Tweet
└── (objetos sem id obrigatório: Place, Profile, ProfileBanner,
    Configuration, Settings, OEmbed, RateLimit, Relationship,
    SourceUser, TargetUser, Trend, Suggestion, Metadata,
    Size, Entity, Geo, Media, Language, ...)
```

Origem: comparações dos `class X < Y` em `lib/twitter/*.rb` (ex.:
`lib/twitter/tweet.rb:6`, `lib/twitter/user.rb`, `lib/twitter/basic_user.rb`,
`lib/twitter/list.rb`, `lib/twitter/direct_message.rb`).

## Superfície de `Base`

- `attr_reader(*attrs)` — gera leitor e predicado `*?` para cada atributo a
  partir de `@attrs` (`lib/twitter/base.rb:22-29`).
- `predicate_attr_reader(*attrs)` — somente predicado, sem o leitor
  (`lib/twitter/base.rb:31-35`).
- `object_attr_reader(klass, key1, key2 = nil)` — leitura preguiçosa de um
  sub-hash convertido na classe nomeada (símbolo) através da fábrica
  `Twitter::<klass>` (`lib/twitter/base.rb:41-44`).
- `display_uri_attr_reader` (`lib/twitter/base.rb:46+`).
- Mixin com `Memoizable` (todos os atributos são memoizados) e `Forwardable`
  (`lib/twitter/base.rb:9-12`).

## Mixins importantes

- `Twitter::Creatable` — `created_at` (parse para `Time.utc`) e `created?`
  (`lib/twitter/creatable.rb:6-25`).
- `Twitter::Entities` — leitor das entidades (hashtags, urls, mentions, etc.)
  embutidas em tweets (`lib/twitter/entities.rb`).
- `Twitter::Enumerable` — paginação preguiçosa via `fetch_next_page` até
  `finished?` ou `reached_limit?` (`lib/twitter/enumerable.rb:6-18`).

## Tweet (`lib/twitter/tweet.rb`)

- Extende `Identity`, inclui `Creatable` e `Entities` (`tweet.rb:6-8`).
- Atributos diretos: `filter_level`, `in_reply_to_screen_name`, `lang`,
  `source`, `text`, `favorite_count`, `in_reply_to_status_id`, etc.
  (`tweet.rb:10-15`).
- Sub-objetos: `geo` (via `GeoFactory`), `metadata`, `place`,
  `retweeted_status` (também `Tweet`), `quoted_status`, `user`
  (`tweet.rb:16-23`).
- Predicados: `favorited?`, `possibly_sensitive?`, `retweeted?`, `truncated?`
  (`tweet.rb:29-30`).

## Coleções

- `Twitter::Cursor` — paginação cursored do Twitter (REST endpoints que usam
  `next_cursor`/`previous_cursor`) (`lib/twitter/cursor.rb:6`). Inclui
  `Twitter::Enumerable`.
- `Twitter::SearchResults` — paginação por `search_metadata`
  (`lib/twitter/search_results.rb`).
- `Twitter::GeoResults` (`lib/twitter/geo_results.rb`).
- `Twitter::TrendResults` (`lib/twitter/trend_results.rb`).

## Fábricas polimórficas

- `Twitter::Factory` (`lib/twitter/factory.rb`) — base que escolhe uma
  subclasse com base em um campo do hash.
- `Twitter::GeoFactory` — converte hashes com `:type` em `Geo::Point` ou
  `Geo::Polygon` (`lib/twitter/geo_factory.rb`).
- `Twitter::MediaFactory` — converte em `Media::Photo`, `Media::Video` ou
  `Media::AnimatedGif` (`lib/twitter/media_factory.rb`).

## Entidades inline (subdir `entity/`)

Pequenas classes que representam entidades anexadas a um tweet:

- `Twitter::Entity::Hashtag` (`lib/twitter/entity/hashtag.rb`).
- `Twitter::Entity::Symbol` (`lib/twitter/entity/symbol.rb`).
- `Twitter::Entity::URI` (`lib/twitter/entity/uri.rb`).
- `Twitter::Entity::UserMention` (`lib/twitter/entity/user_mention.rb`).

Cada arquivo tem ~10 linhas e expõe apenas `indices` e o(s) campo(s)
pertinente(s).

## Media (subdir `media/`)

- `Twitter::Media::Photo` (`lib/twitter/media/photo.rb`).
- `Twitter::Media::Video` + `Twitter::Media::VideoInfo`
  (`lib/twitter/media/video.rb`, `lib/twitter/media/video_info.rb`).
- `Twitter::Media::AnimatedGif` (`lib/twitter/media/animated_gif.rb`).

Instanciadas pela `MediaFactory`. Compartilham um shared example em
`spec/support/media_object_examples.rb`.

## Geo (subdir `geo/`)

- `Twitter::Geo::Point` (`lib/twitter/geo/point.rb`).
- `Twitter::Geo::Polygon` (`lib/twitter/geo/polygon.rb`).

## NullObject

`Twitter::NullObject` (`lib/twitter/null_object.rb`) — usa a gem `naught`
para devolver um stub silencioso quando um sub-objeto está ausente.

## Invariantes visíveis

- `Identity#initialize` exige `:id` e lança `KeyError` se ausente
  (`lib/twitter/identity.rb:14-16`).
- `Creatable#created_at` retorna `nil` quando `:created_at` é `nil`; caso
  contrário converte para `Time.utc` e memoíza
  (`lib/twitter/creatable.rb:10-15`).
- `Base#attr_reader` gera predicados que retornam `true`/`false` baseados na
  presença + truthiness do atributo (`lib/twitter/base.rb` — TBD: confirmar
  método `define_predicate_method`).
- Memoizable significa que mutações em `@attrs` após a primeira leitura de um
  atributo não se propagam — objetos são efetivamente imutáveis após uso.

## Lacunas conhecidas

- TBD: a hierarquia `BasicUser → User` (e o motivo da separação) não está
  documentada em comentário; confirmar diferenças de campos.
- TBD: o ERD em `etc/erd.svg` é regenerado por `rake erd` — está atualizado
  com o estado atual do código?
- TBD: `DirectMessageEvent` (novo modelo do Twitter API) vs. `DirectMessage`
  (legado) — qual módulo REST emite cada um?

# Awesome Pokémon APIs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> APIs, SDKs, datasets, and developer tools for building Pokémon applications.

Pokémon developer resources are spread across video games, the trading card game, Pokémon GO, battle simulation, sprites, and static datasets. This list organizes the most useful projects by what you are trying to build, with maintenance and deprecation notes where they matter.

This is an unofficial community list. Pokémon and all respective names are trademarks of Nintendo, Creatures Inc., and GAME FREAK inc. Always check each project's license, terms, rate limits, and asset-use rules before using it in production.

## Contents

- [Choosing an API](#choosing-an-api)
- [APIs](#apis)
- [SDKs and libraries](#sdks-and-libraries)
- [Datasets and assets](#datasets-and-assets)
- [Engines and developer tools](#engines-and-developer-tools)
- [MCP servers](#mcp-servers)
- [Example applications](#example-applications)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## Choosing an API

- **Video game data:** start with [PokéAPI](https://pokeapi.co/). It covers Pokémon, moves, abilities, items, locations, evolutions, and more, but it does not provide trading card data.
- **Trading card data:** start with [TCGdex](https://tcgdex.dev/). It provides multilingual REST and GraphQL APIs, card images, sets, series, and SDKs.
- **Brazilian market prices and marketplace integration:** use the [Jornada Games API](https://docs.jornadagames.com/pages/start/welcome) for its Pokémon TCG catalog, BRL market prices, seller listings, and sale webhooks. An API key is required; a free plan is available.
- **Legacy trading card integrations:** the [Pokémon TCG API](https://pokemontcg.io/) is deprecated. New registrations are closed, and existing API keys are scheduled to stop working on March 1, 2027.
- **Offline or self-hosted data:** use one of the [datasets](#datasets-and-assets) below instead of depending on a hosted API.
- **International card prices:** compare [PokéWallet](https://pokewallet.io/api-docs), [JustTCG](https://www.justtcg.com/pricing), and [Scrydex](https://scrydex.com/docs); all require an API key and have different free or paid limits.
- **Tournament and metagame data:** use the [Limitless TCG API](https://docs.limitlesstcg.com/developer.html) for tournaments, standings, decklists, matches, and webhooks.
- **Pokémon GO:** use the [Pokémon GO API](https://pokemon-go-api.github.io/pokemon-go-api/) for static Pokédex, raid, quest, and type data, or [PvPoke](https://github.com/pvpoke/pvpoke) for PvP rankings and simulation.
- **Battle simulation:** use [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) for a complete simulator or [`pkmn/engine`](https://github.com/pkmn/engine) for a minimal performance-focused engine.

## APIs

- [CardSight AI](https://cardsight.ai/for-developers) - Commercial card recognition API with catalog, pricing, OpenAPI, SDKs, and an MCP endpoint. API key required; free tier available.
- [Favware GraphQL Pokémon](https://github.com/favware/graphql-pokemon) - Hosted GraphQL API with extensive Pokémon data, sprites, learnsets, evolutions, and TypeScript types. No API key required.
- [GraphQL Pokémon](https://github.com/lucasbento/graphql-pokemon) - GraphQL API for Pokémon information. Last updated in 2022, so verify the hosted endpoint before depending on it.
- [Jornada Games API](https://docs.jornadagames.com/pages/start/welcome) - Brazilian TCG marketplace API for the Pokémon catalog, BRL market prices, seller listings, and signed sale webhooks. API key required; free plan available.
- [JustTCG](https://www.justtcg.com/pricing) - Commercial API for TCG prices by condition and printing, price history, and batch lookups. API key required; free tier available for non-commercial use.
- [Limitless TCG API](https://docs.limitlesstcg.com/developer.html) - Tournament, standings, decklist, match, and webhook data for competitive Pokémon TCG and VGC. Most endpoints do not require an API key.
- [PokéAPI](https://pokeapi.co/) - REST API for Pokémon video game data, including Pokémon, moves, abilities, items, locations, and evolutions. Source code: [PokeAPI/pokeapi](https://github.com/PokeAPI/pokeapi).
- [PokéBattler](https://www.pokebattler.com/developers) - Public Pokémon GO API for raid counters, battle simulation, Pokédex, and move data, with an MCP server for AI assistants.
- [Pokémon GO API](https://pokemon-go-api.github.io/pokemon-go-api/) - Unofficial static JSON API for Pokémon GO Pokédex, raid bosses, quests, and types. No authentication or license stated.
- [Pokémon TCG API](https://pokemontcg.io/) - REST API for Pokémon trading cards and sets. Deprecated: new registrations are closed and existing keys are scheduled to stop working on March 1, 2027.
- [PokéWallet](https://pokewallet.io/api-docs) - REST API for Pokémon cards, sets, images, TCGplayer USD prices, and Cardmarket EUR prices. API key required; free tier available.
- [Scrydex](https://scrydex.com/docs) - Commercial successor to the Pokémon TCG API with card metadata, raw and graded prices, population data, webhooks, and image recognition. API key required.
- [TCGdex](https://tcgdex.dev/) - Multilingual Pokémon TCG API with REST and GraphQL access to cards, sets, and series. Example endpoint: [`https://api.tcgdex.net/v2/en/sets`](https://api.tcgdex.net/v2/en/sets).
- [Ximilar Collectibles Recognition](https://www.ximilar.com/blog/how-to-scan-and-identify-your-trading-cards-with-ximilar-ai/) - Commercial visual recognition API for trading cards, including Pokémon cards and graded slabs. API token and paid plan required.

## SDKs and libraries

### PokéAPI clients

- [aiopokeapi](https://github.com/beastmatser/aiopokeapi) - Asynchronous Python wrapper for PokéAPI with caching.
- [PokéAPI Go](https://github.com/mtslzr/pokeapi-go) - Go wrapper for PokéAPI v2 with automatic caching. Last updated in 2024.
- [PokéAPI JS Wrapper](https://github.com/PokeAPI/pokeapi-js-wrapper) - Official browser wrapper for PokéAPI with asynchronous requests and built-in caching for data and images.
- [Pokébase](https://github.com/PokeAPI/pokebase) - Python 3 wrapper for PokéAPI v2.
- [Pokédex Promise v2](https://github.com/PokeAPI/pokedex-promise-v2) - Promise-based Node.js and TypeScript wrapper for PokéAPI v2.
- [PokeApiNet](https://github.com/jtwotimes/PokeApiNet) - .NET client for PokéAPI with caching, published on NuGet.
- [PokeKotlin](https://github.com/PokeAPI/pokekotlin) - Official Kotlin Multiplatform PokéAPI client for JVM, Android, JS, Wasm, and Native, also usable from Java.
- [Pokenode-ts](https://github.com/Gabb-c/pokenode-ts) - Typed TypeScript PokéAPI client with zero runtime dependencies, caching, type-chart effectiveness, and sprite URL helpers.
- [PokemonAPI for Swift](https://github.com/kinkofer/PokemonAPI) - Native Swift PokéAPI wrapper with no third-party dependencies, available through Swift Package Manager and CocoaPods.
- [Rustemon](https://github.com/mlemesle/rustemon) - Rust wrapper covering the full PokéAPI REST v2, with asynchronous endpoints and configurable caching.

### TCG clients

- [Pokémon TCG SDK for C#](https://github.com/PokemonTCG/pokemon-tcg-sdk-csharp) - Official C# SDK for the deprecated Pokémon TCG API.
- [Pokémon TCG SDK for Dart](https://github.com/PokemonTCG/pokemon-tcg-sdk-dart) - Official Dart and Flutter SDK for the deprecated Pokémon TCG API.
- [Pokémon TCG SDK for Go](https://github.com/PokemonTCG/pokemon-tcg-sdk-go-v2) - Official Go SDK for the deprecated Pokémon TCG API.
- [Pokémon TCG SDK for JavaScript](https://github.com/PokemonTCG/pokemon-tcg-sdk-javascript) - JavaScript SDK for the deprecated Pokémon TCG API. Last updated in 2021.
- [Pokémon TCG SDK for Kotlin](https://github.com/PokemonTCG/pokemon-tcg-sdk-kotlin) - Official Kotlin SDK for the deprecated Pokémon TCG API. Last updated in 2022.
- [Pokémon TCG SDK for PHP](https://github.com/PokemonTCG/pokemon-tcg-sdk-php) - Official PHP SDK for the deprecated Pokémon TCG API. Last updated in 2021.
- [Pokémon TCG SDK for Python](https://github.com/PokemonTCG/pokemon-tcg-sdk-python) - Python SDK for the deprecated Pokémon TCG API.
- [Pokémon TCG SDK for Ruby](https://github.com/PokemonTCG/pokemon-tcg-sdk-ruby) - Official Ruby SDK for the deprecated Pokémon TCG API.
- [Pokémon TCG SDK for TypeScript](https://github.com/PokemonTCG/pokemon-tcg-sdk-typescript) - Official TypeScript SDK for the deprecated Pokémon TCG API. Last updated in 2022 and no license detected.
- [TCGdex Java/Kotlin SDK](https://github.com/tcgdex/java-sdk) - Java and Kotlin SDK for the TCGdex API.
- [TCGdex JavaScript/TypeScript SDK](https://github.com/tcgdex/javascript-sdk) - JavaScript and TypeScript SDK for the TCGdex API.
- [TCGdex PHP SDK](https://github.com/tcgdex/php-sdk) - PHP SDK for the TCGdex API.
- [TCGdex Python SDK](https://github.com/tcgdex/python-sdk) - Python SDK for the TCGdex API.
- [TCGdex Rust SDK](https://github.com/tcgdex/rust-sdk) - Rust SDK for the TCGdex API.

### Battle and competitive libraries

- [`@pkmn/ps`](https://github.com/pkmn/ps) - Modular Pokémon Showdown packages for dex data, sets, simulation, and protocol handling.
- [`@pkmn/randbats`](https://github.com/pkmn/randbats) - Pokémon Showdown Random Battle sets as a package.
- [`@pkmn/smogon`](https://github.com/pkmn/smogon) - Wrapper around Smogon analyses, movesets, sample teams, and usage statistics. Smogon does not provide an official third-party API, so endpoints may change.
- [`@smogon/calc`](https://github.com/smogon/damage-calc) - Official Pokémon Showdown damage calculator library covering all generations.
- [poke-env](https://github.com/hsahovic/poke-env) - Python interface for building rule-based and reinforcement-learning agents on Pokémon Showdown.
- [Pokémon](https://github.com/sindresorhus/pokemon) - JavaScript package for getting Pokémon names in multiple languages.

## Datasets and assets

- [Cardmarket Price Guide and Product Catalogue](https://news.cardmarket.com/en/Magic/were-making-the-price-guide-and-product-catalogue-available-for-download) - Official daily JSON downloads for Cardmarket prices and product catalogues, including Pokémon as game 6. No API key required.
- [PokéAPI Data](https://github.com/PokeAPI/api-data) - Static JSON snapshot of PokéAPI data with a JSON Schema, for offline or self-hosted use.
- [PokéAPI Cries](https://github.com/PokeAPI/cries) - Pokémon cry sound files used by PokéAPI. No clear license stated.
- [PokéAPI Sprites](https://github.com/PokeAPI/sprites) - Repository of Pokémon sprites used by PokéAPI.
- [PokéSprite](https://github.com/msikma/pokesprite) - Box and inventory sprites from the core series games, with JSON metadata and a spritesheet for programmatic use.
- [Pokémon Data](https://github.com/kotofurumiya/pokemon_data) - JSON dataset containing data for all Pokémon, primarily documented in Japanese. Last updated in 2023.
- [Pokémon GO Assets](https://github.com/PokeMiners/pogo_assets) - Mined Pokémon GO assets, including sprites, sound files, translations, and 3D assets. No license stated.
- [Pokémon JSON](https://github.com/fanzeyi/pokemon.json) - JSON dataset of Pokémon data. Archived in 2020; useful as a historical or educational dataset, not as a current source.
- [Pokémon TCG Data](https://github.com/PokemonTCG/pokemon-tcg-data) - JSON data behind the Pokémon TCG API, organized by set.
- [Pokémon TCG Pocket Cards](https://github.com/PocketDecks/pokemon-tcg-pocket-cards) - Versioned Pokémon TCG Pocket card data as JSON and npm packages for collection trackers, deck builders, and simulators.
- [Pokémon TCG Pocket Database](https://github.com/flibustier/pokemon-tcg-pocket-database) - Pokémon TCG Pocket cards, sets, rarities, and pull rates as JSON, usable through npm, raw GitHub URLs, or a CDN.
- [TCGdex Cards Database](https://github.com/tcgdex/cards-database) - Multilingual Pokémon TCG card database behind the TCGdex API.
- [veekun Pokédex](https://github.com/veekun/pokedex) - Comprehensive Pokémon database and Python library that historically underpinned much community game data. Last updated in 2022.

## Engines and developer tools

- [`pkmn/engine`](https://github.com/pkmn/engine) - Minimal, complete Pokémon battle simulation engine written in Zig and optimized for performance.
- [`pkmn/stats`](https://github.com/pkmn/stats) - Pokémon Showdown battle log processing and usage statistics generation.
- [NCP VGC Damage Calculator](https://github.com/nerd-of-now/NCP-VGC-Damage-Calculator) - Damage calculator focused on the official VGC format, with tournament sets.
- [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) - Pokémon battle simulator and the codebase behind Pokémon Showdown.
- [Pokémon Team Planner](https://github.com/richi3f/pokemon-team-planner) - Non-competitive team planner for the core series games, with type coverage analysis.
- [pret/pokecrystal](https://github.com/pret/pokecrystal) - Disassembly of Pokémon Crystal.
- [pret/pokeemerald](https://github.com/pret/pokeemerald) - Decompilation of Pokémon Emerald.
- [pret/pokered](https://github.com/pret/pokered) - Disassembly of Pokémon Red and Blue.
- [pret/poketcg](https://github.com/pret/poketcg) - Disassembly of the Pokémon Trading Card Game for Game Boy Color.
- [PvPoke](https://github.com/pvpoke/pvpoke) - Open-source Pokémon GO PvP battle simulator, rankings, and team builder with reusable GameMaster and rankings JSON.

## MCP servers

- [Jornada Games MCP](https://mcp.jornadagames.com/) - Official hosted MCP server for the Jornada Games catalog, Brazilian market prices, and card recognition by photo. OAuth or API key required.
- [VGC MCP](https://github.com/MSS23/vgc-mcp) - Community MCP server for VGC damage calculations, spreads, speed tiers, team checks, and metagame data. New project; verify results before tournament use.

## Example applications

- [Bindarr](https://github.com/thenotoriousjeremy/bindarr) - Self-hosted trading card collection manager supporting Pokémon and other TCGs, with camera scanning, prices, binders, and decks.
- [PokéCollector](https://github.com/Git-Romer/pokecollector) - Self-hosted Pokémon TCG collection manager with TCGdex sync, Cardmarket and TCGplayer prices, binders, wishlists, and exports.
- [Pokémon TCG Exchange](https://github.com/flibustier/pokemon-tcg-exchange) - Open-source web application for exchanging Pokémon TCG Pocket cards.

## Related lists

- [Awesome Pokémon](https://github.com/tobiasbueschel/awesome-pokemon) - Curated list of Pokémon and Pokémon GO resources, tools, and projects.
- [Awesome Pokémon GO](https://github.com/pogodevorg/awesome-pokemongo) - List of Pokémon GO frameworks, libraries, software, and resources. Last updated in 2017, so many links may be outdated.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) before opening a pull request.

Projects should be useful to developers, publicly accessible, and described accurately. Archived, deprecated, or unmaintained projects may be included when they remain historically or practically useful, but their status must be stated clearly.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.

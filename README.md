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
- [Example applications](#example-applications)
- [Related lists](#related-lists)
- [Contributing](#contributing)

## Choosing an API

- **Video game data:** start with [PokéAPI](https://pokeapi.co/). It covers Pokémon, moves, abilities, items, locations, evolutions, and more, but it does not provide trading card data.
- **Trading card data:** start with [TCGdex](https://tcgdex.dev/). It provides multilingual REST and GraphQL APIs, card images, sets, series, and SDKs.
- **Brazilian market prices and marketplace integration:** use the [Jornada Games API](https://docs.jornadagames.com/pages/start/welcome) for its Pokémon TCG catalog, BRL market prices, seller listings, and sale webhooks. An API key is required; a free plan is available.
- **Legacy trading card integrations:** the [Pokémon TCG API](https://pokemontcg.io/) is deprecated. New registrations are closed, and existing API keys are scheduled to stop working on March 1, 2027.
- **Offline or self-hosted data:** use one of the [datasets](#datasets-and-assets) below instead of depending on a hosted API.
- **Battle simulation:** use [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) for a complete simulator or [`pkmn/engine`](https://github.com/pkmn/engine) for a minimal performance-focused engine.

## APIs

- [GraphQL Pokémon](https://github.com/lucasbento/graphql-pokemon) - GraphQL API for Pokémon information. Last updated in 2022, so verify the hosted endpoint before depending on it.
- [Jornada Games API](https://docs.jornadagames.com/pages/start/welcome) - Brazilian TCG marketplace API for the Pokémon catalog, BRL market prices, seller listings, and signed sale webhooks. API key required; free plan available.
- [PokéAPI](https://pokeapi.co/) - REST API for Pokémon video game data, including Pokémon, moves, abilities, items, locations, and evolutions. Source code: [PokeAPI/pokeapi](https://github.com/PokeAPI/pokeapi).
- [Pokémon TCG API](https://pokemontcg.io/) - REST API for Pokémon trading cards and sets. Deprecated: new registrations are closed and existing keys are scheduled to stop working on March 1, 2027.
- [TCGdex](https://tcgdex.dev/) - Multilingual Pokémon TCG API with REST and GraphQL access to cards, sets, and series. Example endpoint: [`https://api.tcgdex.net/v2/en/sets`](https://api.tcgdex.net/v2/en/sets).

## SDKs and libraries

- [Pokébase](https://github.com/PokeAPI/pokebase) - Python 3 wrapper for PokéAPI v2.
- [Pokédex Promise v2](https://github.com/PokeAPI/pokedex-promise-v2) - Promise-based Node.js and TypeScript wrapper for PokéAPI v2.
- [Pokémon](https://github.com/sindresorhus/pokemon) - JavaScript package for getting Pokémon names in multiple languages.
- [Pokémon TCG SDK for JavaScript](https://github.com/PokemonTCG/pokemon-tcg-sdk-javascript) - JavaScript SDK for the deprecated Pokémon TCG API. Last updated in 2021.
- [Pokémon TCG SDK for Python](https://github.com/PokemonTCG/pokemon-tcg-sdk-python) - Python SDK for the deprecated Pokémon TCG API.
- [TCGdex Java/Kotlin SDK](https://github.com/tcgdex/java-sdk) - Java and Kotlin SDK for the TCGdex API.
- [TCGdex JavaScript/TypeScript SDK](https://github.com/tcgdex/javascript-sdk) - JavaScript and TypeScript SDK for the TCGdex API.
- [TCGdex PHP SDK](https://github.com/tcgdex/php-sdk) - PHP SDK for the TCGdex API.
- [TCGdex Python SDK](https://github.com/tcgdex/python-sdk) - Python SDK for the TCGdex API.
- [TCGdex Rust SDK](https://github.com/tcgdex/rust-sdk) - Rust SDK for the TCGdex API.

## Datasets and assets

- [PokéAPI Sprites](https://github.com/PokeAPI/sprites) - Repository of Pokémon sprites used by PokéAPI.
- [Pokémon Data](https://github.com/kotofurumiya/pokemon_data) - JSON dataset containing data for all Pokémon, primarily documented in Japanese. Last updated in 2023.
- [Pokémon JSON](https://github.com/fanzeyi/pokemon.json) - JSON dataset of Pokémon data. Archived in 2020; useful as a historical or educational dataset, not as a current source.
- [Pokémon TCG Data](https://github.com/PokemonTCG/pokemon-tcg-data) - JSON data behind the Pokémon TCG API, organized by set.
- [TCGdex Cards Database](https://github.com/tcgdex/cards-database) - Multilingual Pokémon TCG card database behind the TCGdex API.

## Engines and developer tools

- [`pkmn/engine`](https://github.com/pkmn/engine) - Minimal, complete Pokémon battle simulation engine written in Zig and optimized for performance.
- [Pokémon Showdown](https://github.com/smogon/pokemon-showdown) - Pokémon battle simulator and the codebase behind Pokémon Showdown.
- [pret/poketcg](https://github.com/pret/poketcg) - Disassembly of the Pokémon Trading Card Game for Game Boy Color.

## Example applications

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

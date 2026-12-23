# LisekMovie-plugin-omdb

OMDb metadata provider extension for [LisekMovie](https://github.com/LisekMovieApp/LisekMovie-app), the self-hosted video-on-demand server.

| | |
|---|---|
| Provider key | `omdb` |
| Covers | Movies, series |
| Status | Basic: works, no pictures of seasons (OMDb has none) |
| API key | Required: free key (1,000 requests a day) from https://www.omdbapi.com/apikey.aspx |
| Fix match ids | `tt0133093` and IMDb links (ids are IMDb ids) |

## What it does

IMDb data: search by title and year, lookup by IMDb id with plot, genres, runtime, IMDb rating, US certification and poster; episode titles, dates and ratings of a season. English only.

Extra data for later (`item_external_metadata`): `ratings` (IMDb votes, Rotten Tomatoes, Metacritic), `staff`, `facts`, all in the same request.

What every plugin can and cannot do: [docs/WTYCZKI_STAN.md](docs/WTYCZKI_STAN.md) (Polish).

## Terms of the source

CC BY-NC 4.0, not affiliated with IMDb ([omdbapi.com](https://www.omdbapi.com)). A spent daily limit pauses the plugin for an hour instead of being reported as a wrong key.

## How it plugs in

The crate implements `lisek_plugin_api::MetadataProvider` and is compiled into `lisek-server` as a Cargo path dependency; there is no runtime plugin loading. Clone it **next to** `LisekMovie-app`:

```
LisekMovie/
  LisekMovie-app/
  LisekMovie-plugin-omdb/
  ...
```

The server lists the provider under **Admin → Plugins**. Turn it on, add the key if it needs one, test the connection, and set its priority, globally or per library. A plugin that is off makes no requests.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo deny check licenses sources bans
```

Tests run against a local mock server; nothing calls the real service.

## License

[MIT](LICENSE), like LisekMovie itself.

# homebrew-quark

The Homebrew tap of [`quark`](https://github.com/breezyindustries/quark), the command for a Quark
cluster, and [`kvz`](https://github.com/breezyindustries/kvz), native macOS Kubernetes.

```sh
brew install breezyindustries/quark/quark
brew install breezyindustries/quark/kvz
```

Installed this way, `quark` keeps itself up to date through Homebrew: it looks for a newer
release once a day, and `quark update` looks now. Upgrade `kvz` with `brew upgrade kvz`. It needs an
Apple Silicon Mac on macOS 26 or later.

Each release of either project writes its formula, and this repository fetches it every hour. A
change made to a formula here is lost with the next release, so change its template instead:

| Formula | Template | Fetched by |
|---|---|---|
| `Formula/quark.rb` | `deploy/homebrew/quark.rb.in` in quark's repository | [`update.yml`](.github/workflows/update.yml) |
| `Formula/kvz.rb` | `packaging/homebrew/kvz.rb.tmpl` in kvz's repository | [`update-kvz.yml`](.github/workflows/update-kvz.yml) |

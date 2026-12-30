<p align="center">
  <a href="https://hexdocs.pm/neo_faker" target="_blank">
    <img src="./priv/assets/logo/full_logo.svg" width="300" alt="NeoFaker Logo">
  </a>
</p>

# NeoFaker

[![Hex.pm Version](https://img.shields.io/hexpm/v/neo_faker)](https://hex.pm/packages/neo_faker)
[![Hex.pm Downloads](https://img.shields.io/hexpm/dt/neo_faker)](https://hex.pm/packages/neo_faker)
[![Elixir CI](https://github.com/muzhawir/neo_faker/actions/workflows/build.yml/badge.svg)](https://github.com/muzhawir/neo_faker/actions/workflows/build.yml)

NeoFaker generates realistic fake data for Elixir tests, database seeds, and local development.

## Requirements

- **Erlang**: `27.0` or newer
- **Elixir**: `1.18` or newer

## Installation

Add NeoFaker to your `mix.exs` dependencies:

```elixir
def deps do
  [
    {:neo_faker, "~> 0.16.0", only: [:dev, :test]}
  ]
end
```

Then run `mix deps.get`.

See the [Getting Started Guide](https://hexdocs.pm/neo_faker/getting-started.html) for the full
setup walkthrough, including test-suite configuration.

## Features

- **Broad set of domains:** generators for people, addresses, internet data, dates and times,
  lorem ipsum, colors, cryptography, HTTP headers, and more. See the
  [Cheatsheet](https://hexdocs.pm/neo_faker/cheat.html) for every function.
- **Locale-aware:** English (US) (`:en_us`, backed by `:default`) and Indonesian (`:id_id`),
  selectable per call, per process, or application-wide, with per-file fallback to `:default`.
  See [Locales](https://hexdocs.pm/neo_faker/locales.html).
- **Safe in concurrent tests:** locale overrides are stored in the process dictionary, so
  `async: true` tests never interfere with each other.
- **Locale-exclusive generators:** country-specific data under `NeoFaker.Locales`, such as
  `NeoFaker.Locales.IdId.Person.nik/0` and `NeoFaker.Locales.EnUs.Person.ssn/0`.
- **Validated options:** functions validate keyword-list options with
  [`NimbleOptions`](https://hexdocs.pm/nimble_options), raising clear errors for unknown or
  invalid values.
- **Reproducible output:** `NeoFaker.seed/1` pins the random number generator for the calling
  process.

## Configuration

Set a default locale in `config/config.exs`:

```elixir
config :neo_faker, locale: :default
```

If a data file is missing for the active locale, NeoFaker falls back to `:default` (generic
English (US) data) for that file. `NeoFaker.Locale.set/1` changes the locale for the current
process only. It never modifies the application configuration, so it is safe to use inside
`async: true` tests without affecting other tests.

### Using with Phoenix Framework

For a Phoenix app, set the locale in `config/dev.exs` and `config/test.exs` instead of the
top-level `config.exs`. Then call `NeoFaker.start()` in `test/test_helper.exs`.

If you also use NeoFaker inside `test/support/factory.ex` to build fake `Ecto.Schema` structs for
your tests, see the [Ecto Test Factories](https://hexdocs.pm/neo_faker/ecto-integration.html)
guide. It covers wiring NeoFaker into the factory pattern from Ecto's own docs, and how to keep
factory-generated values unique where your schema requires it.

## Usage

Every function lives under a domain module such as `NeoFaker.Person`, `NeoFaker.Internet`, or
`NeoFaker.Date`. There is no single catch-all module. The examples are ordered from general
English data to locale overrides and locale-exclusive generators:

```elixir
iex> NeoFaker.Person.full_name()
"Abigail Bethany Crawford"

iex> NeoFaker.Person.full_name(middle_name: false)
"José Valim"

iex> NeoFaker.Internet.email()
"abigail.crawford@kappa.com"

iex> NeoFaker.Internet.email(domain_type: :custom, domain_name: "example.com")
"vadim.geiger@example.com"

iex> NeoFaker.Date.past(30)
~D[2026-12-15]

iex> NeoFaker.Color.hex(format: :eight_digit)
"#E0F275AA"

iex> NeoFaker.Person.full_name(sex: :male, locale: :id_id, middle_name: false)
"Muzhawir Amri"

iex> NeoFaker.Address.city(locale: :id_id)
"Palu"

iex> NeoFaker.Locales.IdId.Person.nik()
"8842484508847507"

iex> NeoFaker.Locales.EnUs.Person.ssn()
"488-23-0686"
```

Most functions accept a keyword list of options to control the output shape. Invalid options
raise `NimbleOptions.ValidationError`. Check each function's documentation for its supported
options, or use the [Cheatsheet](https://hexdocs.pm/neo_faker/cheat.html) for a quick reference.

### Reproducible output

Values are drawn from Erlang's `:rand` module, whose state is kept per process. Call
`NeoFaker.seed/1` at the start of a test or script to reproduce the same sequence of values:

```elixir
setup do
  NeoFaker.seed(12_345)
end
```

Seeding affects only the calling process. `NeoFaker.Crypto.token/2` is the one exception: it
always uses cryptographically strong random bytes, which cannot be seeded.

## Documentation

- [Getting Started](https://hexdocs.pm/neo_faker/getting-started.html): installation, configuration, and first steps.
- [Locales](https://hexdocs.pm/neo_faker/locales.html): supported locales and how the active locale is resolved.
- [Ecto Test Factories](https://hexdocs.pm/neo_faker/ecto-integration.html): using NeoFaker in an Ecto factory module.
- [Cheatsheet](https://hexdocs.pm/neo_faker/cheat.html) and [Locale Cheatsheet](https://hexdocs.pm/neo_faker/locale-cheat.html): every generator on one page.
- [Architecture](https://hexdocs.pm/neo_faker/architecture.html): how NeoFaker is structured internally, for contributors.
- [API Reference](https://hexdocs.pm/neo_faker/api-reference.html): full module and function documentation.
- [Adding a Locale](https://hexdocs.pm/neo_faker/adding-a-locale.html): how to contribute a new locale.
- [Changelog](https://hexdocs.pm/neo_faker/changelog.html): release history.

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/muzhawir/neo_faker). To add
a locale, follow the [Adding a Locale](https://hexdocs.pm/neo_faker/adding-a-locale.html) guide.

Before opening a pull request, run the same checks as CI:

```sh
mix format --check-formatted
mix credo --strict
mix docs.cheatsheet --check
mix test --cover
mix dialyzer
```

## License

Licensed under the [MIT License](https://github.com/muzhawir/neo_faker/blob/main/LICENSE.md).

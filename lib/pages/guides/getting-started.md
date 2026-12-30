# Getting Started

[![Hex.pm Version](https://img.shields.io/hexpm/v/neo_faker)](https://hex.pm/packages/neo_faker)
[![Hex.pm Downloads](https://img.shields.io/hexpm/dt/neo_faker)](https://hex.pm/packages/neo_faker)
[![Elixir CI](https://github.com/muzhawir/neo_faker/actions/workflows/build.yml/badge.svg)](https://github.com/muzhawir/neo_faker/actions/workflows/build.yml)

NeoFaker is a fake data generator for Elixir tests and development environments.

## Requirements

- **Erlang**: `27.0` or newer
- **Elixir**: `1.18` or newer

## Installation

Add NeoFaker to your `mix.exs` dependencies:

```elixir
def deps do
  [
    {:neo_faker, "~> 0.15.0", only: [:dev, :test]}
  ]
end
```

Then fetch the dependency:

```sh
mix deps.get
```

## Configuration

Set the default locale in `config/config.exs`:

```elixir
config :neo_faker, locale: :default
```

If a data file is missing for the active locale, NeoFaker falls back to `:default` (generic
English (US) data) for that file. See [supported locales](https://hexdocs.pm/neo_faker/locales.html)
for the full list.

`NeoFaker.Locale.set/1` changes the locale for the calling process only. It never touches
`config :neo_faker, locale: ...`, so other processes, including concurrent `async: true` tests,
keep using their own locale. Use it for a quick script or a single test. Use `config` for a
locale that should apply to the whole application.

### Phoenix Projects

For [Phoenix](https://hexdocs.pm/phoenix) apps, set the locale in `config/dev.exs` or
`config/test.exs` instead. In `test/test_helper.exs`, add:

```elixir
ExUnit.start()
NeoFaker.start()
```

If you use NeoFaker inside a `test/support/factory.ex` module to build fake `Ecto.Schema` structs
for your tests, see [Ecto Test Factories](ecto-integration.html). It covers wiring NeoFaker into
the factory pattern from Ecto's own guide, and how to keep factory-generated values unique where
your schema requires it.

## Usage

Every function lives under a domain module such as `NeoFaker.Person`, `NeoFaker.Internet`, or
`NeoFaker.Date`. There is no single catch-all module. The examples below are ordered from
general English data to locale overrides and locale-exclusive generators:

```elixir
iex> NeoFaker.Person.full_name()
"Abigail Bethany Crawford"

iex> NeoFaker.Person.full_name(middle_name: false)
"José Valim"

iex> NeoFaker.Internet.email()
"sierra-harvey@imaginary.qpon"

iex> NeoFaker.Internet.email(domain_type: :custom, domain_name: "example.com")
"vadim.geiger@example.com"

iex> NeoFaker.Date.past(30)
~D[2026-12-15]

iex> NeoFaker.Color.hex(format: :eight_digit)
"#E0F275AA"

iex> NeoFaker.Person.full_name(sex: :male, locale: :id_id, middle_name: false)
"Muzhawir Amri"

iex> NeoFaker.Address.city(locale: :id_id)
"Sigi"

iex> NeoFaker.Locales.IdId.Person.nik()
"8842484508847507"

iex> NeoFaker.Locales.EnUs.Person.ssn()
"488-23-0686"
```

Most functions accept a keyword list of options to control the output shape. Check each
function's own documentation for the options it supports, or use the
[Cheat Sheet](https://hexdocs.pm/neo_faker/cheat.html) for a quick reference.

## Reproducible output

NeoFaker draws values via `Enum.random/1` and `:rand.uniform/1`, both backed by `:rand`, whose
state is kept per process. Call `NeoFaker.seed/1` at the start of a test or script to reproduce
the same sequence of values:

```elixir
setup do
  NeoFaker.seed(12_345)
end
```

Cryptographic values from `NeoFaker.Crypto` use `:crypto.strong_rand_bytes/1` and cannot be
seeded.

## Next steps

- [Cheat Sheet](https://hexdocs.pm/neo_faker/cheat.html), a one-page reference of every
  domain generator function with examples, grouped by domain.
- [Locale Cheat Sheet](https://hexdocs.pm/neo_faker/locale-cheat.html), the same kind of
  reference for locale-exclusive generators, grouped by locale.
- [Supported Locales](https://hexdocs.pm/neo_faker/locales.html), covering the list of
  available locales and how locale resolution works across processes, config, and per-call
  overrides.
- [Ecto Test Factories](https://hexdocs.pm/neo_faker/ecto-integration.html), for wiring
  NeoFaker into a `test/support/factory.ex` module for `Ecto.Schema`-based tests.
- [Architecture](https://hexdocs.pm/neo_faker/architecture.html), how NeoFaker is structured
  internally, for contributors.
- [Adding a Locale](https://hexdocs.pm/neo_faker/adding-a-locale.html), a contributor guide for
  submitting a new locale as a pull request.
- [API Reference](https://hexdocs.pm/neo_faker/api-reference.html), the full module and
  function documentation.

## License

Licensed under the [MIT License](https://github.com/muzhawir/neo_faker/blob/main/LICENSE.md).

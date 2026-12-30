# Architecture

This page describes how NeoFaker is organized internally, how a function call
produces a value, and where that value comes from. Read it if you plan to
contribute to NeoFaker or need to understand why a function behaves the way it
does.

To use NeoFaker in your project, see [Getting Started](getting-started.html).

## Overview

NeoFaker does not run a process of its own. Every function executes in the
calling process and passes through the following layers:

```mermaid
flowchart TD
    Caller(["Caller"])
    Domain["Public API<br/>NeoFaker.Person, NeoFaker.Internet, ..."]
    Sub["Internal submodules<br/>Generators and validators"]
    Data["NeoFaker.Data<br/>loads data and picks random values"]
    Locale["NeoFaker.Locale<br/>active locale"]
    Files[("priv/data/<br/>per-locale data files")]

    Caller -->|calls| Domain
    Domain --> Sub
    Domain --> Data
    Sub --> Data
    Data --> Locale
    Data --> Files
```

The arrows point from the caller to the layers it uses. Results return to the
caller along the same path.

Not every function traverses every layer. `NeoFaker.Address.city/1` reads a city
from a data file, whereas `NeoFaker.Address.coordinate/1` computes two random
numbers and never touches `priv/data/`.

The repository layout mirrors these layers:

| Location                          | Contents                                                             |
| --------------------------------- | -------------------------------------------------------------------- |
| `lib/neo_faker/<domain>.ex`       | Public modules with documentation, typespecs, and option schemas     |
| `lib/neo_faker/<domain>/`         | Internal submodules, such as `Generator` and `Validator`             |
| `lib/neo_faker/data.ex`           | Data loading, caching, and random value selection                    |
| `lib/neo_faker/locale.ex`         | Active locale and list of supported locales                          |
| `lib/neo_faker/locales/<locale>/` | Generators that apply to a single locale                             |
| `lib/neo_faker/helpers/`          | Shared formatting and validation helpers                             |
| `priv/data/<locale>/<domain>/`    | Data files                                                           |

## From call to result

Regardless of the domain, every call follows the same flow: validate arguments,
obtain or compute values, then assemble the result.

```mermaid
flowchart TD
    A(["Caller"]) --> B{"Arguments and options valid?"}
    B -->|No| X(["Error"])
    B -->|Yes| C{"Where does the value come from?"}
    C -->|Data file| D["NeoFaker.Data<br/>picks a value from a data file"]
    C -->|Computation| E["Generator or public module<br/>computes a random value"]
    C -->|Another function| F["Other public function<br/>called one by one"]
    F -.->|repeats this flow| B
    D --> G["Assemble and format the result"]
    E --> G
    F --> G
    G --> H(["Result returned to caller"])
```

| Value source     | Examples                                                       |
| ---------------- | -------------------------------------------------------------- |
| Data file        | `NeoFaker.Address.city/1`, `NeoFaker.Person.first_name/1`      |
| Computation      | `NeoFaker.Address.coordinate/1`, `NeoFaker.Crypto.uuid/1`      |
| Another function | `NeoFaker.Internet.email/1`, `NeoFaker.Internet.url/1`         |

### Example: `full_name/1`

The flow is easiest to follow with a complete call:

```elixir
iex> NeoFaker.Person.full_name(sex: :female, locale: :id_id, middle_name: false)
"Siti Wijaya"
```

The call proceeds as follows:

```mermaid
sequenceDiagram
    actor Caller
    participant Person as NeoFaker.Person
    participant Full as NeoFaker.Person.FullNameGenerator
    participant Name as NeoFaker.Person.NameGenerator
    participant Data as NeoFaker.Data

    Caller->>Person: full_name(opts)
    Person->>Person: validate options
    Person->>Full: name(:female, :id_id, false)

    Full->>Name: name(:id_id, "first_names", :female)
    Name->>Data: random_value(NeoFaker.Person, "female_name.exs", "first_names", locale: :id_id)
    Data-->>Name: "Siti"
    Name-->>Full: "Siti"

    Full->>Name: name(:id_id, "last_names", :female)
    Name->>Data: random_value(NeoFaker.Person, "female_name.exs", "last_names", locale: :id_id)
    Data-->>Name: "Wijaya"
    Name-->>Full: "Wijaya"

    Full-->>Person: "Siti Wijaya"
    Person-->>Caller: "Siti Wijaya"
```

1. `NeoFaker.Person.full_name/1` validates its options, fills in defaults, and
   calls `NeoFaker.Person.FullNameGenerator.name/3`.
2. `NeoFaker.Person.FullNameGenerator.name/3` resolves `:unisex` once, builds the
   list of name keys from `:middle_name`, and calls `NeoFaker.Person.NameGenerator.name/3`
   for each key.
3. `NeoFaker.Person.NameGenerator.name/3` selects the file that matches `:sex`,
   in this example `female_name.exs`, and calls `NeoFaker.Data.random_value/4`.
4. `NeoFaker.Data.random_value/4` loads `priv/data/id_id/person/female_name.exs`
   and picks one value at random from the requested list.
5. `NeoFaker.Person.FullNameGenerator.name/3` joins the name parts with a space.

For `sex: :unisex`, `NeoFaker.Person.full_name/1` resolves the sex once at the
start and uses it for every part of the name. If you call
`NeoFaker.Person.first_name/1` and `NeoFaker.Person.last_name/1` separately, each
call resolves `:unisex` independently, so the first name may come from the
female list and the last name from the male list.

## Domain modules

Each domain, such as `NeoFaker.Person` or `NeoFaker.Internet`, has a single
public module. That module holds the documentation, typespecs, and option
schemas. Implementation details live in submodules:

- A `Generator` submodule contains randomization logic. Larger domains split it
  into more specific modules, such as `NeoFaker.Internet.EmailGenerator` and
  `NeoFaker.Internet.UsernameGenerator`.
- A `Validator` submodule validates positional arguments and provides custom
  `NimbleOptions` validators for option values. Domains that need neither have
  no `Validator` module; checks shared across domains live in
  `NeoFaker.Helpers.Validator`.

All internal submodules are marked `@moduledoc false`. Their names may change
without being considered a breaking change, so do not call them directly from
your application.

This split is a guideline, not a strict rule. Functions whose logic does not
warrant a separate submodule, such as `NeoFaker.Person.age/2` and
`NeoFaker.Number.digit/0`, implement their logic directly in the public module.

### Functions built from other functions

Several functions compose other public functions. `NeoFaker.Internet.email/1`,
for example, combines `NeoFaker.Internet.username/1`,
`NeoFaker.Internet.domain_name/1`, and `NeoFaker.Internet.tld/1`:

| `:domain_type`        | Result shape          | Example                 |
| --------------------- | --------------------- | ----------------------- |
| `:random`             | username, domain, TLD | `jane.doe@example.com`  |
| `:popular`, `:custom` | username, domain      | `jane.doe@gmail.com`    |

A TLD is appended only when `:domain_type` is `:random`, because `:popular` and
`:custom` domains are already complete.

Each function has its own option schema and rejects unknown options.
`NeoFaker.Internet.email/1` therefore delegates to
`NeoFaker.Internet.EmailGenerator`, which extracts only the options accepted by
`NeoFaker.Internet.username/1`, `NeoFaker.Internet.domain_name/1`, and
`NeoFaker.Internet.tld/1` before calling them.

### Locale-exclusive generators

Some data only makes sense in one country, such as an Indonesian NIK or a US
Social Security Number. These generators are not exposed as a `:locale` option
on a shared function. Instead, they live under the `NeoFaker.Locales` namespace,
for example `NeoFaker.Locales.IdId.Person.nik/0` and
`NeoFaker.Locales.EnUs.Person.ssn/0`.

## Argument validation

NeoFaker distinguishes two kinds of arguments.

**Options** are keyword lists passed at the end of a call and are validated with
[NimbleOptions](https://hexdocs.pm/nimble_options). Unknown options or values
that do not match the schema raise `NimbleOptions.ValidationError`:

```elixir
iex> NeoFaker.Person.first_name(foo: 1)
** (NimbleOptions.ValidationError) unknown options [:foo], valid options are: [:sex, :locale]
```

**Positional arguments**, such as `min` and `max`, are validated by the function
itself or by a `Validator` submodule. Invalid values generally raise
`ArgumentError`:

```elixir
iex> NeoFaker.Number.between(100, 1)
** (ArgumentError) min must be less than or equal to max, got: min=100, max=1
```

Positional arguments are checked before any value is generated. For example,
`NeoFaker.Lorem.words/2` and `NeoFaker.Internet.slug/2` raise `ArgumentError`
for a non-positive count.

## Locale resolution

When a function needs data, it resolves the locale in the following order. The
first value found wins:

1. The `:locale` option on the call.
2. The process-scoped locale set with `NeoFaker.Locale.set/1`.
3. Application configuration, `config :neo_faker, locale: ...`.
4. `:default`.

```mermaid
flowchart TD
    A{"Is :locale set?"} -->|Yes| R["Selected locale"]
    A -->|No| B{"Does the process have a locale?"}
    B -->|Yes| R
    B -->|No| C{"Is it configured in the application?"}
    C -->|Yes, supported| R
    C -->|Yes, unsupported| X(["ArgumentError"])
    C -->|No| D[":default"]
    D --> R
```

The process-scoped locale is stored in the process dictionary. It does not
affect other processes, which makes it safe to use in `async: true` tests. It is
also not inherited: new processes, including those started with
`Task.async/1`, fall back to the application configuration.

Functions without a `:locale` option still respect the process-scoped locale and
application configuration. After `NeoFaker.Locale.set(:id_id)`, for example,
`NeoFaker.Internet.email/1` builds a username from Indonesian names.

### Fallback to `:default`

`:default` is the baseline English (US) dataset used as a fallback for every
locale. Fallback is checked per file, not per locale, so a locale can provide
only part of the data.

`:id_id`, for example, provides `address/city.exs` but has no `text/word.exs`.
City names come from the Indonesian data, while random words come from
`:default`. `:en_us` has no data directory of its own, so all its data comes
from `:default`.

### Unsupported locales

Unsupported locale values are handled differently depending on where they are
supplied:

| Source                       | Unsupported atom                              | Non-atom                                      |
| ---------------------------- | --------------------------------------------- | --------------------------------------------- |
| `:locale` option             | `NimbleOptions.ValidationError`               | `NimbleOptions.ValidationError`               |
| `NeoFaker.Locale.set/1`      | `ArgumentError`                               | `ArgumentError`                               |
| `config :neo_faker, locale:` | `ArgumentError` when the locale is first used | `ArgumentError` when the locale is first used |

Every source rejects unsupported values. A supported locale that does not ship a
file for a given domain still falls back to `:default`, as described above.

## Loading data

All reads from `priv/data/` go through `NeoFaker.Data`, an internal module. Each
data file contains a single Elixir map literal whose values are lists:

```elixir
%{
  "city" => [
    "Jakarta",
    "Surabaya",
    "Medan"
  ]
}
```

The file location is determined by the locale and the domain module name. The
last segment of the module name is lowercased, so data for `NeoFaker.Person`
lives in the `person/` directory.

`NeoFaker.Data.random_value/4` accepts either one map key or a list of keys.
When given a list, it pools the values from every key and removes duplicates
before picking one value, so a value listed under several keys is not
over-represented.

Submodules that load data must pass the domain module rather than `__MODULE__`.
If `NeoFaker.Person.NameGenerator` passed its own module name, data would be
looked up in a `namegenerator/` directory, which does not exist. Existing
submodules pass the domain module explicitly:

```elixir
Data.random_value(NeoFaker.Person, file, key, locale: locale)
```

### From filename to random value

Each request for a value causes `NeoFaker.Data` to perform the following steps:

```mermaid
flowchart TD
    A(["Value requested"]) --> B{"Valid file name?"}
    B -->|No| X(["ArgumentError"])
    B -->|Yes| C{"Valid locale?"}
    C -->|No| X
    C -->|Yes| D["Resolve locale"]
    D --> E{"File exists for this locale?"}
    E -->|Yes| F["Use locale file"]
    E -->|No| G["Use :default file"]
    F --> H{"Already cached?"}
    G --> H
    H -->|No| I["Read file, remove duplicates,<br/>store in cache"]
    H -->|Yes| J["Read data from cache"]
    I --> K["Pick a random value"]
    J --> K
    K --> L(["Return value"])
```

### Caching

A data file is read and evaluated only on first use. Duplicate values in each
list are removed, and the result is stored in
[`:persistent_term`](https://www.erlang.org/doc/apps/erts/persistent_term.html).
Subsequent calls pick a random value directly from the in-memory data.

The cache is node-wide and is never cleared automatically. If you change a data
file while an `iex` session is running, restart the session to pick up the
change.

Cache entries are keyed by the requested locale, module, and file, so the
fallback lookup happens only once per requested locale and file. Derived values,
such as parsed `NeoFaker.Lorem` text, are cached under their own keys through
`NeoFaker.Data.derive!/5`.

### Filename validation

Data files are evaluated as Elixir code. To restrict which files can be loaded,
`NeoFaker.Data` accepts only bare filenames ending in `.exs` with no directory
component. It also validates the locale with `NeoFaker.Locale.validate!/1`
before building the path, so both segments stay inside `priv/data/`.

## Randomness and seeding

Most values are generated with Erlang's `:rand` module, either directly or
through `Enum.random/1`. Its state is per process, so `NeoFaker.seed/1` affects
only the process that calls it:

```elixir
iex> NeoFaker.seed(12_345)
:ok
```

`NeoFaker.seed/1` seeds `:rand` with the `:exsss` algorithm. After seeding, the
same sequence of calls produces the same results, with two exceptions:

- **Cryptographic tokens.** `NeoFaker.Crypto.token/2` uses
  `:crypto.strong_rand_bytes/1`, which cannot be seeded. Hashes and UUIDs from
  `NeoFaker.Crypto` draw from `:rand.bytes/1` and follow the seed.
- **Time-dependent values.** Functions that compute from the current date or
  time, such as `NeoFaker.Locales.IdId.Person.nik/0`, still follow the seed for
  their random choices, but the starting point shifts. Their output can change
  when run on another day.

## Error summary

| Error                           | Cause                                                                        |
| ------------------------------- | ---------------------------------------------------------------------------- |
| `NimbleOptions.ValidationError` | Unknown option, invalid option value, or invalid option combination          |
| `ArgumentError`                 | Invalid positional argument, or unsupported locale in `set/1` or `config`    |
| `File.Error`, `KeyError`        | Missing data file or key; indicates a bug inside NeoFaker                    |

Options are validated by their schema before any generator runs. For example,
`precision: 20` in `NeoFaker.Address.coordinate/1`, an empty `:domain_name` with
`type: :custom`, and `:number_range` without `number: true` all raise
`NimbleOptions.ValidationError`.

## Contributor guidelines

When adding or changing a function:

- Put documentation, `@spec`, and the option schema in the public module. Put
  randomization logic in a `Generator` submodule.
- Validate options with `NimbleOptions.validate!/2` and positional arguments
  with `ArgumentError`.
- Load data through `NeoFaker.Data`. Do not read `priv/data/` directly.
- Pass the domain module, not `__MODULE__`, when loading data from a submodule.
- Use `Keyword.take/2` before forwarding options to another function that has
  its own schema.

To add a new language or country, follow [Adding a Locale](adding-a-locale.html).

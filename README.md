# bidama-deeta

deeta (データ): data — JSON and YAML parsed (`parse(text, :yaml)`: YAML 1.2, core schema, held to yaml-rust2 by `blue-lang-yaml-diff`), read safely, written as JSON or YAML

deeta (データ): a blue bidama: data — JSON and YAML parsed (`parse(text, :yaml)`

## Use

In a project's Bluefile:

```
source("bidama-deeta", "github:pleme-io/bidama-deeta", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("deeta", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/deeta/deeta.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/deeta` with its history.

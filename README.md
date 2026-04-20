# etna-ocaml-util

Shared OCaml support library for [Etna](https://github.com/alpaylan/etna-cli)
workloads. Provides the `util` dune library with common runner, I/O, and
parsing helpers, plus a `util` binary.

## Usage

Consumed as a git submodule at `./util/` inside OCaml Etna workload repos
(e.g. `etna-ocaml-rbt`, `etna-ocaml-stlc`, `etna-ocaml-rare`). Each
workload's dune workspace picks up the `util` library via dune's
subproject composition.

It is not a standalone workload — it has no `etna.toml` and cannot be
registered via `etna workload add`.

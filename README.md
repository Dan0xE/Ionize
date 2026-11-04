<!-- SPDX-License-Identifier: MPL-2.0 -->

# Ionize

Build, lay out, and render control-flow graphs in Rust.

- [ionize_cli](ionize_cli): Read version 1 iongraph JSON and render a selected function pass as SVG.
- [ionize_draw](ionize_draw): Render Ionize graphs and their block content as SVG.
- [ionize_core](ionize_core): Build graphs, compute layouts, and route edges.

```console
cargo install --locked --path ionize_cli
ionize ion.json -o graph.svg --func 0 --pass 0
```

[MPL-2.0](LICENSE).

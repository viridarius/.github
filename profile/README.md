<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/viridarius/.github/main/assets/logo.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/viridarius/.github/main/assets/logo.png">
    <img src="https://raw.githubusercontent.com/viridarius/.github/main/assets/logo.png" alt="Viridarius logo" width="160" />
  </picture>
</p>

<h1 align="center">Viridarius</h1>

<p align="center">
  <strong>Pure Go Parsing Runtimes</strong><br>
  Incremental, tree-sitter-compatible parsing for Go tools. Zero CGO. No foreign runtime.<br>
  From the developers of the <a href="https://github.com/gogpu">GoGPU ecosystem</a>.
</p>

<p align="center">
  <a href="https://go.dev/dl/"><img src="https://img.shields.io/badge/Go-1.27+-00ADD8?style=flat&logo=go" alt="Go 1.27+"></a>
  <a href="https://github.com/viridarius"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a>
  <a href="https://github.com/viridarius"><img src="https://img.shields.io/badge/Pure_Go-Zero_CGO-brightgreen?style=flat" alt="Pure Go, zero CGO"></a>
</p>

---

## What is Viridarius?

Viridarius builds parsing runtimes for Go — pure Go, zero CGO, no foreign runtime, and the Go standard library
as the runtime's only dependency. The goal is a parser library Go tools can rely on the way they rely on
`regexp`: incremental re-parsing from edits, error recovery, GLR conflicts, external scanners, and a neutral
query and highlight model with no editor or GUI types in the API.

Compatibility is measured, not claimed: the upstream tree-sitter runtime version and grammar ABI are pinned,
and behaviour is checked against a fixed corpus on fixed hosts.

---

## Projects

| Project | Status | Description |
|:--------|:------:|:------------|
| **[treesitter](https://github.com/viridarius/treesitter)** | 🚧 In development | A pure-Go, incremental, tree-sitter-compatible parsing runtime for editors, highlighting, linters and code intelligence. |

`treesitter` is in early development: the repository is public, the public API is not published yet.

---

## Principles

| Principle | What it means |
|:----------|:--------------|
| **Zero CGO** | No C compiler and no foreign runtime — `go build` is all it takes. |
| **Measured compatibility** | Behaviour is checked against a pinned upstream tree-sitter runtime, not described as "close enough". |
| **Incremental by construction** | A reparse after an edit produces the same tree as a full parse. |
| **Neutral API** | No editor, GUI or toolkit types in the public API. |
| **Minimal dependencies** | The runtime depends on the Go standard library. |

---

## License

All projects are licensed under the **MIT License**.

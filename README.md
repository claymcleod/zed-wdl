WDL extension for Zed
=====================

This extension provides support for the [Workflow Description Language (WDL)](https://openwdl.org/) 
in the [Zed](https://zed.dev) code editor. Currently supports WDL versions 1.0 and WDL 1.1.

## Features

* Syntax highlighting (including bash syntax highlighting in command blocks)
* Automatic indentation
* Automatic closing of brackets
* Integration with Sprocket WDL analyzer for LSP support (install separately, and needs to be available in $PATH)

## Preview

<img src="doc/screenshot.png" alt="Screenshot of WDL code in Zed" width="750">

## Installation

This extension requires [Sprocket](https://github.com/stjude-rust-labs/sprocket) to be installed and available in your `$PATH`.

To install Sprocket:
```bash
# Using Homebrew (macOS/Linux)
brew install sprocket

# Or using Cargo
cargo install sprocket
```

## Related repositories

* [tree-sitter-wdl](https://github.com/broadinstitute/tree-sitter-wdl): Tree-sitter grammar for WDL
* [sprocket](https://github.com/stjude-rust-labs/sprocket): WDL analysis and execution engine with LSP support

## Roadmap

* Write tree sitter queries for WDL document outline in Zed

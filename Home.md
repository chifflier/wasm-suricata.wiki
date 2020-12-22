Welcome to the wasm-suricata wiki!

# WASM

[WebAssembly](https://en.wikipedia.org/wiki/WebAssembly), aka wasm, is neither web nor assembly, but is a portable bytecode intended for fast and secure execution of programs across different systems.

WebAssembly has a binary format and a text format. The binary format (.wasm) is a compact binary instruction format for a stack-based virtual machine and is designed to be a portable compilation target for other higher-level languages such as C, C++, Rust, C#, Go, Python and many more. The text format (.wat) is a human readable format designed to help developers view the source of an WebAssembly module. 

## Ecosystem

There are many projects and acronyms, so here are those that are relevant to this project.

- `wasm`: "machine code" A low-level bytecode designed for portable, fast and easy execution. An open standard being built by the WebAssembly WG of the W3C
- `wat`: "web assembly text format" human readable format, similar to assembly
- `wasi`: "system calls" An API for doing basic system stuff, mainly I/O. We currently do *not* use `wasi`, but only `wasm`.

`wasm` in itself is not related to web or browsers, but its main use cases today are compiled modules for web pages, designed to be executed by the browser, and communicating with Javascript.

This is *not* the case here, as the intended use is to provide plugins for suricata parsers/output modules/detection plugins. This is important though, because many tools are designed for the 'in-browser' case, and rely on objects/data types/APIs that will not be provided by suricata.

## Design choices and questions

- [ ] Choice 1: use `wasi` or not
`wasi` is interesting if file I/O can be performed directly by modules. This is not required, IMHO
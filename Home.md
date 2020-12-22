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

Main Interpreter/JIT projects:
- `wasmer`: [wasmer.io](https://wasmer.io/). Good documentation and examples, and has support for several backends (Cranelift, LLVM, standalone).
- `wasmtime`: [wasmtime.dev](https://wasmtime.dev/). Not so many examples, but clean API and good compilation speed, as well as execution. Seems to host the cranelift compiler development.
- [`wasm3`](https://github.com/wasm3/wasm3). A high performance WebAssembly interpreter written in C
- [`wamr`](https://github.com/bytecodealliance/wasm-micro-runtime) and others

Only `wasmer` and `wasmtime` provide a nice integration/embedding with Rust code. See [below](#design-choices-and-questions) for design choices

## Languages

Tests were successful with modules written in:
- Rust (native support)
- C (built with emscripten)
- AssemblyScript (build with npm)

## Compilation and cache

## Memory

The WASM virtual machine memory is entirely isolated. This has several important consequences:

- the host can easily read/write in the guest memory. However, it does not know of its layout, nor what is currently allocated or free.
To solve this problem, the host requires that the guest provides 2 functions: `sc_allocate` and `sc_free`. This is usually easy to map to functions to language allocation (`malloc`/`free` in C, `Vec/Box` allocation in Rust, etc.)

## Performance

*TBD: I have not run any benchmarks at the moment*

## Design choices and questions

- [ ] Choice 1: use `wasi` or not

`wasi` is interesting if file I/O can be performed directly by modules. This is not required, IMHO, and will add lots of code and useless complexity.
However, certain compilers like [tinygo](https://tinygo.org/) always target `wasi`, so the produced modules cannot be run if not provided.

- [ ] Choice 2: `wasmer` or `wasmtime`

Difficult choice, both are interesting. I've done 2 different tests (one with each), both works and did not raise any blocking issue. This is totally subjective, but it seems `wasmtime` provides a nicer API and is a bit faster, so I went for `wasmtime`.


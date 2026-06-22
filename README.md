# LibSIE - Zig Port

[![CI](https://github.com/efollman/libsie-zig/actions/workflows/ci.yml/badge.svg)](https://github.com/efollman/libsie-zig/actions/workflows/ci.yml)

A complete rewrite of [libsie](https://github.com/efollman/libsie-reference) (SIE file reader library) in pure Zig, with zero external dependencies. The original C library is also available from the [HBM/SoMat download archive](https://www.hbm.com/tw/2082/somat-download-archive/).

**Author:** Evan Follman | Zig 0.15.x | Zero dependencies

## Building

```bash
# Run all tests
zig build test --summary all

# Build examples
zig build example
./zig-out/bin/sie_dump <file.sie>
./zig-out/bin/sie_export <input.sie> <output.txt>
```

### Using as a library

Add libsie-zig as a dependency in your `build.zig`:

```zig
const libsie_dep = b.dependency("libsie", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("libsie", libsie_dep.module("libsie"));
```

Then import in your Zig code:

```zig
const libsie = @import("libsie");
const SieFile = libsie.SieFile;
const Channel = libsie.Channel;
```

### Building as a shared library

```bash
# Build libsie.so (Linux) / libsie.dylib (macOS) / sie.dll (Windows)
zig build lib

# With release optimizations
zig build lib -Doptimize=ReleaseFast
```

#### C ABI / FFI

`src/c_api.zig` declares ~90 `export fn`s wrapping the public Zig API for
use from C, Julia (`ccall`), Python (`ctypes`), Rust (`bindgen`), and any
other FFI consumer. The C header lives at [`include/sie.h`](include/sie.h)

## Modules

| Module | Description |
|--------|-------------|
| `root` | Library entry point and exports |
| `types` | Type definitions (int/float aliases) |
| `config` | Platform configuration (endianness, OS) |
| `byteswap` | Byte ordering (ntoh/hton 16/32/64) |
| `error` | Error types (22 variants), exception handling |
| `ref` | Atomic reference counting |
| `utils` | String utilities (strToDouble, trim, indexOf) |
| `stringtable` | String interning/deduplication |
| `uthash` | Generic hash table wrapper |
| `context` | Library context (cleanup stack, error contexts, progress) |
| `object` | Base object with tagged union dispatch |
| `block` | SIE binary blocks (CRC-32, parse, serialize) |
| `file` | File I/O with group indexing, backward search, Intake vtable |
| `stream` | Stream intake with incremental block parsing, block random access |
| `intake` | Abstract data source interface (vtable) |
| `channel` | Data series with dimensions and tags |
| `test` | Test container with channels |
| `dimension` | Axis metadata (decoder, transforms) |
| `tag` | Key-value metadata (string/binary) |
| `group` | Block group tracking |
| `parser` | Parsing utilities (tag names, quoted strings, numbers) |
| `xml` | XML DOM tree, incremental parser, serialization |
| `xml_merge` | XML definition builder, merge engine, base expansion |
| `output` | Output buffers (float64/raw, resize/grow/trim/clear/deepCopy) |
| `relation` | Key-value string store (split/clone/merge) |
| `iterator` | Slice, HashMap, XML child iterators with filtering |
| `decoder` | Bytecode VM (51 opcodes, registers, disassemble, CRC-32) |
| `combiner` | Dimension remapping (input→output layout) |
| `transform` | None/Linear/Map transforms, XML-driven construction |
| `histogram` | Multi-dimensional bin bounds, flat/unflat indexing |
| `writer` | SIE block writer (XML/index buffering, CRC-32, auto-flush) |
| `plot_crusher` | Data reduction via min/max pair tracking |
| `compiler` | XML-to-bytecode compiler (expressions, registers, labels) |
| `sifter` | Subset extraction with ID remapping, XML rewriting |
| `spigot` | Data pipeline (vtable dispatch, binary search, scan limits) |
| `recover` | File recovery: magic scan, block glue, 3-pass algorithm, JSON |
| `file_stream` | Incremental SIE stream-to-file writer with group tracking |
| `c_api` | C ABI exports (~90 `export fn`s) wrapping the public Zig surface |

## Architecture

The port maintains the original libsie module structure using Zig idioms:

- **Memory**: Zig allocators instead of APR pools
- **File I/O**: `std.fs` instead of `apr_file_*`
- **Error handling**: Error unions instead of `apr_status_t`
- **Strings**: Slice-based instead of null-terminated
- **Collections**: `std.ArrayList`/`AutoHashMap` instead of custom types
- **Polymorphism**: Vtable structs instead of C function pointers
- **Debug printing**: `std.fmt.Formatter` `format()` methods on key types

## Documentation

| Document | Description |
|----------|-------------|
| [SIE_FORMAT.md](docs/SIE_FORMAT.md) | The SIE file format — block structure, XML metadata, decoder language, data rendering algorithm |
| [CORE_SCHEMA.md](docs/CORE_SCHEMA.md) | The `core` metadata schema — standard tags (`core:schema`, `core:units`, `core:sample_rate`, etc.) |
| [SOMAT_SCHEMA.md](docs/SOMAT_SCHEMA.md) | The `somat` data schema — sequential, burst, histogram, rainflow, message data layouts |
| [API_REFERENCE.md](docs/API_REFERENCE.md) | Zig API reference — C-to-Zig migration guide with side-by-side examples |
| [apilist.md](docs/apilist.md) | Complete public API function listing |
| [examples/sie_dump.zig](examples/sie_dump.zig) | Verbose tutorial demo (Zig port of libsie-demo.c) |
| [examples/sie_export.zig](examples/sie_export.zig) | SIE-to-ASCII file exporter |

## Tests

322 total: 150 unit tests (inline in `src/`) + 172 integration tests (`test/`).

All applicable tests in original C library directly ported + more added when needed.

## Public API

See [apilist.md](docs/apilist.md) for the complete public API reference.

## Requirements

- Zig 0.15.x (tested on 0.15.2)

## License

LGPL 2.1 (same as original C library)
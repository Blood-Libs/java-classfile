# `java_classfile`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/java-classfile/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/java-classfile/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/java-classfile@v0.1.0 --name java_classfile`
> **Docs & Benchmarks:** [blood-libs.github.io/java-classfile/](https://blood-libs.github.io/java-classfile/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.286 ms | 0.723 ms | **Blood 2.53× faster** |
| WASM32 `Oz` gz | 34.6 KiB | 45.8 KiB | -24% |
| Native ELF / RSS | 291.2 KiB / 1952 KiB | 495.7 KiB / 2540 KiB | -41% ELF |
| LLVM Tests | 18/18 passed (1.56s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` parser, bytecode disassembler, descriptor/generic signature parser, and round-trip writer for JVM `.class` files (**JVMS Java SE 21**, classfile versions `45..=69`).

- **100% Pure:** `caps: []`, `0 unsafe`, zero external dependencies (Blood `std` only), zero disk or network I/O.
- **Portable:** compiles identically to native LLVM (`x86_64` / `arm64`), the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Fast by design:** `@derive(Copy)` flat Constant Pool and instruction tables, zero-copy `ByteRange` slices, ASCII/BMP fast-path Modified UTF-8 scanner, length-first attribute name dispatch, and 0-alloc duplicate member checking (`O(n log n)` HashDoS-free fallback above 32 members).

## Installation

Add to `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "java_classfile"
            source: .Git { url: "https://github.com/Blood-Libs/java-classfile.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

## Quick Start

### Parse a `.class` file and inspect bytecode

```blood
let cf: java_classfile.ClassFile = java_classfile.parse_class(class_bytes)?
let name: str = cf.this_class_name(class_bytes)?

for m in cf.methods {
    let mname: str = cf.method_name(m, class_bytes)?
    let mdesc: str = cf.method_descriptor(m, class_bytes)?
    for attr in m.attributes {
        match attr.data {
            .Code(c) => {
                if c.bytecode is .Some(bc) {
                    for ins in bc.instructions {
                        let _ = ins.opcode.mnemonic()
                    }
                }
            },
            _ => (),
        }
    }
}
```

### Build and round-trip a `.class` file

```blood
let w: java_classfile.ClassWriter = java_classfile.ClassWriter.new(65u16, 0u16)
w.set_header(java_classfile.ACC_PUBLIC | java_classfile.ACC_SUPER, "demo/Hello", "java/lang/Object")?

let attrs: Vec<java_classfile.RawAttribute> = Vec.new()
attrs.push(w.make_code(1u16, 1u16, [0x10u8, 42u8, 0xACu8], [], [])?) // bipush 42; ireturn
w.add_method(java_classfile.ACC_PUBLIC | java_classfile.ACC_STATIC, "answer", "()I", move attrs)?
w.add_source_file("Hello.java")?

let bytes: Vec<u8> = w.to_bytes()?
let parsed: java_classfile.ClassFile = java_classfile.parse_class(bytes.view_of())?
let roundtrip: Vec<u8> = java_classfile.write_class(parsed, bytes.view_of())
assert std.bytes.eq(roundtrip.view_of(), bytes.view_of())
```

### Parse descriptors and generic signatures

```blood
let md: java_classfile.MethodDescriptor = java_classfile.parse_method_descriptor("(I[Ljava/lang/String;D)Z")?
assert md.parameters.len() == 3u64
assert md.to_descriptor_str() == "(I[Ljava/lang/String;D)Z"

let cs: java_classfile.ClassSignature = java_classfile.parse_class_signature(
    "<T:Ljava/lang/Comparable<TT;>;>Ljava/lang/Object;"
)?
assert cs.type_parameters[0u64].identifier == "T"
```

## Coverage & Parity vs `cafebabe` `0.9.0`

| Feature | `cafebabe` `0.9.0` | `java_classfile` `0.1.0` |
|---|---|---|
| Classfile header & versions (45..=69) | Yes | Yes (`ParseOptions.check_version`) |
| Constant Pool — all 17 tags (`1, 3..12, 15..20`) | Yes | Yes (flat `@derive(Copy)` table) |
| `Long`/`Double` 2-slot layout & overflow check | Yes | Yes |
| Modified UTF-8 (`0xC0 0x80` + CESU-8 surrogates) | Decode (`cesu8`) | Decode + Encode (ASCII/BMP zero-copy fast path) |
| Unpaired surrogate `Utf8Bytes` in `String` literals | Yes | Yes |
| Fields & Methods + duplicate checks + `<init>`/`<clinit>` | Yes (`HashSet`) | Yes (0-alloc `<= 32`, `O(n log n)` sort `> 32`) |
| All 30 JVMS SE 21 Attributes + `Unknown` | Yes | Yes (depth-bounded `MAX_DEPTH = 64`) |
| `StackMapTable` (all 7 frame types + 9 verification types) | 5 merged variants | All 7 exact JVMS frame types |
| Full JVM bytecode disassembler (`0x00..=0xCA`, `0xFE`, `0xFF`) | Yes | Yes (flat switch pools, `@derive(Copy)` ops) |
| `wide` (format 1 & 2 `iinc`), `tableswitch`, `lookupswitch` | Yes | Yes |
| Branch & switch jump target boundary validation | Yes | Yes |
| Field & Method descriptor parsers (`§4.3`) | Yes | Yes |
| Generic Signature parsers (`§4.7.9.1` Class/Method/Field) | No (raw string) | Yes (full AST + `MAX_DEPTH = 64`) |
| `.class` Builder & Round-trip Serializer (`ClassWriter`) | No | Yes (`ClassWriter` + `write_class`) |
| Pure / `0 unsafe` / Freestanding WASM32 | Yes | Yes (`caps: []`, `0 unsafe`, 0 imports) |

## Limitations

- `java_classfile` performs JVMS format checking, constant pool reference/type checking, and bytecode jump-boundary verification; full JVMS Chapter 4.10 bytecode stack-frame type verification is out of scope.
- `ClassFile` stores constant pool indices and zero-copy `ByteRange` spans referencing the original `[u8]` slice; callers pass the slice to accessors like `cf.this_class_name(raw)` or `cp.utf8_bytes(idx, raw)`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cafebabe` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`6196389301267667292`), ABBA interleaving, and `5×` liveness gates. Full harness and all 116 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 115-java-classfile Benchmark Workload (JVM `.class` Parsing & Bytecode Disassembly)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.286 ms/call | 0.723 ms/call | **Blood 2.53× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1952 KiB | 2540 KiB | -23% |
| **Native ELF binary** (stripped release) | 291.2 KiB | 495.7 KiB | -41% |
| **Release build time** (cold) | 3.1s | 6.1s | 2.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.533 ms/call | 0.732 ms/call | **Blood 1.37× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 169.1 KiB / **49.4 KiB** | 198.8 KiB / 60.4 KiB | -18% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 105.9 KiB / **34.6 KiB** | 128.2 KiB / 45.8 KiB | -24% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=18 executed=18 passed=18 failed=0 skipped=0 refused=0` (1.56s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.53× faster natively** (`0.286 ms` vs `0.723 ms`) and **Blood is 1.37× faster in WASM32** (-24% `Oz` gz), with `0 unsafe`, `caps: []`, -41% native ELF, and -23% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream study attribution to `staktrace/cafebabe` (`0BSD`) and the JVM Specification SE 21.

# `java_classfile`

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

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream study attribution to `staktrace/cafebabe` (`0BSD`) and the JVM Specification SE 21.

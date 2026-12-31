# Changelog

All notable changes to `java_classfile` (`Blood-Libs/java-classfile`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-copy reader & structured errors (`error.blood`):** `Reader` (`@derive(Copy)`) over `[u8]` using `std.bytes.load_u{16,32,64}_be` / `load_i{16,32,64}_be`, `ByteRange`, `AccessFlags`, `MAX_DEPTH = 64`, and allocation-free `ParseError`.
- **Modified UTF-8 codec (`mutf8.blood`):** fast-path zero-copy classifier `classify_mutf8`, `decode_mutf8` handling `0xC0 0x80` NUL and 6-byte CESU-8 supplementary surrogate pairs without temporary buffers on standard ASCII/BMP inputs, plus `encode_mutf8` / `push_mutf8`.
- **Constant Pool (`cp.blood`):** flat `@derive(Copy)` table covering all 17 JVMS tags (`Utf8`, `Integer`, `Float`, `Long`, `Double`, `Class`, `String`, `Fieldref`, `Methodref`, `InterfaceMethodref`, `NameAndType`, `MethodHandle`, `MethodType`, `Dynamic`, `InvokeDynamic`, `Module`, `Package`), 2-slot `Long`/`Double` layout, unpaired-surrogate `Utf8Bytes` fallback for string literals, version gates (`v51`/`v52`/`v53`/`v55`), strict reference typing, and cycle/overflow rejection.
- **Bytecode Disassembler (`bytecode.blood`):** full JVM opcode decoder (`0x00..=0xCA`, `0xFE`, `0xFF`), `wide` formats 1 and 2 (`iinc`), 4-byte-aligned `tableswitch` and `lookupswitch` backed by flat switch pools, CP reference verification, jump target boundary verification, canonical opcode tags, and mnemonics.
- **Attributes (`attributes.blood`):** all 30 JVMS SE 21 standard attributes (including all 7 `StackMapTable` frame types, full annotation/parameter-annotation/type-annotation trees, `BootstrapMethods`, `Record`, `NestHost`, `NestMembers`, `PermittedSubclasses`, `Module`, `ModulePackages`, `ModuleMainClass`) plus `Unknown`, depth-bounded by `MAX_DEPTH = 64`.
- **Descriptors & Generic Signatures (`descriptor.blood`):** zero-alloc name/descriptor validators, `parse_field_descriptor`, `parse_method_descriptor`, `parse_class_signature`, `parse_method_signature`, and `parse_field_signature`.
- **ClassFile parser (`classfile.blood`):** `parse_class` and `parse_class_with_options`, duplicate field/method detection (0-alloc up to 32 members, `O(n log n)` HashDoS-free sort above 32), `ACC_MODULE` and `<init>`/`<clinit>` rules, and `BootstrapMethods` cross-validation.
- **ClassWriter & round-trip serializer (`writer.blood`):** `ClassWriter` with deduplicated constant pool builder and `write_class` for exact byte-for-byte round-trip serialization.
- **Verification suite:** unit, regression (incl. `cafebabe` issue #61), prefix-truncation, and `std.Tape` property/fuzz tests.

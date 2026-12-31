# Third-Party Notices and Specification References

`java_classfile` (`github:Blood-Libs/java-classfile`) is an independent clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies — compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Study Reference

### `cafebabe`
- **Repository:** <https://github.com/staktrace/cafebabe>
- **Version / Commit Studied:** `0.9.0` (`af72a820d5961cc6b1733c10a7f64b2ec28dc5bd`)
- **Original Author:** Kartikaya Gupta (`staktrace`)
- **Upstream License:** `0BSD` (Zero-Clause BSD)
- **Note:** `java_classfile` is an independent implementation in Blood inspired by the JVMS validation semantics, constant pool reference rules, attribute coverage, and bytecode disassembly model of `cafebabe`, redesigned around a flat `@derive(Copy)` constant pool and compact instruction table, and extended with JVMS §4.7.9.1 generic signature parsers (`parse_class_signature`, `parse_method_signature`, `parse_field_signature`), Modified UTF-8 encoding, and a full `.class` builder and round-trip serializer (`ClassWriter`, `write_class`).

## Open Specifications Implemented

- **The Java Virtual Machine Specification, Java SE 21 Edition (JVMS SE 21)** — Chapter 4 (*The `class` File Format*):
  - §4.1 `ClassFile` Structure and Access Flags (versions 45..=69, Java 1.1 through Java 25)
  - §4.2 Names (binary class/interface names, unqualified field/method names, module names)
  - §4.3 Descriptors (field descriptors up to 255 array dimensions and method descriptors)
  - §4.4 The Constant Pool (all 17 tags `1, 3..12, 15..20`, 2-slot `Long`/`Double` layout, Modified UTF-8 / CESU-8 §4.4.7, version-gated tags, `MethodHandle` reference kinds `1..=9`)
  - §4.5 & §4.6 Fields and Methods (duplicate member checks, `<init>`/`<clinit>` constraints)
  - §4.7 Attributes (`ConstantValue`, `Code`, `StackMapTable` with all 7 frame types and 9 verification types, `Exceptions`, `InnerClasses`, `EnclosingMethod`, `Synthetic`, `Signature`, `SourceFile`, `SourceDebugExtension`, `LineNumberTable`, `LocalVariableTable`, `LocalVariableTypeTable`, `Deprecated`, `RuntimeVisibleAnnotations`, `RuntimeInvisibleAnnotations`, `RuntimeVisibleParameterAnnotations`, `RuntimeInvisibleParameterAnnotations`, `RuntimeVisibleTypeAnnotations`, `RuntimeInvisibleTypeAnnotations`, `AnnotationDefault`, `BootstrapMethods`, `MethodParameters`, `Module`, `ModulePackages`, `ModuleMainClass`, `NestHost`, `NestMembers`, `PermittedSubclasses`, `Record`, and custom `Unknown` attributes)
  - §4.7.9.1 Generic Signatures (`ClassSignature`, `MethodSignature`, `FieldSignature`)
  - §4.8 Format Checking (strict no-trailing-bytes check and bounds enforcement)
- **JVMS SE 21 Chapter 6** — *The Java Virtual Machine Instruction Set* (`0x00..=0xCA`, `0xFE`, `0xFF`, `wide` format 1 & format 2 `iinc`, 4-byte-aligned `tableswitch` & `lookupswitch`, jump target boundary validation).

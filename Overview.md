Lain is a general-purpose mutation framework with heavy focus on using procedural macros for code generation. It currently supports the following major features:

- Fully recursive mutation. See [Mutation](#mutation).
- Binary serialization to big or little endian with per-field byteorder overriding. See [Byteorder Overriding](#byteorder-overriding).
- Specifying min/max bounds for numbers, arrays, and vectors, as well as dynamic size constraints for vectors. See [Derives](#derive-macros).
- Mutating and serializing "union" types. See [Unions](#unions).
- Bitfields. See [Derives](#derive-macros).
- Post-mutation fixups. See [Mutation Lifecycle](#mutation-lifecycle).
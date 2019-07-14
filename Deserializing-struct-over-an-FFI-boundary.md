Unfortunately, since the layout of objects used with Lain are not the same as your C structs would be, deserializing objects over an FFI boundary is not supported. In essence, you cannot take this:

```rust
enum Foo {
    Bar = 1,
    Baz = 2,
}

#[derive(NewFuzzed, Mutatable)]
struct MyStruct {
    typ: UnsafeEnum<Foo, u8>,
    #[bitfield(backing_type = "u8", bits = 3)]
    x: u8,
    y: u8,
    data: [u8; 0x10],
}
```

And re-construct the object from an opaque byte blob sent from a C application. In this specific case
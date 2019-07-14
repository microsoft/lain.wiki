The following is a full list of all proc macro derives available for usage on enums and structs:

- [NewFuzzed](#NewFuzzed)
- [Mutatable](#Mutatable)
- [BinarySerialize](#BinarySerialize)
- [VariableSizeObject](#VariableSizeObject)
- [PostFuzzerIteration](#PostFuzzerIteration)
- [FixupChildren](#FixupChildren)
- FuzzerObject (a generic catchall for all of the above)
- ToPrimitiveU8
- ToPrimitiveU16
- ToPrimitiveU32
- ToPrimitive64

The `ToPrimitive*`s generate an implementation of `ToPrimitive` with a simple deref of the struct casted as the appropriate data type. Ensure that your enums have `#[derive(Copy, Clone)]` for this one.

# NewFuzzed

Implements the `NewFuzzed` trait for the given struct or enum. For enums this will choose a random variant and initialize it (if it's a non-unit enum type).

For structs, the initialization is somewhat more complicated. To avoid having to implement `Default` for all objects, a `MaybeUninit<T>` is created. Next, if the object *or any of its children* contains variable-size objects (this is where the [VariableSizeObject](#VariableSizeObject) derive/trait come in handy), we will initialize each field *in a random order*. This helps when a `max_size` constraint is provided to try getting better distribution of data.

<details><summary>The following is an example of initialization for a single field</summary>
<p>

```rust
let constraints = if let Some(ref max_size) = max_size {
    let mut constraints = ::lain::types::Constraints::default();
    constraints.max_size = Some(max_size.clone());
    Some(constraints)
} else {
    None
};
let value = <u64>::new_fuzzed(mutator, constraints.as_ref());
if let Some(ref mut max_size) = max_size {
    *max_size -= value.serialized_size();
}
let field_offset = unsafe {
    ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
        let PacketData { ref offset, .. } = *x;
        offset
    })
}
.get_byte_offset() as isize;
unsafe {
    let field_ptr =
        (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut u64;
    std::ptr::write(field_ptr, value);
}
```
</p></details>

In this block we set up the constraints (if applicable) for this individual field, get a newly fuzzed instance of it, and write it to the appropriate offset in the data structure.

After each field is initialized, we perform fixups if appropriate:

```rust
if mutator.should_fixup() {
    initialized_struct.fixup(mutator);
}
```

This has a slight chance of ignoring the fixup procedure depending on the mutator mode.

## NewFuzzed Useful attributes

- `#[weight(N)]` will weight the given enum variant to the given value. When generating a variant, the algorithm is very similar to the example given in [`rand::distributions::weighted::WeightedIndex`](https://docs.rs/rand/0.7.0/rand/distributions/weighted/struct.WeightedIndex.html), and will perform similar logic.
- `#[bitfield(backing_type = "u8", bits = N)]`. Signals that the given field is a bitfield. When generating values, the bitfield bounds will be respected
- `#[fuzzer()]` with the following possible arguments (not mutually exclusive): `#[fuzzer(ignore = true|false, min = N, max = M, ignore_chance = 99.9)]`. `ignore` will signal to the `Mutatable` and `NewFuzzed` macro to ignore the field. For the latter, `Default::default()` will be used for initialization instead. For min/max, the values are expected to be of the same type as the field. `ignore_chance` will take the given percent chance value to ignore the field. When the chance fails, the field will be randomly mutated.

<details><summary>This macro will emit code similar to the following</summary>
<p>

```rust
impl ::lain::traits::NewFuzzed for PacketData {
    type RangeType = u8;
    fn new_fuzzed<R: ::lain::rand::Rng>(
        mutator: &mut ::lain::mutator::Mutator<R>,
        mut constraints: Option<&::lain::types::Constraints<Self::RangeType>>,
    ) -> PacketData {
        use ::lain::rand::seq::index::sample;
        use std::any::Any;
        let mut max_size = if let Some(ref mut constraints) = constraints {
            constraints.max_size.clone()
        } else {
            None
        };
        let mut uninit_struct = std::mem::MaybeUninit::<PacketData>::uninit();
        let uninit_struct_ptr = uninit_struct.as_mut_ptr();
        let range = if Self::is_variable_size() {
            for i in sample(&mut mutator.rng, 4usize, 4usize).iter() {
                match i {
                    0usize => {
                        let constraints = if let Some(ref max_size) = max_size {
                            let mut constraints = ::lain::types::Constraints::default();
                            constraints.max_size = Some(max_size.clone());
                            Some(constraints)
                        } else {
                            None
                        };
                        let value = <UnsafeEnum<PacketType, u32>>::new_fuzzed(
                            mutator,
                            constraints.as_ref(),
                        );
                        if let Some(ref mut max_size) = max_size {
                            *max_size -= value.serialized_size();
                        }
                        let field_offset = unsafe {
                            ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                                let PacketData { ref typ, .. } = *x;
                                typ
                            })
                        }
                        .get_byte_offset() as isize;
                        unsafe {
                            let field_ptr = (uninit_struct_ptr as *mut u8).offset(field_offset)
                                as *mut UnsafeEnum<PacketType, u32>;
                            std::ptr::write(field_ptr, value);
                        }
                    }
                    1usize => {
                        let constraints = if let Some(ref max_size) = max_size {
                            let mut constraints = ::lain::types::Constraints::default();
                            constraints.max_size = Some(max_size.clone());
                            Some(constraints)
                        } else {
                            None
                        };
                        let value = <u64>::new_fuzzed(mutator, constraints.as_ref());
                        if let Some(ref mut max_size) = max_size {
                            *max_size -= value.serialized_size();
                        }
                        let field_offset = unsafe {
                            ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                                let PacketData { ref offset, .. } = *x;
                                offset
                            })
                        }
                        .get_byte_offset() as isize;
                        unsafe {
                            let field_ptr =
                                (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut u64;
                            std::ptr::write(field_ptr, value);
                        }
                    }
                    2usize => {
                        let constraints = if let Some(ref max_size) = max_size {
                            let mut constraints = ::lain::types::Constraints::default();
                            constraints.max_size = Some(max_size.clone());
                            Some(constraints)
                        } else {
                            None
                        };
                        let value = <u64>::new_fuzzed(mutator, constraints.as_ref());
                        if let Some(ref mut max_size) = max_size {
                            *max_size -= value.serialized_size();
                        }
                        let field_offset = unsafe {
                            ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                                let PacketData { ref length, .. } = *x;
                                length
                            })
                        }
                        .get_byte_offset() as isize;
                        unsafe {
                            let field_ptr =
                                (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut u64;
                            std::ptr::write(field_ptr, value);
                        }
                    }
                    3usize => {
                        let constraints: Option<
                            ::lain::types::Constraints<
                                <Vec<u8> as ::lain::traits::NewFuzzed>::RangeType,
                            >,
                        > = Some(Constraints {
                            min: Some(0),
                            max: Some(10),
                            weighted: ::lain::types::Weighted::None,
                            max_size: max_size.clone(),
                        });
                        let value = <Vec<u8>>::new_fuzzed(mutator, constraints.as_ref());
                        if let Some(ref mut max_size) = max_size {
                            *max_size -= value.serialized_size();
                        }
                        let field_offset = unsafe {
                            ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                                let PacketData { ref data, .. } = *x;
                                data
                            })
                        }
                        .get_byte_offset() as isize;
                        unsafe {
                            let field_ptr =
                                (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut Vec<u8>;
                            std::ptr::write(field_ptr, value);
                        }
                    }
                    _ => ::std::rt::begin_panic(
                        "internal error: entered unreachable code",
                        &("example_fuzzer/src/main.rs", 31u32, 69u32),
                    ),
                }
            }
        } else {
            let constraints = if let Some(ref max_size) = max_size {
                let mut constraints = ::lain::types::Constraints::default();
                constraints.max_size = Some(max_size.clone());
                Some(constraints)
            } else {
                None
            };
            let value = <UnsafeEnum<PacketType, u32>>::new_fuzzed(mutator, constraints.as_ref());
            if let Some(ref mut max_size) = max_size {
                *max_size -= value.serialized_size();
            }
            let field_offset = unsafe {
                ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                    let PacketData { ref typ, .. } = *x;
                    typ
                })
            }
            .get_byte_offset() as isize;
            unsafe {
                let field_ptr = (uninit_struct_ptr as *mut u8).offset(field_offset)
                    as *mut UnsafeEnum<PacketType, u32>;
                std::ptr::write(field_ptr, value);
            }
            let constraints = if let Some(ref max_size) = max_size {
                let mut constraints = ::lain::types::Constraints::default();
                constraints.max_size = Some(max_size.clone());
                Some(constraints)
            } else {
                None
            };
            let value = <u64>::new_fuzzed(mutator, constraints.as_ref());
            if let Some(ref mut max_size) = max_size {
                *max_size -= value.serialized_size();
            }
            let field_offset = unsafe {
                ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                    let PacketData { ref offset, .. } = *x;
                    offset
                })
            }
            .get_byte_offset() as isize;
            unsafe {
                let field_ptr = (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut u64;
                std::ptr::write(field_ptr, value);
            }
            let constraints = if let Some(ref max_size) = max_size {
                let mut constraints = ::lain::types::Constraints::default();
                constraints.max_size = Some(max_size.clone());
                Some(constraints)
            } else {
                None
            };
            let value = <u64>::new_fuzzed(mutator, constraints.as_ref());
            if let Some(ref mut max_size) = max_size {
                *max_size -= value.serialized_size();
            }
            let field_offset = unsafe {
                ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                    let PacketData { ref length, .. } = *x;
                    length
                })
            }
            .get_byte_offset() as isize;
            unsafe {
                let field_ptr = (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut u64;
                std::ptr::write(field_ptr, value);
            }
            let constraints: Option<
                ::lain::types::Constraints<<Vec<u8> as ::lain::traits::NewFuzzed>::RangeType>,
            > = Some(Constraints {
                min: Some(0),
                max: Some(10),
                weighted: ::lain::types::Weighted::None,
                max_size: max_size.clone(),
            });
            let value = <Vec<u8>>::new_fuzzed(mutator, constraints.as_ref());
            if let Some(ref mut max_size) = max_size {
                *max_size -= value.serialized_size();
            }
            let field_offset = unsafe {
                ::field_offset::FieldOffset::<PacketData, _>::new(|x| {
                    let PacketData { ref data, .. } = *x;
                    data
                })
            }
            .get_byte_offset() as isize;
            unsafe {
                let field_ptr = (uninit_struct_ptr as *mut u8).offset(field_offset) as *mut Vec<u8>;
                std::ptr::write(field_ptr, value);
            }
        };
        let mut initialized_struct = unsafe { uninit_struct.assume_init() };
        if mutator.should_fixup() {
            initialized_struct.fixup(mutator);
        }
        initialized_struct
    }
}
```

</p></details>

# Mutatable

This generates an implementation of `Mutatable` for the given struct/enum and performs in-place mutations of the the object's fields.

<details><summary>The following is an example of code generated from this macro:</summary>
<p>

```rust
impl ::lain::traits::Mutatable for PacketData {
    #[allow(unused)]
    fn mutate<R: ::lain::rand::Rng>(
        &mut self,
        mutator: &mut ::lain::mutator::Mutator<R>,
        constraints: Option<&Constraints<u8>>,
    ) {
        <UnsafeEnum<PacketType, u32>>::mutate(&mut self.typ, mutator, constraints);
        if mutator.should_early_bail_mutation() {
            if mutator.should_fixup() {
                <UnsafeEnum<PacketType, u32>>::fixup(&mut self.typ, mutator);
            }
            return;
        }
        <u64>::mutate(&mut self.offset, mutator, constraints);
        if mutator.should_early_bail_mutation() {
            if mutator.should_fixup() {
                <u64>::fixup(&mut self.offset, mutator);
            }
            return;
        }
        <u64>::mutate(&mut self.length, mutator, constraints);
        if mutator.should_early_bail_mutation() {
            if mutator.should_fixup() {
                <u64>::fixup(&mut self.length, mutator);
            }
            return;
        }
        <Vec<u8>>::mutate(&mut self.data, mutator, constraints);
        if mutator.should_early_bail_mutation() {
            if mutator.should_fixup() {
                <Vec<u8>>::fixup(&mut self.data, mutator);
            }
            return;
        }
        if mutator.should_fixup() {
            self.fixup(mutator);
        }
    }
}
```
</p></details>

Note the consistent checks for `should_early_bail_mutation`. In some mutator modes it may be useful to only perform fuzzing of a single field. This allows us to perform bailing out early if we've mutated the desired field already.

## Mutatable Useful Attributes

See [the Useful Attributes section for NewFuzzed](#newfuzzed-useful-attributes).

# BinarySerialize

Generates an implementation of `BinarySerialize` that will serialize the given object to a slice, *as well* as generating an implementation of `SerializedSize`. The coupling is strange, but there was never a scenario encountered where you would want one and not the either, so we opted to couple them together.

The following is an example of code generated from this macro:

```rust
impl ::lain::traits::BinarySerialize for PacketData {
    fn binary_serialize<W: std::io::Write, E: ::lain::byteorder::ByteOrder>(&self, buffer: &mut W) {
        use ::lain::byteorder::{BigEndian, LittleEndian, WriteBytesExt};
        use ::lain::traits::SerializedSize;
        let mut bitfield: u64 = 0;
        self.typ.binary_serialize::<_, E>(buffer);
        self.offset.binary_serialize::<_, E>(buffer);
        self.length.binary_serialize::<_, E>(buffer);
        self.data.binary_serialize::<_, E>(buffer);
    }
}
```

For bitfields, we would use the `bitfield` variable and push it once the corresponding bitfield has been properly set.

## BinarySerialize Useful Attributes

- `#[byteorder(big|little)]` overrides the byte ordering for the given field. For example, if the parent data structure is serialized as little-endian, specifying `#[bytorder(big)]` on a field will serialize the child field as big-endian.
- `#[serialized_size(N)]` can be applied to enums to specify their serialized size. This is useful if a variant is smaller than the specified serialized size. In such a scenario the delta bytes would be zeroed.

# VariableSizeObject

Specializes the implementation of `VariableSizeObject` for enums/structs. This is useful for the [NewFuzzed](#NewFuzzed) implementation.

```rust
impl ::lain::traits::VariableSizeObject for PacketData {
    fn is_variable_size() -> bool {
        false
            || <UnsafeEnum<PacketType, u32>>::is_variable_size()
            || <u64>::is_variable_size()
            || <u64>::is_variable_size()
            || <Vec<u8>>::is_variable_size()
    }
}
```

# PostFuzzerIteration

Helper macro for generating an implementation of `PostFuzzerIterationBase` that will call `PostFuzzerIterationBase::on_success` for each field in the struct:

```rust
impl ::lain::traits::PostFuzzerIteration for PacketData {
    fn on_success_for_fields(&self) {
        <UnsafeEnum<PacketType, u32>>::on_success(&self.typ);
        <u64>::on_success(&self.offset);
        <u64>::on_success(&self.length);
        <Vec<u8>>::on_success(&self.data);
    }
}
```

# FixupChildren

Similar to `PostFuzzerIteration`, this is a helper macro for calling `Fixup::fixup` on each of the struct's fields:

```rust
impl ::lain::traits::FixupChildren for PacketData {
    fn fixup_children<R: ::lain::rand::Rng>(&mut self, mutator: &mut Mutator<R>) {
        <UnsafeEnum<PacketType, u32>>::fixup(&mut self.typ, mutator);
        <u64>::fixup(&mut self.offset, mutator);
        <u64>::fixup(&mut self.length, mutator);
        <Vec<u8>>::fixup(&mut self.data, mutator);
    }
}
```
# Module map

## Capabilities

Install `tigr_binformat` with `daomai install tigr_binformat` and import `tigr_binformat` (or `binformat`, the main import, not in release v0.2.1 or earlier). No dependencies since v0.2.0. Verified on Windows x64 and Linux x64. See the [documentation](docs/README.md).

| Task | Public API | Source |
| --- | --- | --- |
| Read and write integers over byte lists with explicit byte order | `put_u8`, `put_u16_be`, `put_u16_le`, `put_u32_be`, `put_u32_le`, `put_u64_be`, `put_u64_le`, `get_u8`, `get_u16_be`, `get_u16_le`, `get_u32_be`, `get_u32_le`, `get_u64_be`, `get_u64_le`, `get_i8`, `get_i16_be`, `get_i16_le`, `get_i32_be`, `get_i32_le`, `get_i64_be`, `get_i64_le`, `join_u32` | `tigr_binformat/_bits.tg` |
| 64-bit wrapping arithmetic and unsigned decimal text for bit patterns | `shl64`, `shr64_logical`, `wrap_add64`, `wrap_sub64`, `wrap_mul64`, `u64_less`, `u64_to_text`, `u64_from_text`, `u64_text_ok` | `tigr_binformat/_bits.tg` |
| IEEE 754 binary16/32/64 bit conversions | `f64_bits`, `f64_from_bits`, `f32_to_bits`, `f32_of_bits`, `f16_to_f64_bits`, `f32_to_f64_bits`, `f64_to_f32_bits_exact`, `f64_to_f16_bits_exact` | `tigr_binformat/_bits.tg` |
| UTF-8 validation and conversion that keeps NUL | `utf8_valid`, `utf8_encode`, `utf8_decode` | `tigr_binformat/_bits.tg` |
| Hexadecimal text of byte lists | `bytes_to_hex`, `hex_to_bytes`, `hex_valid` | `tigr_binformat/_bits.tg` |
| Dynamic value tree shared by the MessagePack and CBOR codecs, with a text notation | `Value`, `ValueResult`, `K_*`, `v_*`, `array_push`, `map_put`, `map_find_str`, `map_get_str`, `as_text`, `text_is_valid`, `value_eq`, `value_to_text`, `value_from_text` | `tigr_binformat/_value.tg` |
| Version 0.1 hexadecimal-string protobuf helpers and `Person` | `encode_varint`, `encode_varint_i32_wire`, `varint_len_at`, `varint_value_at`, `make_tag`, `encode_tag`, `encode_varint_field`, `encode_string_field`, `Person`, `person_serialize_to_string`, `person_wire_is_well_formed`, `person_parse_from_string`, `byte_to_hex`, `hex_to_byte_at`, `hex_byte_len`, `str_to_hex`, `hex_to_str`, `WIRE_VARINT`, `WIRE_LENGTH_DELIMITED` | `tigr_binformat/_legacy.tg` |

## Source ownership

- `binformat/__init__.tg`: main import, re-exports `tigr_binformat`
- `binformat/docs/`: user documentation
- `tigr_binformat/__init__.tg`: public re-exports
- `tigr_binformat/_bits.tg`: byte, integer, float, UTF-8, hexadecimal primitives
- `tigr_binformat/_value.tg`: `Value` tree and notation
- `tigr_binformat/_legacy.tg`: 0.1 helpers (the hexadecimal and UTF-8 functions formerly imported from `tigr_bytesutil` are defined here)
- `tests/test_binformat.tg`: known-answer tests

## Dependencies

None. Version 0.1.x depended on `tigr_bytesutil` (`hexcodec`, `strbytes`); those five helper functions are now local to `_legacy.tg` and keep their names and behavior.

## Consumers

`tigr_protobuf` (v0.2.0), `tigr_msgpack`, `tigr_cbor` import `tigr_binformat`. `DaoMaiViewPhone-Tigr/tools/module-catalog.toml` lists the distribution in its `library-smoke` set; nothing imports it.

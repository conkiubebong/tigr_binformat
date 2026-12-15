# Legacy helpers

These names come from tigr_binformat 0.1 and are kept for compatibility. Wire bytes are a lowercase hexadecimal `str`, not a byte list. For real protobuf messages use `tigr_protobuf`.

| Group | Names |
|---|---|
| Varint | `encode_varint` (non-negative only), `encode_varint_i32_wire`, `varint_len_at`, `varint_value_at` |
| Tags and fields | `WIRE_VARINT`, `WIRE_LENGTH_DELIMITED`, `make_tag`, `encode_tag`, `encode_varint_field`, `encode_string_field` |
| `Person` (name, id, email) | `Person`, `person_serialize_to_string`, `person_wire_is_well_formed`, `person_parse_from_string` |
| Hexadecimal and text | `byte_to_hex`, `hex_to_byte_at`, `hex_byte_len`, `str_to_hex`, `hex_to_str` |

`encode_varint_field` returns an empty string for zero, and `encode_string_field` for an empty string. The decoding functions read lowercase hexadecimal only.

```tigr
from tigr_binformat import Person, person_serialize_to_string, person_wire_is_well_formed, person_parse_from_string

def main() -> None:
    wire: str = person_serialize_to_string(Person("Ada", 1, ""))
    print(wire)                 # 0a034164611001
    if person_wire_is_well_formed(wire):
        p: Person = person_parse_from_string(wire)
        print(p.name, p.id)     # Ada 1

main()
```

## Known limits

Do not use these helpers on untrusted input.

- `person_wire_is_well_formed` returns `False` for many truncated messages, but a message that ends inside a varint (for example `"80"`) stops the program with `index out of range`.
- A negative `id` is serialized, but parsing that message stops the program with `integer overflow in '<<'`.

## Upgrading from 0.1

No name was removed or changed. The five functions that used to come from `tigr_bytesutil` (`byte_to_hex`, `hex_to_byte_at`, `hex_byte_len`, `str_to_hex`, `hex_to_str`) are defined in this module with the same behavior, so the dependency is gone since 0.2.0.

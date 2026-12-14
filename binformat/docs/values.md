# Value tree

`Value` is one node of a dynamic tree, for formats such as MessagePack and CBOR whose types are known only at run time.

## Building values

| Constructor | Node (`kind`) |
|---|---|
| `v_nil()`, `v_bool(flag)` | `K_NIL`, `K_BOOL` |
| `v_int(n)` | `K_INT`, any signed 64-bit integer |
| `v_uint(bits)` | `K_UINT` for 2**63 and above (negative pattern), otherwise `K_INT` |
| `v_negbig(arg)` | the integer `-1 - arg`: `K_INT` when it fits, otherwise `K_NEGBIG` |
| `v_f64(x)`, `v_f64_bits(bits)` | `K_F64` |
| `v_f32_bits(bits)` | `K_F32` |
| `v_str(s)`, `v_str_bytes(data)` | `K_STR` (bytes; `v_str_bytes` does not check UTF-8) |
| `v_bytes(data)` | `K_BYTES` |
| `v_array()`, `v_map()` | `K_ARRAY`, `K_MAP` |
| `v_ext(type, data)` | `K_EXT`, a MessagePack extension |
| `v_tag(tag, content)` | `K_TAG`, a CBOR tag |
| `v_simple(n)` | `K_SIMPLE`, a CBOR simple value |

Always use these constructors. Scalar nodes share empty lists, which makes them cheaper to create, so do not append to the lists of a node directly. Use `array_push(arr, item)` and `map_put(map, key, item)`; both ignore a target of the wrong kind.

Maps are ordered lists of pairs. Keys can be any value and repeats are kept.

## Reading values

A node has the fields `kind`, `i` (integer, bool, float bits, tag, type), `b` (bytes), `items` and `keys`.

| Function | Result |
|---|---|
| `map_find_str(m, name)` | index of the first entry with the text key `name`, or `-1` |
| `map_get_str(m, name)` | that value, or a nil node |
| `as_text(v)` | the string of a `K_STR` node |
| `text_is_valid(v)` | whether a `K_STR` node holds well-formed UTF-8 |
| `value_eq(a, b)` | structural equality; floats compare by bits, so NaN equals the same NaN and `-0.0` differs from `0.0` |

```tigr
import tigr_binformat as bf

def main() -> None:
    tags: bf.Value = bf.v_array()
    bf.array_push(tags, bf.v_int(1))
    bf.array_push(tags, bf.v_bool(True))

    m: bf.Value = bf.v_map()
    bf.map_put(m, bf.v_str("id"), bf.v_uint(-1))
    bf.map_put(m, bf.v_str("tags"), tags)
    print(bf.value_to_text(m))      # M2 s6964 u18446744073709551615 s74616773 A2 i1 T

    found: bf.Value = bf.map_get_str(m, "tags")
    print(found.kind == bf.K_ARRAY, len(found.items))    # True 2

main()
```

## Text notation

`value_to_text` writes a value as one line of prefix tokens, useful for tests and debugging. `value_from_text` parses it and returns a `ValueResult` with `ok` and `value`.

| Token | Meaning |
|---|---|
| `N`, `T`, `F` | nil, true, false |
| `i<dec>` | integer in the signed 64-bit range |
| `u<dec>` | integer from 2**63 to 2**64-1 |
| `m<dec>` | negative integer `-1-<dec>`, below -2**63 |
| `f<8 hex>`, `d<16 hex>` | binary32, binary64 bits |
| `s<hex>`, `b<hex>` | text, byte string |
| `A<n>` then n values | array |
| `M<n>` then n key and value pairs | map |
| `X<dec>` then a value | CBOR tag |
| `E<type>:<hex>` | MessagePack extension |
| `P<dec>` | CBOR simple value |

```tigr
import tigr_binformat as bf

def main() -> None:
    r: bf.ValueResult = bf.value_from_text("A2 i-5 s6869")
    if r.ok:
        print(bf.value_to_text(r.value))       # A2 i-5 s6869
    print(bf.value_from_text("A2 N").ok)       # False

main()
```

**Only parse text you trust.** A non-numeric `E` or `P` token, such as `Px`, stops the program with a `ValueError` instead of returning `ok = False`.

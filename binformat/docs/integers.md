# Integers

## Writing and reading

Each writer appends the low bits of the value; higher bits are dropped.

| Width | Write | Read unsigned | Read signed |
|---|---|---|---|
| 8 | `put_u8` | `get_u8` | `get_i8` |
| 16 | `put_u16_be`, `put_u16_le` | `get_u16_be`, `get_u16_le` | `get_i16_be`, `get_i16_le` |
| 32 | `put_u32_be`, `put_u32_le` | `get_u32_be`, `get_u32_le` | `get_i32_be`, `get_i32_le` |
| 64 | `put_u64_be`, `put_u64_le` | `get_u64_be`, `get_u64_le` | `get_i64_be`, `get_i64_le` |

`_be` is most significant byte first, `_le` least significant first. Signed values are written with the same `put_u*` functions.

```tigr
import tigr_binformat as bf

def main() -> None:
    out: list[int] = []
    bf.put_u16_be(out, 4660)
    bf.put_u32_le(out, -2)
    print(bf.bytes_to_hex(out))          # 1234feffffff
    if len(out) >= 6:
        print(bf.get_u16_be(out, 0))     # 4660
        print(bf.get_i32_le(out, 2))     # -2
        print(bf.get_u32_le(out, 2))     # 4294967294

main()
```

## 64-bit patterns

Tigr's `int` is a signed 64-bit integer and its `<<` traps on overflow. An unsigned 64-bit value is therefore held as its two's-complement bit pattern: values of 2**63 and above look negative. `get_u64_*` and `get_i64_*` return the same result.

| Function | Result |
|---|---|
| `wrap_add64(a, b)`, `wrap_sub64(a, b)`, `wrap_mul64(a, b)` | result modulo 2**64, never traps |
| `shl64(x, n)`, `shr64_logical(x, n)` | shift of the pattern, `0 <= n < 64`; the right shift fills with zeros |
| `u64_less(a, b)` | unsigned `a < b` |
| `join_u32(hi, lo)` | one pattern from two 32-bit halves |
| `u64_to_text(v)` | unsigned decimal text |
| `u64_text_ok(s)` | true for 1 to 20 digits that fit in 64 bits |
| `u64_from_text(s)` | the pattern; call `u64_text_ok` first, it does not validate |

These functions use only `int` arithmetic, no fixed-width types.

```tigr
import tigr_binformat as bf

def main() -> None:
    top: int = bf.shl64(1, 63)
    print(bf.u64_to_text(top))                       # 9223372036854775808
    print(bf.u64_to_text(bf.wrap_sub64(0, 1)))       # 18446744073709551615
    print(bf.u64_less(1, top))                       # True
    text: str = "18446744073709551615"
    if bf.u64_text_ok(text):
        print(bf.u64_from_text(text))                # -1

main()
```

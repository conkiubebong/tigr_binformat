# IEEE 754 floats

| Function | Result |
|---|---|
| `f64_bits(x)` | the 64 bits of a `float` |
| `f64_from_bits(n)` | the `float` with these bits |
| `f32_to_bits(x)` | the 32 bits of `x` rounded to binary32 |
| `f32_of_bits(n)` | the value of a binary32 pattern |
| `f16_to_f64_bits(h)`, `f32_to_f64_bits(w)` | exact widening to binary64 bits |
| `f64_to_f16_bits_exact(bits)`, `f64_to_f32_bits_exact(bits)` | narrower bits, or `-1` when the value does not fit exactly |

The narrowing functions take binary64 **bits**, not a `float`. They let an encoder pick the shortest width that loses nothing. A NaN narrows only when the dropped payload bits are zero.

```tigr
import tigr_binformat as bf

def main() -> None:
    bits: int = bf.f64_bits(1.5)
    print(bf.f64_to_f16_bits_exact(bits))              # 15872
    print(bf.f64_to_f16_bits_exact(bf.f64_bits(1.1)))  # -1
    wide: int = bf.f16_to_f64_bits(15872)
    print(bf.f64_from_bits(wide))                      # 1.5

    out: list[int] = []
    bf.put_u32_be(out, bf.f32_to_bits(1.5))
    print(bf.bytes_to_hex(out))                        # 3fc00000

main()
```

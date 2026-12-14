# UTF-8 and hexadecimal

## UTF-8

| Function | Result |
|---|---|
| `utf8_valid(data)` | true for well-formed UTF-8 (RFC 3629: no overlong forms, no surrogates, at most U+10FFFF) |
| `utf8_encode(s)` | the bytes of a string; NUL is kept as byte 0 |
| `utf8_decode(data)` | the string; NUL is kept, ill-formed input gives U+FFFD |

`utf8_decode` never fails. Call `utf8_valid` first when ill-formed input must be rejected.

## Hexadecimal

| Function | Result |
|---|---|
| `bytes_to_hex(data)` | lowercase, two characters per byte |
| `hex_valid(h)` | true for an even number of hexadecimal digits, either case |
| `hex_to_bytes(h)` | the bytes; it does not validate, so call `hex_valid` first |

## Example

```tigr
import tigr_binformat as bf

def main() -> None:
    data: list[int] = bf.utf8_encode("hi")
    print(bf.bytes_to_hex(data))           # 6869
    text: str = "C3A9"
    if bf.hex_valid(text):
        raw: list[int] = bf.hex_to_bytes(text)
        print(bf.utf8_valid(raw))          # True
        print(len(bf.utf8_decode(raw)))    # 1

main()
```

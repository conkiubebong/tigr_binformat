# tigr-binformat

Byte-level building blocks for binary formats in Tigr, over byte lists (`list[int]`, each element 0 to 255): integers with explicit byte order, 64-bit patterns, IEEE 754 half/single/double conversions, strict UTF-8, hexadecimal text, and a dynamic value tree (`Value`) for MessagePack and CBOR codecs. No dependencies. Verified on Windows x64 and Linux x64.

## Install

```
daomai install tigr-binformat
```

## Quick start

```tigr
import tigr_binformat as bf

def main() -> None:
    out: list[int] = []
    bf.put_u32_be(out, 305419896)
    bf.put_u16_le(out, 4660)
    print(bf.bytes_to_hex(out))    # 123456783412

main()
```

## Imports

| Import | Gives | Docs |
|---|---|---|
| `binformat` | the whole public API (main import, **not in release v0.2.1 or earlier**) | [binformat/docs](binformat/docs/README.md) |
| `tigr_binformat` | the same names; works with every release | [binformat/docs](binformat/docs/README.md) |

| Task | Page |
|---|---|
| Read and write integers, 64-bit arithmetic | [Integers](binformat/docs/integers.md) |
| IEEE 754 bit conversions | [Floats](binformat/docs/floats.md) |
| UTF-8 and hexadecimal text | [Text](binformat/docs/text.md) |
| Dynamic values and their text notation | [Value tree](binformat/docs/values.md) |
| 0.1 protobuf helpers, `Person`, upgrading | [Legacy helpers](binformat/docs/legacy.md) |

Licence: [MIT](binformat/LICENSE).

# tigr-binformat documentation

- [Integers](integers.md): byte order, signed and unsigned values, 64-bit patterns
- [Floats](floats.md): IEEE 754 binary16, binary32 and binary64 bits
- [Text](text.md): UTF-8 and hexadecimal
- [Value tree](values.md): `Value`, maps and arrays, the text notation
- [Legacy helpers](legacy.md): the 0.1 protobuf helpers, `Person`, upgrading from 0.1

## Conventions

- Bytes are a `list[int]` with every element from 0 to 255.
- Readers take `(data, pos)`. The caller checks `pos + width <= len(data)`; reading past the end stops the program with `index out of range`.
- Writers append to a list you pass in. There is no cursor object.

## Imports

`tigr_binformat` works with every release. `binformat` exports the same names and is the module's main import; it is not part of release v0.2.1 or earlier, so with those releases use `tigr_binformat`. The examples in these pages use `tigr_binformat`.

## Platforms

Verified on Windows x64 and Linux x64. The module has no dependencies (0.1.x needed `tigr-bytesutil`).

## Testing

From the repository root:

```sh
daomai run --path . tests/test_binformat.tg
```

The test prints the number of passed and failed checks and exits with status 1 on a failure.

## Origin

Written for this repository from the IEEE 754, RFC 3629 (UTF-8) and protobuf encoding specifications. No third-party code. Licensed under [MIT](../LICENSE). Source layout: [MODULE_MAP.md](../MODULE_MAP.md).

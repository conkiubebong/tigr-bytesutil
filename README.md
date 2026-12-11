# tigr-bytesutil

Read integers and convert byte buffers, text and hexadecimal.

## Capabilities

Install `tigr-bytesutil` with `daomai install tigr-bytesutil`. Import `byteints`, `hexcodec` or `strbytes`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Read and write fixed-width little- and big-endian integers | `byteints.u16le_at`, `u32le_at`, `u32be_checked_at`, `u64le_checked_at`, `u64be_checked_at`, and `append_u32*` / `append_u64*` | `bytes_utils/numeric/endian.tg` |
| Encode raw bytes as lowercase hex or decode hex pairs | `hexcodec.bytes_to_hex`, `hex_to_bytes`, `hex_to_byte_at` | `bytes_utils/encoding/hex.tg` |
| Convert Unicode text to hex-encoded UTF-8 and back | `strbytes.str_to_hex`, `hex_to_str`, `utf8_encode_codepoint_hex` | `bytes_utils/encoding/text.tg` |

Checked integer reads zero-fill beyond the supplied logical length. Hex decoding expects complete lowercase pairs and maps unrecognized digits to zero. Text decoding expects valid UTF-8.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-bytesutil
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-bytesutil/releases/latest) to `daomai install`.

## Import

Save as `app.tg` and run `daomai run app.tg` after installation.

```tigr
from byteints import u16le_at
from hexcodec import hex_to_bytes
from strbytes import str_to_hex

print(u16le_at(hex_to_bytes("3412"), 0))
print(str_to_hex("Tigr"))
```

This prints `4660` and `54696772`. There are no external module dependencies.

The source tree keeps public entry files in `bytes_utils/exports/`. The release ZIP exposes the names listed above directly.

## Test

From this checkout, run the release-profile test.

```sh
daomai build tests/smoke_test.tg --path . --path bytes_utils/exports --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64, linux-x64.

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE-APACHE](LICENSE-APACHE), [LICENSE-MIT](LICENSE-MIT)

## API reference

Import symbols from the module named in each heading. Byte buffers are `list[int]` with values in `0..255`.

### `hexcodec`

- `hex_char_to_nibble(c)` decodes a lowercase digit. Unrecognized characters become zero.
- `hex_nibble_to_char(n)` encodes an integer in `0..15` as one lowercase digit.
- `byte_to_hex(b)` encodes one byte as two lowercase digits.
- `hex_to_byte_at(h, pos)` reads the pair starting at character offset `pos`. The caller must supply both characters.
- `hex_byte_len(h)` counts complete pairs, rounding down for odd lengths.
- `bytes_to_hex(data)` encodes a byte list as lowercase hex.
- `hex_to_bytes(h)` decodes an even-length lowercase hex string. Validate the input first when invalid digits must be rejected.

### `strbytes`

- `utf8_encode_codepoint_hex(cp)` encodes one Unicode scalar value as UTF-8 bytes represented in hex.
- `str_to_hex(s)` encodes the string's UTF-8 bytes in lowercase hex.
- `hex_to_str(hex_str)` decodes hex-encoded UTF-8 to text. Pass valid hex and a complete, valid UTF-8 sequence.

### `byteints`

Use nonnegative offsets. For reads accepting `total_len`, pass a logical length no greater than the physical length. The checked reads zero-fill bytes beyond the logical end.

- `byte_at(data, total_len, idx)` reads an individual byte or returns zero past the logical end.
- `u16le_at(data, i)` reads two little-endian bytes as an `int`. The caller supplies the full window.
- `u32le_at(data, i)` reads four little-endian bytes as an `int`. The caller supplies the full window.
- `u32be_checked_at(data, total_len, base)` reads four big-endian bytes as `u32`.
- `u64le_checked_at(data, total_len, base)` reads eight little-endian bytes as `u64`.
- `u64be_checked_at(data, total_len, base)` reads eight big-endian bytes as `u64`.
- `append_u32be(v, out)` appends a `u32` as four big-endian bytes.
- `append_u32le(v, out)` appends the low four bytes of an `int` in little-endian order.
- `append_u64le(v, out)` appends a `u64` as eight little-endian bytes.
- `append_u64be(v, out)` appends a `u64` as eight big-endian bytes.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.


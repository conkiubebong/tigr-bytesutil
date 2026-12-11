# Module map

## Capabilities

Install `tigr-bytesutil` with `daomai install tigr-bytesutil`. Import `byteints`, `hexcodec` or `strbytes`. There are no external module dependencies. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Read and write fixed-width little- and big-endian integers | `byteints.u16le_at`, `u32le_at`, `u32be_checked_at`, `u64le_checked_at`, `u64be_checked_at`, and `append_u32*` / `append_u64*` | `bytes_utils/numeric/endian.tg` |
| Encode raw bytes as lowercase hex or decode hex pairs | `hexcodec.bytes_to_hex`, `hex_to_bytes`, `hex_to_byte_at` | `bytes_utils/encoding/hex.tg` |
| Convert Unicode text to hex-encoded UTF-8 and back | `strbytes.str_to_hex`, `hex_to_str`, `utf8_encode_codepoint_hex` | `bytes_utils/encoding/text.tg` |

Checked integer reads zero-fill beyond the supplied logical length. Hex decoding expects complete lowercase pairs and maps unrecognized digits to zero. Text decoding expects valid UTF-8.

See the [consumer example](README.md#import).

Generated from the current .tg source tree for **tigr-bytesutil**.

- Distribution/import identifiers: `byteints, hexcodec, strbytes`

## Source ownership

- `bytes_utils/encoding/hex.tg`
- `bytes_utils/encoding/text.tg`
- `bytes_utils/exports/byteints.tg`
- `bytes_utils/exports/hexcodec.tg`
- `bytes_utils/exports/strbytes.tg`
- `bytes_utils/numeric/endian.tg`

## Public API

- `bytes_utils/encoding/hex.tg` — `byte_to_hex(b: int)`
- `bytes_utils/encoding/hex.tg` — `bytes_to_hex(data: list[int])`
- `bytes_utils/encoding/hex.tg` — `hex_byte_len(h: str)`
- `bytes_utils/encoding/hex.tg` — `hex_char_to_nibble(c: str)`
- `bytes_utils/encoding/hex.tg` — `hex_nibble_to_char(n: int)`
- `bytes_utils/encoding/hex.tg` — `hex_to_byte_at(h: str, pos: int)`
- `bytes_utils/encoding/hex.tg` — `hex_to_bytes(h: str)`
- `bytes_utils/encoding/text.tg` — `hex_to_str(hex_str: str)`
- `bytes_utils/encoding/text.tg` — `str_to_hex(s: str)`
- `bytes_utils/encoding/text.tg` — `utf8_encode_codepoint_hex(cp: int)`
- `bytes_utils/numeric/endian.tg` — `append_u32be(v: u32, out: list[int])`
- `bytes_utils/numeric/endian.tg` — `append_u32le(v: int, out: list[int])`
- `bytes_utils/numeric/endian.tg` — `append_u64be(v: u64, out: list[int])`
- `bytes_utils/numeric/endian.tg` — `append_u64le(v: u64, out: list[int])`
- `bytes_utils/numeric/endian.tg` — `byte_at(data: list[int], total_len: int, idx: int)`
- `bytes_utils/numeric/endian.tg` — `u16le_at(data: list[int], i: int)`
- `bytes_utils/numeric/endian.tg` — `u32be_checked_at(data: list[int], total_len: int, base: int)`
- `bytes_utils/numeric/endian.tg` — `u32le_at(data: list[int], i: int)`
- `bytes_utils/numeric/endian.tg` — `u64be_checked_at(data: list[int], total_len: int, base: int)`
- `bytes_utils/numeric/endian.tg` — `u64le_checked_at(data: list[int], total_len: int, base: int)`

## Dependencies

- `bytes_utils/encoding/text.tg` → `hexcodec`
- `bytes_utils/exports/byteints.tg` → `bytes_utils.numeric.endian`
- `bytes_utils/exports/hexcodec.tg` → `bytes_utils.encoding.hex`
- `bytes_utils/exports/strbytes.tg` → `bytes_utils.encoding.text`
- `bytes_utils/exports/strbytes.tg` → `hexcodec`

# crc-emela

CRC-32, CRC-32C and Adler-32 checksums for [Emela](https://emela.dev).

- CRC-32 as in zlib, gzip, PNG and ZIP; CRC-32C (Castagnoli) as in iSCSI, ext4 and SCTP; Adler-32 as in zlib streams
- One-shot over `Bytes` or a `String` (UTF-8), or streaming in chunks
- Table-driven, pure Emela; works on every target: `js`, `native` and `wasm`

Checksums catch accidental changes. They are not cryptographic hashes.

## Install

```toml
[dependencies]
"github.com/Allianaab2m/crc-emela" = "v0.1.0" # x-release-please-version
```

The root module is `Crc`.

## Usage

```emela
import Crc.{Crc32}
import Std.Bytes.{Bytes}
import Std.Console.{Console, SystemConsole}

fn main() {
  with SystemConsole {
    console <- Console
    console.print_line(Crc.to_hex(Crc.crc32_string("123456789")))   # "cbf43926"
    console.print_line(Crc.to_hex(Crc.crc32c_string("123456789")))  # "e3069283"
    console.print_line(Crc.to_hex(Crc.adler32_string("Wikipedia"))) # "11e60398"

    # Large data, in chunks
    streamed = Crc.new(Crc32)
      |> Crc.update(Bytes.encode_utf8("1234"))
      |> Crc.update(Bytes.encode_utf8("56789"))
      |> Crc.finish
    console.print_line(Crc.to_unsigned_string(streamed))            # "3421780262"
  }
}
```

## API

| Declaration | Signature | Description |
|---|---|---|
| `Algorithm` | `enum Algorithm { Crc32, Crc32c, Adler32 }` | Which checksum |
| `checksum` | `(algorithm: Algorithm, data: Bytes) -> Int` | The checksum of `data` |
| `crc32` / `crc32c` / `adler32` | `(data: Bytes) -> Int` | The same, for one algorithm |
| `crc32_string` / `crc32c_string` / `adler32_string` | `(s: String) -> Int` | Of the UTF-8 encoding of `s` |
| `Hasher` | `opaque type Hasher` | A checksum in progress |
| `new` | `(algorithm: Algorithm) -> Hasher` | A hasher that has seen nothing |
| `update` | `(h: Hasher, data: Bytes) -> Hasher` | After the bytes of `data` |
| `update_string` | `(h: Hasher, s: String) -> Hasher` | After the UTF-8 encoding of `s` |
| `finish` | `(h: Hasher) -> Int` | The checksum so far. `h` can still be updated |
| `algorithm` | `(h: Hasher) -> Algorithm` | The algorithm of `h` |
| `to_hex` | `(checksum: Int) -> String` | 8 lowercase hex digits (`"cbf43926"`) |
| `to_unsigned_string` | `(checksum: Int) -> String` | Decimal, 0 to 4294967295 |

### Checksums are `Int`

Emela's `Int` has 32 bits and is signed, so a checksum of 2^31 or more is negative (the CRC-32 of `"123456789"`, 0xCBF43926, is `-873187034`). Compare checksums as Ints; show them with `to_hex` or `to_unsigned_string`. This moves to `UInt` once Emela releases it.

## Testing

```sh
emela test                 # js
emela test --target native
emela test --target wasm   # needs wasmtime
```

## Releasing

Commits follow Conventional Commits. Every push to main updates a release PR (release-please); merging it bumps `Pome.toml`, tags `vX.Y.Z` and publishes a GitHub Release. In 0.x, `feat!:` and `fix!:` bump the minor version, and `feat:` and `fix:` the patch version.

## License

MIT

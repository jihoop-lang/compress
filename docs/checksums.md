# CRC-32 and Adler-32

## Compare two inputs

From a compress checkout, run the example with a single argument.

```sh
jihoop run examples/checksum.jhp -- hello
jihoop run examples/checksum.jhp -- "한글"
```

The first command checks five bytes. The second checks the six bytes of
the two UTF-8 syllables and prints the following values.

```text
Bytes 6
CRC-32 0x90b9ad65
Adler-32 0x0f9b0441
```

## Check a known value

After [adding compress](start.md), save this as the project entry. Run `jihoop run`. Both comparisons should pass with no output and status 0.

```jihoop
import compress
import std.bytes { length }

fn main() -> i64 {
    let data = "hello"
    let bytes = length(data)
    if compress.crc32(data, bytes) != 0x3610a686 { return 1 }
    if compress.adler32(data, bytes) != 0x062c0215 { return 2 }
    0
}
```

## Which bytes count?

Both functions read exactly the supplied byte length. `length` stops at the first zero byte. For binary input, pass the actual byte count, including any embedded zeros. A newline changes the checksum. For zero bytes, CRC-32 returns 0 and Adler-32 returns 1.

## During decompression

The [wrapper decoders](formats.md) already verify these fields against the decoded output. When using gzip with several members, each checksum covers its own member.

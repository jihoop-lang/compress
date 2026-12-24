# CRC-32 and Adler-32

After [adding compress](start.md), save this as the project entry. Run `jbuild run`. Both comparisons should pass with no output and status 0.

```jihoop
import compress

fn main() -> i64 {
    let data = "hello"
    if compress.crc32(data, 5) != 0x3610a686 { return 1 }
    if compress.adler32(data, 5) != 0x062c0215 { return 2 }
    0
}
```

## Which bytes count?

Both functions read exactly the supplied byte length. In this example it excludes the final string terminator. A newline changes the checksum. For zero bytes, CRC-32 returns 0 and Adler-32 returns 1.

## During decompression

The [wrapper decoders](formats.md) already verify these fields against the decoded output. When using gzip with several members, each checksum covers its own member.

# compress

Encode and decode DEFLATE and zlib, or decode gzip, with a buffer whose size you control.

- [Decode hello](start.md)
- [Examples](#examples)

## Guides

- [Choose a format](formats.md) ![](@/jihoop/folder.svg) Identify the wrapper and decide how to handle trailing bytes or joined members.
- [Bound the output](buffers.md) ![](@/jihoop/chip.svg) Size the encoded stream and handle a short destination when decoding.
- [Checksums](checksums.md) ![](@/jihoop/review.svg) Calculate CRC-32 and Adler-32 over an exact range of bytes.

## Examples

Use the same five output bytes to test a successful decode, a short buffer and a checksum.

### Decode hello

```jihoop
var buf = zeroed([5]u8)
let src = "\xcb\x48\xcd\xc9\xc9\x07\x00"
let n = compress.inflate(src, 7, &buf[0], 5)
```

The result is 5. Only the first five bytes belong to the output. [Get started →](start.md)

### One byte short

```jihoop
var buf = zeroed([4]u8)
let n = compress.inflate(src, 7, &buf[0], 4)
if n < 0 { return 1 }
```

Use the same source. Discard the buffer when the function returns −1. [Bound the output →](buffers.md)

### Check five bytes

```jihoop
let data = "hello"
let crc = compress.crc32(data, 5)
let sum = compress.adler32(data, 5)
```

Expect `0x3610a686` and `0x062c0215`, respectively. [Checksums →](checksums.md)

## Resources

- [Troubleshooting](troubleshooting.md) Find a format mismatch or unexpected extra data.
- [image](https://jihoop-lang.github.io/image/) See where PNG uses zlib.
- [GitHub ↗](https://github.com/jihoop-lang/compress) Browse the compress source, examples and test plan.

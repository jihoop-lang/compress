# compress 0.1.2

[Manual](https://jihoop-lang.github.io/compress/) · [한국어](README.ko.md) · [Public API](mod.jhp) · [Test plan](build.jbuild)

Bounded decompression in Jihoop. Use raw DEFLATE, zlib or gzip without
a system library. The package also supplies CRC-32 and Adler-32 checksums.

## Try your own text

From this checkout, run `jbuild run examples/checksum.jhp -- hello`.
The [example](examples/checksum.jhp) prints the byte count and both checksums.

```text
Bytes 5
CRC-32 0x3610a686
Adler-32 0x062c0215
```

Change `hello` to `Hello` and compare the two lines of hexadecimal digits.
Quote text with spaces. With UTF-8 input, `"한글"` takes six bytes.

## Add to a project

Run this command in the directory containing `jihoop.jihoop`. Commit the
generated lock file alongside the manifest.

```sh
jihoop add compress git https://github.com/jihoop-lang/compress.git tag v0.1.2
```

## Decode a stream

To use local sources instead, add `dep compress path "../compress"` to
`jihoop.jihoop`. The input and destination buffers must be disjoint.

```jihoop
import compress
import std.io { write_all }

fn main() -> i64 {
    var buf = zeroed([5]u8)
    let src = "\xcb\x48\xcd\xc9\xc9\x07\x00"
    let n = compress.inflate(src, 7, &buf[0], 5)
    if n != 5 || !write_all(1, &buf[0], n) { return 1 }
    0
}
```

`inflate`, `zlib` and `gzip` take a pointer and byte length followed by
a destination pointer and capacity. They return the decoded length or
−1 for malformed input, a checksum mismatch or insufficient space.
Discard partial output on error. The caller chooses the memory limit.
Raw DEFLATE and zlib accept one complete stream without trailing bytes.
Preset dictionaries are unsupported. gzip verifies each concatenated
member. The library currently only decodes.

Use `compress.crc32(data, size)` or `compress.adler32(data, size)` on a
readable byte range. [compress.prefix](prefix.jhp) shares bit input and
canonical Huffman tables between DEFLATE and the image package's VP8L
decoder. Start with a zeroed Reader, set data and size and check failed
after reading fields of 0–32 bits. Keep the symbol storage alive while
using a Tree. Check build before reading symbols. Empty and single-bit
trees require format-specific validation.

## Check a change

Run `jbuild run` in this checkout to print `hello` on Linux x86-64 or
AArch64, macOS on Apple Silicon or Windows x64. The example also builds
for WASI Preview 1. Its input lives in memory, so it needs no preopened
directory.

Use `jbuild test examples/hello checksum/text` to check the native output.
With Jihoop Script, `jbuild test targets/cross` builds both examples and
checks the executable format for all five targets.

From the workspace root, run `jbuild -C compress test --list`, then
`jbuild -C compress test inflate/blocks wrappers/zlib prefix/codes`.
Check the image consumer with `jbuild -C image test codecs/png codecs/webp`
after updating its dependency.

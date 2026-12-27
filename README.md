# compress 0.1.2

[Manual](https://jihoop-lang.github.io/compress/) · [한국어](README.ko.md) · [Public API](mod.jhp) · [Test plan](tests/main.jhp)

Bounded decompression in Jihoop. Use raw DEFLATE, zlib or gzip without
a system library. The package also supplies CRC-32 and Adler-32 checksums.

Use a [Jihoop build from main](https://github.com/jihoop-lang/jihoop/tree/main).
The catalog and project tasks were added after the `v0.19.0` tag.
Check for them with `jihoop tool search compress` and `jihoop ci --list`.

## Try your own text

From this checkout, run `jihoop run examples/checksum.jhp -- hello`.
The [example](examples/checksum.jhp) prints the byte count and both checksums.

```text
Bytes 5
CRC-32 0x3610a686
Adler-32 0x062c0215
```

Change `hello` to `Hello` and compare the two lines of hexadecimal digits.
Quote text with spaces. With UTF-8 input, `"한글"` takes six bytes.

With native tool commands, you can install the example from this library.

```sh
jihoop install . --entry examples/checksum.jhp --offline
jihoop tool run checksum -- "한글"
jihoop tool remove checksum
```

## Add to a project

Run `jihoop add compress` beside `project.jhp` to lock a commit from `main`.
The full command is `jihoop add compress git https://github.com/jihoop-lang/compress.git branch main`.
To select version 0.1.2 instead, run

```sh
jihoop add compress git https://github.com/jihoop-lang/compress.git tag v0.1.2
```

Commit `project.jhp` and `jihoop.lock` together.

## Decode a stream

To use local sources, run `jihoop add compress path ../compress` in a
neighboring project. The input and destination buffers must be disjoint.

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

Run `jihoop run examples/hello.jhp` in this checkout to print `hello` on Linux x86-64 or
AArch64, macOS on Apple Silicon or Windows x64. The example also builds
for WASI Preview 1. Its input lives in memory, so it needs no preopened
directory.

Use a Jihoop compiler with native project commands to run the
[build targets](build.jhp), [tests](tests/main.jhp) and [CI job](ci.jhp).
Each command below works offline from this checkout.

```sh
jihoop build --offline
jihoop build checksum --offline
jihoop ci check --offline --target wasm32
jihoop test --list
jihoop test --show inflate/blocks
jihoop test --offline examples/hello checksum/text
jihoop test --offline -O3 inflate/invalid wrappers/zlib prefix/codes
jihoop test --offline -O3 targets/cross
```

The [optional](tests/optional.jhp) `targets/cross` case builds both
examples for five targets and checks each executable with
`std.testing.expect_image`. `jihoop ci --offline` checks the library, builds
the default example, runs the default groups at `-O0` and `-O3` and then
runs `targets/cross` at `-O3`. From the workspace root, use `jihoop -C compress test --list`.

The [workflow](.github/workflows/test.yml) builds the compiler from its bundled seed and runs [ci.jhp](ci.jhp).

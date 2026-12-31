# compress 0.2.0

[Manual](https://jihoop-lang.github.io/compress/) · [Korean](README.ko.md) · [Public API](mod.jhp) · [Test plan](tests/main.jhp)

Encode and decode raw DEFLATE and zlib, and decode gzip in Jihoop without
a system library. The package also supplies CRC-32 and Adler-32 checksums.

Use [Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) or later.
Check the catalog with `jihoop tool search compress` and list this
project's jobs with `jihoop ci --list`.

## Try your own text

From this checkout, run `jihoop run examples/checksum.jhp -- hello`.
The [example](examples/checksum.jhp) prints the byte count and both checksums.

```text
Bytes 5
CRC-32 0x3610a686
Adler-32 0x062c0215
```

Change `hello` to `Hello` and compare the two lines of hexadecimal digits.
Quote text with spaces. With UTF-8 input, `"naïve"` takes six bytes.

You can also install the example as a command.

```sh
jihoop install . --entry examples/checksum.jhp --offline
jihoop tool run checksum -- "naïve"
jihoop tool remove checksum
```

## Add to a project

Run `jihoop add compress` beside `project.jhp` to lock a commit from `main`.
The full command is `jihoop add compress git https://github.com/jihoop-lang/compress.git branch main`.
Commit `project.jhp` and `jihoop.lock` together so each build uses the same
revision with compile-time bounds checks.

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
member.

## Encode a stream

Use `deflate_bound(size)` or `zlib_bound(size)` to reserve space for a complete
stream. Each returns −1 for a negative size or a bound that would overflow
`i64`. For a five-byte input, `zlib_bound(5)` is 16.

```jihoop
var encoded = zeroed([16]u8)
let n = compress.zlib_encode("hello", 5, &encoded[0], encoded.len)
```

`deflate` writes raw DEFLATE. `zlib_encode` adds a zlib header and Adler-32.
Both use LZ77 matches within a 32 KiB window and fixed Huffman codes.
They choose stored blocks if those take no more space. The encoder uses
an 8 KiB local match table and allocates no heap memory.

Keep the caller-owned input and output disjoint. A null input is valid
only for zero bytes. Use the first `n` bytes on success, 13 in this example.
A smaller buffer works when the actual stream fits. Discard partial output
on −1, including when capacity is too small. Run
`jihoop run --offline examples/roundtrip.jhp` to [compress and restore
28 bytes of text](examples/roundtrip.jhp) with a 24-byte encoded buffer.

## Checksums and prefix codes

Use `compress.crc32(data, size)` or `compress.adler32(data, size)` on a
readable byte range. [compress.prefix](prefix.jhp) shares bit input and
canonical Huffman tables between DEFLATE and the image package's VP8L
decoder. Start with a zeroed Reader, set data and size and check failed
after reading fields of 0–32 bits. Keep the symbol storage alive while
using a Tree. Check build before reading symbols. Empty and single-bit
trees require format-specific validation.

## Checked checksums

[mod.jhp](mod.jhp) imports the checked `nibble` operation and evaluates
all 16 entries of the CRC table at compile time. Both the short and long
input paths start with that table.

[checksum.jihoop](checksum.jihoop) accepts a read-only buffer or window.
Both functions have the signature `(buf : &Bytes) : u32 ! State`. Pass
`&data` to either one. The compiler rejects writes, I/O and allocation
inside these functions. The [command](examples/checksum.jihoop) handles
input and output.

The zlib decoder, encoder and checked command share one Adler-32 loop.
The systems entry reads a slice directly from the caller's buffer.
The checked loop borrows successive 64 KiB windows without copying.
Using two `u64` sums lets it reduce modulo 65521 once per window.
The [range test](tests/checksum.jhp) compares the result with a separate
byte-at-a-time reference on both sides of each window boundary.

```sh
jihoop build checked_checksum --offline
out/checked-checksum "hello world"
jihoop test --offline -O3 checked checksum/adler_ranges
```

The [window test](tests/window.jihoop) checks a binary payload starting
at byte one without copying it. The `nibbleMatches` proof checks the CRC
update against four single-bit steps for every 32-bit input. To replay
that statement independently, run these commands after the build.

```sh
jihoop check --offline --cubical-proof out/crc.jcube checksum.jihoop
jihoop check --offline --cubical-goals out/crc.jgoals checksum.jihoop
jproof out/crc.jcube out/crc.jgoals
```

### Measure Adler-32

The [benchmark](bench/adler.jhp) builds three loops with one compiler.
It compares the pointer loop from `4e6bfe3`, the [earlier checked
loop](bench/adler_prior.jihoop) from `201bcb8` and the current public
API. Each reads the same 8 MiB. The benchmark discards a warmup,
rotates the first loop over 21 trials and checks that all sums agree.
It prints median nanoseconds and a final checksum of `198488852`.

```sh
jihoop build --offline -O3 bench/adler.jhp -o out/adler
out/adler
```

On a shared Linux x86-64 host with an AMD EPYC 9V74, three runs with
Jihoop `9b08cdcd` and `taskset -c 1 out/adler` gave these median ranges.

| Loop | Median for 8 MiB |
| --- | --- |
| Pointer | 9.40–12.92 ms |
| Checked, 4 KiB | 29.86–31.35 ms |
| Checked, 64 KiB | 9.22–10.79 ms |

The pointer and current ranges overlap. CPU load and input size affect
the results. This comparison isolates algorithm changes within one compiler.

## Check a change

Run `jihoop run examples/hello.jhp` in this checkout to print `hello` on Linux x86-64 or
AArch64, macOS on Apple Silicon or Windows x64. The example also builds
for WASI Preview 1. Its input lives in memory, so it needs no preopened
directory.

Use Jihoop to run the [build targets](build.jhp), [tests](tests/main.jhp)
and [CI job](ci.jhp).
Each command below works offline from this checkout.

```sh
jihoop build --offline
jihoop build checksum --offline
jihoop build roundtrip --offline
jihoop ci check --offline --target wasm32
jihoop test --list
jihoop test --show inflate/blocks
jihoop test --offline examples/hello checksum/text
jihoop test --offline encode examples/roundtrip
jihoop test --offline -O3 inflate/invalid wrappers/zlib prefix/codes
jihoop test --offline -O3 targets/cross
```

The [optional](tests/optional.jhp) `targets/cross` case builds all three
examples for five targets and checks each executable with
`std.testing.expect_image`. `jihoop ci --offline` checks the library, builds
the default example, runs the default groups at `-O0` and `-O3` and then
runs `targets/cross` at `-O3`. From the workspace root, use `jihoop -C compress test --list`.

The [workflow](.github/workflows/test.yml) builds the compiler from its bundled seed and runs [ci.jhp](ci.jhp).

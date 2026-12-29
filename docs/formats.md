# Choose a format

Choose the function from the format that produced the bytes. All three accept the same arguments. The wrapper determines what must be checked before returning the output.

| Input | Function | End of input |
| --- | --- | --- |
| Raw DEFLATE | `inflate` | One stream and no extra bytes |
| zlib | `zlib` | One stream with a matching Adler-32 |
| gzip | `gzip` | One or more complete members, each with CRC-32 and size |

## A PNG example

A PNG carries zlib data across its IDAT chunks. Pass the concatenated IDAT payload, excluding the PNG chunk lengths, tags and CRCs. The result still contains filter bytes. Use [image](https://jihoop-lang.github.io/image/bitmap/) for finished pixels.

## Unsupported input

Preset zlib dictionaries and extra bytes after a raw or zlib stream cause an error. A damaged second gzip member invalidates the whole call.

## Write a stream

Use `deflate_bound(size)` with `deflate` and `zlib_bound(size)` with `zlib_encode`. The bound includes the final block, even for empty input. Keep the two buffers disjoint and use only the returned byte count. A negative size, an overflowing bound or insufficient space returns −1. Only decoding is available for gzip.

The encoder searches the preceding 32 KiB for matches up to 258 bytes long. It uses fixed Huffman codes when they save space and stored blocks otherwise. For a PNG, encode the complete filtered scanline data as one zlib stream before splitting it into IDAT chunks. [Choose a buffer size →](buffers.md)

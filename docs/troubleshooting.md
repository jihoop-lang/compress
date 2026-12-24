# Troubleshooting

## Why does inflate return −1?

Discard partial output. Check the capacity and exact input length. Use `compress.zlib` for a zlib wrapper and `compress.gzip` for gzip members. A bad checksum also fails.

## Several streams in one file

`gzip` verifies consecutive members. For raw DEFLATE or zlib, pass one complete stream per call. Exclude trailing bytes. Preset dictionaries are unsupported.

[Decode a seven-byte stream](start.md) · [Reference](https://github.com/jihoop-lang/compress/blob/main/README.md)

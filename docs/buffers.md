# Size the output buffer

Start with the [seven-byte example](start.md). Keep the input and output in separate storage. The input size includes the final zero byte of the stream. A string length function would stop too early.

## Capacity and length

Give `inflate(data, size, dst, cap)` the number of readable input bytes and the actual writable capacity. A nonnegative result counts the output bytes. There is no extra terminator. Write only that many bytes, even when the buffer is larger.

| Input bytes | Capacity | Result |
| --- | --- | --- |
| 7 | 5 | 5, exactly `hello` |
| 7 | 4 | −1, too little space |
| 6 | 5 | −1, truncated input |

## Failure

Discard partial output on −1. A corrupt input and a small destination have the same result. Choose a fixed maximum before decoding. Repeatedly growing the buffer can waste memory even if the input can never succeed.

## Encoding under a limit

The raw DEFLATE bound allows five bytes of overhead per 65,535 input bytes and at least one block. The zlib bound adds six more bytes. You may supply a smaller capacity when you only want the compressed result if it fits.

```jihoop
let text = "Jihoop Jihoop Jihoop Jihoop\n"
var packed = zeroed([24]u8)
let n = compress.zlib_encode(text, 28, &packed[0], packed.len)
if n < 0 { return 1 }
```

Here `zlib_bound(28)` is 39, and the actual stream occupies 18 bytes. Pass `n` to `zlib` when decoding. The remaining six bytes of the destination do not belong to the stream.

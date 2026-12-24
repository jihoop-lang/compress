# Decode a seven-byte stream

Run this beside `jihoop.jihoop`. Save the program below as the package entry point in a fresh project.

```sh
jihoop add compress git https://github.com/jihoop-lang/compress.git tag v0.1.1
```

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

Run `jbuild run`. The seven compressed bytes produce `hello` without a newline. Change the last argument to 4 to see the failure path. Keep the input and output separate.

[Troubleshooting](troubleshooting.md)

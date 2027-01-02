# Decode a seven-byte stream

Use Git and [Jihoop main](https://github.com/jihoop-lang/jihoop/tree/main).
Run these commands beside `project.jhp` in a fresh project.

```sh
jihoop tool search compress
jihoop add compress
```

Commit `project.jhp`. Run `jihoop fetch` to refresh `main`.
Save the program below as the package entry point.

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

Run `jihoop run`. The seven compressed bytes produce `hello` without a newline. Change the last argument to 4 to see the failure path. Keep the input and output separate.

[Troubleshooting](troubleshooting.md)

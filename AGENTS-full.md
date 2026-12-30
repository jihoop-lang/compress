# compress development guide

## Streams and buffers

Callers provide disjoint input and output buffers. Validate lengths, the
bit budget and the history window before reads or copies. A successful
operation returns the byte count. Return `-1` for invalid input, checksum
failure or insufficient space. Callers must discard partial results.

- Raw DEFLATE and zlib consume one complete stream. Reject trailing bytes
  and unsupported dictionaries. Validate every member of concatenated gzip.
- The encoder chooses stored blocks when fixed codes would take at least
  as much space. Keep the match table local. Reject negative lengths and
  overflowing bounds. A buffer smaller than the bound can still fit the
  actual output.
- Keep bit input and canonical Huffman tables in [prefix.jhp](prefix.jhp).
  Retain symbol storage for the tree's lifetime. Let each format decide
  which empty or single-bit trees are legal.

## Focused checks

Run cases from this checkout. Cover valid and malformed streams, exact
capacity and a destination one byte too small.

| Change | Cases |
| --- | --- |
| Raw blocks and overlapping copies | `inflate/blocks`, `inflate/repeats`, `inflate/invalid` |
| Framing and integrity | `wrappers/zlib`, `wrappers/gzip`, `checksum/text` |
| Encoding and bounds | `encode/limits`, `encode/windows`, `examples/roundtrip` |
| Shared bit input and tables | `prefix/fields`, `prefix/codes`, `prefix/unaligned` |

For encoder work use `jihoop test --offline encode examples/roundtrip`.
The CI job runs the default groups at both optimization levels, then
`jihoop test --offline -O3 targets/cross` checks three examples on five
targets. See the [examples](README.md#check-a-change).

## Shared tools

Look for problems in dependencies even when only this project shows them.
When you copy a helper, rely on a private API, pack typed values into an
integer or rebuild arguments as text, reduce the problem to a small example.
Check the public API, the revision in use and other callers. Prefer an
existing operation and improve its examples if it was hard to find.

For a shared change, check the selected compress commit in the image
checkout with `jihoop path compress`. Run `jihoop test --offline codecs/png`
there for DEFLATE, or `codecs/webp` for the VP8L prefix reader.

Fix shared behavior in the component that owns it. Use the smallest useful
change here and test both the owner and the original workflow, including
boundaries and failures. Remove obsolete workarounds. If an upstream fix
is out of scope or its source is unavailable, report the reproducer, impact,
paths, proposed fix and when any remaining workaround can go.

## Tests and CI

Keep the entry, dependencies and resources in [project.jhp](project.jhp),
targets in [build.jhp](build.jhp) and repeatable jobs in [ci.jhp](ci.jhp).
Write scripts and helpers in Jihoop. Use `std.task` with separate arguments.
Register one file per topic with `pub import` in `tests/main.jhp` or use
`tests/optional.jhp` for groups that need extra tools. Use `std.testing` and
put shared helpers under `testing/`. Do not add private runners.

Give each `pub fn test_name` a stable ID, a short behavior description and
an observable expectation. Use `jihoop test --groups`, `jihoop test --list`
and `jihoop test --show GROUP/CASE` to choose cases. Run each new case by
ID and its group when relevant. Check affected script modes and arguments.
Write guides, default docs and examples in English. Put Korean translations
in `*.ko.md` or `docs/ko/`. Test behavior independently of each edition's
examples. Check changed links, examples and workflow commands.

In each checkout, read the README and local instructions, check Git status
and preserve local work. Reuse valid caches. Leave full suites,
installation sweeps and unrelated optional checks to CI unless requested
or needed to reproduce a failure. Push commits or tags only when authorized.
Report the commit or tag, local results and an Actions link. Leave CI,
deployments and releases running unless asked to monitor them.

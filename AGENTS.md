# Working on compress

Read the [README](README.md), check `git status` and preserve local edits.

- Keep the bounded compression API in [mod.jhp](mod.jhp) entirely in Jihoop.
  Keep image parsing in the image package and avoid system codecs.
- Check input bits, output capacity and history before copying. For overlapping
  matches, read newly written bytes in increasing order.

Choose cases with `jihoop test --list`. For raw DEFLATE, start with
`jihoop test --offline inflate/blocks inflate/invalid`.
Leave full suites to CI. Push only when authorized. Monitor CI only on request.

Use the relevant section of [AGENTS-full.md](AGENTS-full.md) for
[streams and buffers](AGENTS-full.md#streams-and-buffers),
[focused checks](AGENTS-full.md#focused-checks),
[shared tools](AGENTS-full.md#shared-tools)
or [tests and CI](AGENTS-full.md#tests-and-ci).

# Type-C Standard Library

This repository contains the `std` package for Type-C. It includes collections,
text and byte utilities, file and network I/O, concurrency primitives, and a
test framework.

## Using the library

Import a module by its path under [src](src). For example, `std.fs.path`
resolves to [src/fs/path.tc](src/fs/path.tc).

```tc
from std.fs.path import path
from std.io import println

fn main() -> int {
    println(path.join(["docs", "guide.md"]))
    return 0
}
```

This prints `docs/guide.md`. To try it with this checkout, save the example
as `example.tc` and run these commands from the repository root with a
compatible Type-C compiler and Type-V runtime installed.

```sh
export TYPEC_STDLIB="$PWD"
typec example.tc
```

The compiler and language server read the `source` setting in
[module.json](module.json). You can also point `TYPEC_STDLIB` directly at
`src/`. Start your editor with the same environment to use this checkout
for completions and hover documentation.

## Finding a module

| Area | Start here |
| --- | --- |
| Results, options and errors | [common](src/common.tc), [error](src/error.tc) |
| Interfaces and collections | [core](src/core.tc), [collections](src/collections) |
| Iteration and sorting | [iter](src/iter.tc), [sort](src/sort.tc) |
| Text and data | [text](src/text.tc), [bytes](src/bytes.tc), [encoding](src/encoding.tc), [json](src/json.tc) |
| Files, networking and processes | [fs](src/fs/fs.tc), [net](src/net/net.tc), [subprocess](src/subprocess/subprocess.tc) |
| Concurrency | [concurrent](src/concurrent), [supervisor](src/supervisor.tc) |
| Testing | [test](src/testing/test.tc), [test suites](tests) |

Each `.tc` file is a module. Include the filename in the import path, even
when it repeats the directory name, as in `std.net.net`. A directory with
an `index.tc` can also be imported by its directory name.

The declarations in [src/_ffi](src/_ffi) bind to native plugins supplied by
the runtime. Function order in each `extern` block must match the plugin's
registration order.

## Running tests

From the repository root, run

```sh
typec test
```

With `TYPEC_STDLIB` unset, this command uses the sources in this checkout.
If you set it to another library, that override takes precedence.

The runner discovers `*_test.tc` files under [tests](tests) in sorted
directory order and skips hidden entries and symlinks. Each suite runs in a
fresh process with the package root as its working directory. The network
suite needs access to local TCP and UDP sockets.

To add a suite, follow [error_test.tc](tests/error_test.tc). Import the
public API, group assertions in test units and return `UnitSet.run()` from
`main`. Shared helpers can use filenames that do not end in `_test.tc`.

A compile error or nonzero exit fails that suite. Later suites still run.
The runner exits with 1 if any suite fails or it finds no suites, and 64
if the package or test directory is missing.

## License

Copyright (c) Type-C contributors. The library is licensed under
LGPL-2.1-or-later with the Type-C standard library linking exception.
See [LICENSE](LICENSE) for the full terms.

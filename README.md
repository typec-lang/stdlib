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

Save the example as `example.tc` and run `typec example.tc`. It prints
`docs/guide.md`.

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

## Migrating file timestamps

[`FileInfo.modifiedAt`](src/fs/fs.tc) holds signed Unix seconds. Use `int` for
timestamps, `int[]` for lists of timestamps and signed literals such as `0`
in comparisons. Times before the Unix epoch are negative. If a destination
requires `uint`, check for negative values before converting. File sizes
remain `uint`.

## Running tests

Run `typec test` from the root of this repository.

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

Copyright (c) 2026 Soulaymen Chouri. The library is licensed under
LGPL-2.1-or-later with the Type-C standard library linking exception.
See [LICENSE.md](LICENSE.md) for the full terms.

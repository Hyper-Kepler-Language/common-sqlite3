# common-sqlite3

SQLite for [hkl](https://github.com/Hyper-Kepler-Language/hkl): a safe layer over the
C library and the raw declarations of `sqlite3.h`. SQLite 3.55.0 is built with the
package from its amalgamation in `c/`, so nothing has to be installed.

```hkl
import std::io;
import std::list;
import std::string;
import sqlite3;

void!SqlError run() {
    Database db = Database::open(":memory:")?;
    (ref db).execute("create table planets (name text, moons integer); insert into planets values ('Mars', 2);")?;
    List<List<String>> rows = (ref db).query("select name, moons from planets")?;
    for (List<String> row in ref rows) {
        println(ref format "{row[0]} has {row[1]} moons");
    }
    return;
}
```

## Using it

In the `hkl.toml` of your program:

```toml
[dependencies]
sqlite3 = { git = "https://github.com/Hyper-Kepler-Language/common-sqlite3", version = "0.1" }
```

or a directory: `sqlite3 = "../common-sqlite3"`. It is also in the
[packages](https://github.com/Hyper-Kepler-Language/packages) repository.

`import sqlite3;` gives the safe layer (`lib.hkl`):

- `Database::open(path)` opens a database in a file, or one in memory with `":memory:"`.
  The `Database` closes it when it dies.
- `execute(sql)` runs statements that give no rows.
- `query(sql)` runs one statement and gives its rows, every value as text;
  `query_with(sql, values)` does the same with a text for each `?`.
- `library_version()` is the version of SQLite.
- A failure is a `SqlError` with SQLite's code and message.

`import sqlite3::raw;` gives every declaration of `sqlite3.h`, called in `unsafe`.

## Systems

The raw layer is made for each system: `raw.windows-x64.hkl`, `raw.linux-x64.hkl` and
`raw.linux-arm64.hkl`. hklc takes the one for the system it builds for. Each is made
by `hklc bind` on that system, in the repository's directory:

```
hklc bind c/sqlite3.h -o . --target x86_64-linux-gnu --check
```

with `x86_64-pc-windows-msvc`, `x86_64-linux-gnu` or `aarch64-linux-gnu`. CI makes
each one again on its system and fails when it differs from the one here.

## Example

```
cd examples/planets
hklc run main.hkl
```

## License

The hkl code is MIT (see `LICENSE`). SQLite, in `c/`, is in the public domain.

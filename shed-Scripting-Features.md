`shed` exposes many unique scripting primitives as extensions to the usual POSIX shell syntax. These primitives are designed to make it easier to write scripts that are both powerful and easy to read.

This page assumes a certain level of familiarity with POSIX shell scripting, stuff like pipelines and compound commands won't be outlined here. This page specifically documents `shed` extensions.

## The `try` Block

The `try` block runs a given command with `set -e` and `set -o pipefail` temporarily forced on. If anything inside the given command fails, control is given to the `catch` arm. The `catch` arm can contain an error message to print, and it can be given a body of commands to execute. It can also be given none of these things, in which case nothing happens on error. Below are some examples:

```sh
try
  curl -fsSl "$url" > artifact.tar.gz
  tar -xf artifact.tar.gz
catch "failed to fetch and extract artifact"
```
In this case, the `catch` arm will print the error message and set `$?` to 0.

```sh
try
  curl -fsSl "$url" > artifact.tar.gz
  tar -xf artifact.tar.gz
catch "failed to fetch and extract artifact"; do
  rm -f artifact.tar.gz
  exit 1
done
```
In this case, the `catch` arm will print the error message, remove the artifact file, and exit with a non-zero status.

```sh
try
  curl -fsSl "$url" > artifact.tar.gz
  tar -xf artifact.tar.gz
catch; do
  rm -f artifact.tar.gz
  exit 1
done
```
In this case, the `catch` arm will remove the artifact file without printing an error message, and exit with a non-zero status.

```sh
try
  curl -fsSl "$url" > artifact.tar.gz
  tar -xf artifact.tar.gz
catch
```
In this case, the `catch` arm will do nothing, and the script will continue executing after the `try` block. This can be used in scripts that have `set -e` enabled to create "safe zones" where errors won't blow up the script, so you can avoid having to spam `|| true` after every command.

## The `defer` Block

The `defer` keyword allows you to register a command to be executed once a scope is exited. Deferred commands fire in LIFO order (most recently registered first) regardless of whether the scope exits normally, via `return`, `break`/`continue`, `exit`, etc. It will also make a best-effort attempt at firing even in the event of a forced close, via signal or something similar.

This allows you to manage the lifetime of resources in a more structured way, similar to how `defer` works in languages like Go. For example, you can use `defer` to ensure that temporary files are cleaned up, file descriptors are closed, locks are released, etc. even if an error occurs.

#### Basic Usage

The body is a single command. For simple cleanup, that command is usually all that's needed:
```sh
tmpdir=$(mktemp -d)
defer rm -rf "$tmpdir"

# ... use $tmpdir ...

exit 0 # The deferred command will be executed here, before the script exits.
```

For multi-statement cleanup, you can run defer multiple times, or group commands in a brace group like this:
```sh
tmpdir=$(mktemp -d)
defer {
  rm -rf "$tmpdir"
  echo "Cleaned up temporary directory"
}
```

#### Scoping

In other shells, scopes are typically limited to function boundaries, but `shed` has more fine-grained scoping logic for certain things such as `defer`. The following are scopes that can hold a stack of deferred commands:

| Kind                                     | ExitCondition                                |
| ---------------------------------------- | -------------------------------------------- |
| Function bodies                          | Fires on return from the function            |
| Brace groups (`{...}`)                   | Fires on exit from the brace group           |
| Compound command bodies (`if`,`for`...)  | Fires on exit from the compound command body |
| The shell itself                         | Fires on exit from the shell                 |

For loops (`for`, `while`, `until`), each **iteration** of the body is its own scope, so a defer registered inside the loop fires at the end of that iteration rather than accumulating until the loop finishes.

#### Exiting from a deferred command

Calling `exit` from *inside* a deferred command is a deliberate hard-stop: it terminates the shell immediately with the given status and does **not** run any remaining or outer-scope defers. This differs from a plain `exit` in normal code, which unwinds cleanly and *does* fire pending defers on the way out.

```sh
outer() { defer echo "outer cleanup"; inner; }
inner() { defer exit 3; echo working; }

outer      # prints "working", then exits 3. "outer cleanup" is skipped
```

`defer` is itself cleanup code, so an `exit` within it means "we're done, stop everything now." The exit status is still reported, and the shell's `EXIT` trap (if set) still runs.

#### Expansion

The registered command's arguments are expanded *on registration*, not on execution. This means that the deferred command holds the values that were live when `defer` ran, not the values at scope exit.

```bash
x=before
defer echo "$x"
x=after
exit 0 # prints "before"
```

The same applies to command substitution (`$(...)`):

```bash
defer echo "$(date +%s)"
```

The timestamp will be evaluated when the `defer` command is run, not when the scope exits.

If you wish to defer a command that expands lazily at execution time, use `eval` with a single-quoted command string. Single quotes survive the freeze pass intact, and `eval` parses/expands its argument at execution time:

```bash
x=before
defer eval 'echo "$x"'
x=after
exit 0 # prints "after"
```

#### Error Handling

The deferred command runs in its own execution context. Failures within the body respect `set -e` at trigger time, but a failed defer body does not propagate out of the scope. Errors are reported to stderr but do not abort the surrounding execution.

If you wish for cleanup failure to be loud and fatal, that requires being explicit:
```bash
defer { cleanup || exit 1; }
```

## Shell Quoted Records (SQR)

"Shell Quoted Records" is a data format that can be used to maintain the structure of tabular data in a way that survives shell word splitting, and allows for trivial parsing. The idea is to pack arbitrary strings into a format that can be decoded later, and shell-quoting happens to be a great format for round-tripping data. Strings with spaces or shell metacharacters get single quoted, and strings with control bytes (tab, newline, etc) get wrapped in ANSI-C quotes, with the control bytes replaced with their escaped representations (`\n`, `\t`, etc). The result is a data format that can be trivially deserialized using the shell's inherent quote removal and word splitting.

The main drivers of this format are the `quote` and `unquote` builtins:

#### `quote`

Encodes arguments as shell-quoted strings and prints the results to stdout. Output uses the minimal level of quoting needed for each argument: single quotes for whitespace and metachars like `$`, and ANSI-C quotes (`$'...'`) for stuff that contains control characters like `\t` and `\n`. Plain text with none of these things is passed through verbatim.

* `-n`, `--no-nl` - omit the trailing newline
* `-v {name}` - quote the value of variable `name` rather than the operands

#### `unquote`

Decodes shell-quoted arguments, performing quote removal and word splitting, then emits the unpacked data. Has a few different methods for emitting the fields:
* `-v {name}` - join decoded fields with spaces and assign to scalar variable `name`
* `-a {name}` - assign each decoded field as a separate element of array variable `name`
* `-s {sep}` - join decoded fields with `sep` and print to stdout
* `-0` - shorthand for `-s $'\0'`, separates fields with a NUL character and prints to stdout

The `-0` flag makes `unquote` a viable adapter for many common Unix tools that use NUL-separated records, such as `find -print0`, `xargs -0`, and `sort -z`.

#### SQR structure

The structure of SQR output is dead simple, with zero weird exceptions:

1. fields are separated by spaces outside of quotes
2. records are separated by newlines (`\n`)

This invariant holds for any arbitrary input. SQR allows for extremely composable data handling, for examples see the *quoted-streams* tag by running `help quoted-streams` in the repl.

#### Nesting

The structure is not limited to a single layer. Because `quote` is total and reversible, and its output is itself just a string, a whole quoted record can be embedded as a *single field* of another record. `unquote` peels exactly one layer, so `quote` and `unquote` compose: a field can hold a sub-table, whose fields can hold further sub-tables, to any depth. The flat one-layer table generalizes to arbitrarily nested trees.

The nesting can be heterogeneous — a scalar field can sit right beside a field that is an entire sub-record:

```sh
hobbies=("reading" "rock climbing")
person=("alice" "$(quote "${hobbies[@]}")")

quote "${person[@]}"
# alice 'reading '\''rock climbing'\'''

quote "${person[@]}" | unquote
# alice
# reading 'rock climbing'          # <- field 2 recovered as a sub-table

# ...and that field is itself a quoted record you can unquote again:
#   reading
#   rock climbing
```

One `$(quote ...)` nests a level on the way in; one `unquote` unwinds it on the way out. This is the same mechanism Tcl lists and Lisp S-expressions use — structure is carried in a plain string, and sub-structures nest because quoting round-trips losslessly.

Three things to keep in mind:

- **Depth is schema, not self-describing.** The bytes carry no type or depth tags: `alice 'reading ...'` does not announce that field 2 is a nested table. A consumer unwinds a *known* shape by unquoting the right fields the right number of times; it cannot generically parse an unknown shape the way a bracketed format like JSON can.
- **Escaping compounds per level.** Each layer re-escapes the previous layer's quotes (`'` becomes `'\''`, and those characters are escaped again at the next level), so encoded size grows geometrically with depth for quote-dense data. A few levels are cheap; deep trees are not free.
- **Inner newlines live inside a field.** If a nested field is a multi-record sub-table, its record-separating newlines sit *inside* one outer field, so the outer stream's line boundaries no longer align with the inner records. Don't read the outer stream line-by-line expecting the inner structure to line up — unquote the field first, then process it.

## Byte Operations

`shed` is capable of cleanly operating on more than just text streams; it also exposes an extensive surface for handling *raw binary streams*. This is technically unusual for POSIX shells, `bash` for instance cannot easily represent similar logic without heavily shelling out to external programs and the filesystem. The reason why it is difficult for traditional shells is threefold:

* The NUL byte (`\0`): in most shells (excluding `zsh`), the backing string type is C-strings, which use the NUL byte as a sentinel that marks the end of the string. This means that strings, by design, cannot contain NUL bytes, because they are truncated at the first one found. Therefore the only way to actually store binary data is by writing it to a tempfile.
* Lossy capture: the main form of capturing output for POSIX shells is using *command substitution* (`$(...)`), but this has the potential to be a lossy capture. The POSIX specification says that trailing newlines must be stripped from command substitution output, which threatens the structure of the output.
* Random file access: Accessing exact byte offsets of file descriptors is not easy; the best most shells can do to move a descriptor's cursor is shelling out to `dd` using short-reads. Each time `dd` is called in this way, it's an entire forked process just to move a cursor.

The binary toolchain that `shed` exposes runs into none of these issues:
* `shed`'s internal string type can hold interior NULs
* output can be captured losslessly into variables using *variable redirection* like `command >@var`, instead of relying on the usual `var=$(command)` capture. It's also faster!
* the `seek` builtin allows us to arbitrarily move a file descriptor's cursor to any byte offset.

#### The Toolchain

Here are the main primitives that `shed` exposes for this:
* `thru` - transparent byte throughput, similar to `cat`. Can be used as a "valve" for bytes, the flags it exposes provide many ways to limit throughput.
* `seek` - as mentioned above, arbitrary file descriptor access
* `readint`/`writeint`, `readfloat`/`writefloat` - read numbers from raw binary input, serialize numbers to raw binary output
* `unpack`/`pack` - slice a run of bytes into named fields of known width

More info on any of the commands listed here can be found using the `help` command, on the builtins page.

These tools compose quite cleanly, for instance:

```bash
STRUCT=(
    name=16
    offset=4
    +8 # skip padding
    length=4
)

while unpack -A record "${STRUCT[@]}"; do
    : # operate on the fields of `record`
done
```

`unpack` deliberately leaves fields as raw bytes, so decoding must happen after the slicing:

```bash
while unpack -A record "${STRUCT[@]}"; do
    # read the null-terminated name from $record[name], store it in $name
    thru --until $'\0' <@record[name] >@name

    # read the offset bytes from $record[offset], store it in $off
    readint -T u32 <@record[offset] >@off
    # same with length
    readint -T u32 <@record[length] >@len

    echo "the name is: $name"
    echo "the offset is: $off"
    echo "the length is: $len"
done
```

`unpack` can be used as a while loop condition, because it exits with status 1 on hitting EOF at the start of a struct read. Hitting EOF on a partial read is considered a hard error though, and prints a diagnostic.

`pack` can be used to round-trip the data back into binary:

```bash
declare -A out

printf '%s' "$name"    >@out[name]
writeint -T u32 "$off" >@out[offset]
writeint -T u32 "$len" >@out[length]

# encodes back into binary according to the spec held in $STRUCT
pack -A out "${STRUCT[@]}"
```

Note: runs skipped using the `+N` syntax are not preserved. They are considered garbage/padding, and as such are written as zeroes by `pack`.

The same field specification can be used for both the `pack` and `unpack` call. Missing fields in the `pack` call produce an error, and malformed fields error under `-E`, making this a sort of runtime data-typing system.

The `pack`/`unpack` round tripping can be used to communicate over sockets/pipes via wire protocol. `shed` also exposes many utilities for [sockets and pipes](./Sockets-and-Pipes), making this very practical for inter-process communication.

The `seek` builtin can be used with `thru --take` to slice arbitrary byte ranges out of files.

```bash
# open a file on fd 5
exec 5< /some/file

# syntax is `seek <fd> <offset>`
seek 5 4096
# `--take` stops after reading a certain number of bytes
thru --take 65536 <&5 >@slice

# $slice now contains a 64Kb slice of raw bytes from the file, starting from offset 4096
```

#### What this buys us

The binary toolchain not only gives us extremely precise control over input and output to the shell, but lets us do so with performance that is genuinely uncharacteristic of shell scripts.

With this set of tools, the shell is capable of independently and cleanly operating on raw binary streams using zero external commands. As an example of what this enables us to do, here's a blog post where I use `seek` and `thru` to slice raw binary out of a blob file and use it to directly build `.wav` files: [Writing a Binary Parser in shed](https://km-clay.github.io/2026/09/21/shed-binary-parser.html). Note: this example uses an outdated version of the toolchain, the examples won't be directly executable on the current version of `shed`. There is a followup post which translates the script to current idioms: [Writing a Better Binary Parser in shed](https://km-clay.github.io/2026/09/28/better-binary-parser.html) (planning another followup that uses `pack`/`unpack` to replace the manual field slicing).

The practical effect is that the parsing of the binary data becomes effectively free. Decoding one 52-byte record (ten fields, a null terminated string, eight little-endian integers) happens entirely inside the shell with zero fork overhead.

Measured on specifically the Touhou 7 soundtrack, `shed` parsed 20 records and 424 MB of audio with zero processes spawned. An equivalent script assembled from standard utilities like `od`/`dd`/`tr` ended up spawning *1,302* processes; 563 of them being external programs, and each external required an entire `fork` -> `execve` -> `waitpid` round trip just to move a cursor or decode an integer.

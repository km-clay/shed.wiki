(Not to be confused with [IPC Socket](./IPC-Socket), the integrated socket that `shed` listens on in interactive sessions).

`shed` exposes several builtin commands that allow for networking/IPC with other programs in your scripts. Each of these builtin commands follow the same general idea: sockets are opened on file descriptors, and then interacted with using standard redirection. `shed` can use these builtins to be a client for sockets, or it can itself be a server for socket connections.

The individual help page entries for these builtins go into greater detail; you can read them in the shell using `help`

### Client Sockets

The `sock` builtin is used to open sockets on a file descriptor:

```bash
sock -U /path/to/socket 5 # open a unix socket on fd 5
sock -t 192.168.1.183 -p 8080 -v server # open a socket connection over 192.168.1.183:8080, store the resulting fd in the variable "server"
```

Note that explicit fd numbers like the first example must be below 10. `-v` can be used to allocate an fd and store it in a variable. If neither an fd number nor `-v {var}` are given, the connection will be opened on an allocated fd and stored in the `$SHED_CONN` variable.

Once a file descriptor has been opened this way, it can be interacted with using any normal redirection operator:

```bash
echo "hello world" >&5 # write to the socket
thru <&5 # read from the socket. Note that EOF never arrives unless the server dies.
```


The `--oneshot`/`-o` flags can be used to round trip a single read/write operation without opening a file descriptor:

```bash
# can take an argument
sock -U /path/to/socket -o "hello world"

# or read from stdin
printf '%s' "$some_bytes" | sock -U /path/to/socket -o
```

This opens the socket internally, writes the given data, shuts down the connection, then reads and prints the response.

### Serving Sockets

`shed` can also serve socket connections, using `listen` and `accept`.

#### `listen`

`listen` opens an address on a file descriptor. The fd it is opened on is unique; it is not a stream and therefore cannot be read from or written to. It just holds the bound address, and a queue of pending connections.

```bash
listen -U /run/app.sock -v lfd
```

Same fd conventions as `sock`: explicit descriptors must be <10, otherwise one is allocated at >= 10 and -v captures it. The default variable is `$SHED_LISTEN` if `-v` is not passed.

Close the file descriptor to stop serving connections: `exec {lfd}>&-`

#### `accept`

`accept` has two modes, depending on the shape of the arguments passed to it:

| form | mode |
|------|------|
| `accept $lfd 4` | bind - connection lands on fd 4 |
| `accept $lfd -v conn` | bind - auto-allocated, number in `$conn` |
| `accept $lfd` | bind - auto-allocated, number in `$SHED_ACCEPT` |
| `accept $lfd 'read x; echo "$x"'` | serve - execute the string in a forked subshell |

`accept` always performs one accept per call, so the loop has to be in the script.

##### Bind mode

Under "bind mode", the connection is opened on an ordinary file descriptor in the current shell, one client at a time.

```bash
listen -U ./app.sock -v lfd

while true; do
    accept "$lfd" 4 # blocks until a client arrives

    # connection now open on fd 4
    read request <&4
    printf 'reply to %s\n' "$request" >&4

    exec 4>&- # close, so the client sees EOF
done
```

##### Serve mode

Pass an `eval` string instead of a descriptor. Each connection forks a child with the *new connection itself* wired to stdin and stdout, and the `listen` descriptor closed. The parent then closes its copy of the connection and returns immediately, handlers run concurrently in the background.

```bash
listen -U ./app.sock -v lfd

greet() { printf 'hello %s\n' "$1"; }

while true; do
    # it inherits the parent's state, so shell functions and variables are all fair game
    accept "$lfd" ^(read line; greet "$line")
done
```

(The `^(...)` syntax is identical to single quotes, but parsed as shell syntax)

### Connection Multiplexing

`shed` is capable of serving several resources at once using the `poll` builtin. `accept` is only capable of waiting on a single connection queue. Bind mode serves one client at a time, and serve mode forks per connection. `poll` is the third option: wait on `many` descriptors at once and wake up when any of them report readiness.

##### The watch set

The set of file descriptors to watch can be given in two forms:

```bash
poll 5:in 6:in,out ${conn}:in,pri # positional
poll -i watch -o ready -t 1s      # from associative array
```

The associative array form lets you cleanly mutate the watch set inbetween calls.

##### Kinds of fd events

Only some of these can be asked for. The rest are always reported when they occur, and asking for one is a usage error.

| event | requestable | meaning |
|-------|-------------|---------|
| `in` | yes | readable |
| `out` | yes | writing will not block |
| `pri` | yes | exceptional condition (TCP out-of-band) |
| `rdhup` | yes, **Linux/Android only** | peer closed its write half. Unlike the others, it is only reported when explicitly requested |
| `hup` | no | peer hung up (closed) |
| `err` | no | error condition on the descriptor |
| `nval` | no | invalid file descriptor |

A descriptor usually reports `in hup` together when a peer disconnects, rather than `hup` on its own. Check for `hup` *before* treating `in` as "there is data waiting", or you will try to read a connection that is already gone.


##### Reported Events

When `poll` returns, the reported events that woke it up are stored in an associative array. The array is keyed by the fds that have reported events.

This array can be named with the `-o` flag, otherwise the default is `$SHED_REVENTS`.

A clean way to operate on all of the fds in one go is like this:

```bash
while poll -i watch -t 30s; do
    for key in "${!SHED_REVENTS[@]}"; do
        revents="${SHED_REVENTS[$key]}"
        case "$revents" in
            *hup*) hup_handler "$key" ;;
            *in*)  in_handler  "$key" ;;
            *out*) out_handler "$key" ;;
        esac
    done
done
```

##### Timeout

`poll` can optionally be given a timeout using `-t`. After a given period of waiting, it will break the poll and return `1` to report the timeout. The `-t` flag takes arguments that look like durations: `5s`, `500ms`, `0.5s`, `"4 hours 15 minutes 30 seconds 29 milliseconds"`, etc.

##### Exit Status

When `poll` returns, it can return one of three exit statuses:

| status | means |
| ------ | ----- |
| 0 | something is ready |
| 1 | timed out |
| 2 | actual usage/runtime error |

status `2` is the thing you should consider fatal in your scripts, status `1` is benign.


### Composition

These tools can be put together to create complex socket server scripts. Take a look at this event loop:

```bash
listen -U ./mux.sock -v lfd

declare -A watch
watch[$lfd]="in"

while poll -i watch -o ready -t 30s; do
  for fd in "${!ready[@]}"; do
    if [ "$fd" = "$lfd" ]; then
      accept "$lfd" -v conn        # new client: add it to the watch set
      watch[$conn]="in"
      continue
    fi

    case "${ready[$fd]}" in
      *hup*|*err*|*nval*)          # peer gone: drop it
        unset watch[$fd]
        exec {fd}>&-
        ;;
      *)
        if read line <&{fd}; then
          printf 'echo: %s\n' "$line" >&{fd}
        else
          # read got EOF: peer closed
          unset watch[$fd]
          exec {fd}>&-
        fi
        ;;
    esac
  done
done
```

This loop watches both the fd created by `listen`, *and* the connections opened by `accept`. All of this takes place in a single thread in a single process.

Note that the `unset watch[$fd]` calls are *necessary fixtures*. Polling a descriptor that has been closed is a usage error, so `poll` returns `2` on the very next iteration and the loop dies. Every path that closes a connection has to drop it from the watch set first, or a routine client disconnect takes the whole server down with it.

### Anonymous Pipes

The `pipe` builtin can be used to create a pair of anonymous pipe fds. This can be used to create pipes that have an arbitrary lifetime, whereas pipes created by `|` are ephemeral and can only connect two commands. The read end can be held across many commands, hand the write end to a background job, poll it alongside sockets, etc.

It's basically just a wrapper around the `pipe(2)` system call. When called, it gives you two file descriptors stored in an array, named by `-a {name}`, or named `$PIPE` by default.

```bash
pipe -a p

read=${p[0]}
write=${p[1]}
```

#### Redirection

Pipes can of course be used in redirection, but have some subtleties that make them different from normal file descriptors:

```bash
echo hi >&{PIPE[1]}
thru    <&{PIPE[0]}
```

This looks like it just prints "hi" and then exits, since thru just reads it out of the pipe. It does read "hi" here, but it does not return, because the write end of the pipe is *still open*. In order for readers to stop blocking, the write end must be closed:

```bash
echo hi >&{PIPE[1]}
exec      {PIPE[1]}>&-
thru    <&{PIPE[0]}
```

Only now will `thru` correctly return after reading "hi" from the pipe.

#### Inheritance

Backgrounded commands can have their stdout redirected to the pipe before dispatch:

```bash
pipe -a p

producer >&{p[1]} & # backgrounded, still wired to the pipe
```

Now the parent shell can consume output from this pipe whenever it pleases. As mentioned before though, you must *close the write end* in the parent in order for EOF to ever arrive.

```bash
pipe -a p

producer >&{p[1]} & # backgrounded, still wired to the pipe
exec {p[1]}>&-

consumer <&{p[0]}   # reads until EOF
```

For endless producers though, closing the write end isn't strictly necessary. You can just use `thru -T` to read a fixed amount of bytes instead of waiting for EOF. Though, again, this is only for commands that produce output forever.

```bash
pipe -a p

thru </dev/urandom | base64 >&{p[1]} &

thru -T 25 <&{p[0]} # takes 25 bytes
```

This pattern is safe *despite* the producer never stopping, because a pipe holds a finite amount of data. Once the buffer fills, the producer blocks until something drains it, so it can't endlessly dump a million gigabytes into memory. Reading from the pipe removes the bytes that were read, freeing up space for the producer to continue.

#### Flags

##### CLOEXEC

Pipes created using `pipe` are `O_CLOEXEC` by default, which means if the pipe is handed to a child process, the pipe will be closed automatically if the child process executes an external program. The `-C` flag can be used to create pipes that will survive across execution:

```bash
pipe -a r
sh -c "cat <&${r[0]}"     # sh: line 1: 15: Bad file descriptor

pipe -C -a s
sh -c "cat <&${s[0]}"     # works
```

Two things worth noting about that example. The `${r[0]}` here is a plain variable expansion rather than the usual `{r[0]}` redirection syntax, because the redirect is inside a string being handed to an external `sh`. `sh` has no idea what `{r[0]}` means, so the descriptor number has to be substituted in before it ever sees it.

It is also specifically *passing the number* that needs `-C`. Ordinary redirection like `cat <&{r[0]}` works without it, because that dups the pipe onto the child's stdin, and stdin is not close-on-exec. `-C` only matters when a child has to reach a high-numbered descriptor by its number.

##### NONBLOCK

Pipes created by `pipe` using the `-n` flag are created with the `O_NONBLOCK` flag set. This affects *reads and writes* on the pipe, not `poll`: a read that would have waited for data returns immediately instead.

`poll` blocks either way, since that is its entire job. The reason `-n` pairs well with an event loop is subtler: a descriptor that `poll` reported as ready can still stall on the read that follows, if something else drained the pipe first. Non-blocking ends mean a stale readiness report costs you an empty read instead of hanging the whole loop.

##### Extra Linux Stuff

On Linux/Android, pipes have two extra flags:

| flag | behavior |
|------|----------|
| `-s {size}` | requests a pipe buffer size. It's advisory, the kernel rounds to a page and caps it, so it's not an exact measure. |
| `-p` | enables packet mode. see below |

##### Packet Mode

Linux/Android only thing, with the `-p` flag. This changes the behavior of reading pipes; as opposed to being a homogenous stream of bytes, *each read corresponds to exactly one write.* The pipe effectively becomes a queue of individual packets (hence the name "packet mode"), so the record boundaries a producer writes are the boundaries a consumer reads.

Reaching those boundaries takes `thru --once`, which performs exactly one read instead of looping until its buffer fills:

```bash
pipe -p -a p

printf 'AAAA'   >&{p[1]}
printf 'BB'     >&{p[1]}
printf 'CCCCCC' >&{p[1]}
exec {p[1]}>&-

while thru --once <&{p[0]} >@record; do
    size=$(len -b "$record")
    printf 'record [%s] is %s bytes\n' "$record" "$size"
done
```

Every other mode fills its buffer across as many reads as it takes, which silently merges adjacent records back into a stream, so `--once` is the only way to see them. Two things to keep in mind: a read smaller than the record discards the rest of that record rather than queueing it, so size the read to your largest record (`thru --once -T {bytes}`); and this is a Linux/Android feature, so using it makes for a less portable script.

`shed` provides a [lot of tools](./shed-Scripting-Features#byte-operations) for handling byte streams directly, so even non-`-p` pipes are pretty easy to work with.

`shed` keeps its entire configuration in one place: a tree of typed options addressed by dotted paths, read and written with the `shopt` builtin. There is no separate config-file format to learn. An rc file is just a shell script full of `shopt` lines, which means the shell can write one for you - the `genrc` builtin dumps the live configuration as a re-sourceable script.

## The shopt builtin

### Setting and querying

```
shopt [{category}[.{option}[={value}]]]
```

`shopt` takes a single dotted path and does one of four things with it, depending on how much of the path you supply:

| Invocation               | Result                                    |
| ---                      | ---                                       |
| `shopt`                  | list every option, grouped by namespace   |
| `shopt core`             | list one namespace                        |
| `shopt core.dotglob`     | print one option's current value          |
| `shopt core.dotglob=true`| set one option                            |

Listings are not a human-only report - every line is emitted as a complete `shopt` command:

```sh
$ shopt core.dotglob
shopt core.dotglob=false
```

So any listing can be fed straight back into the shell. This is the same property `genrc` relies on, and it means you can snapshot a single namespace with `shopt highlight > theme.sh` and source it later.

Options are typed, and values are validated on assignment rather than silently accepted:

```sh
$ shopt core.bell_style=loud
Error: shopt: bell_style must be 'audible', 'visible', or 'both'
```

Values are also normalized to a canonical form, so what you read back may not be character-identical to what you wrote:

```sh
$ shopt core.max_read_limit=64MiB
$ shopt core.max_read_limit
shopt core.max_read_limit=64.0 MiB
```

If an option has been renamed across versions, the old path still works and tells you what to update to:

```sh
$ shopt highlight.valid_command
shopt: 'highlight.valid_command' has been renamed to 'highlight.external_command'
shopt highlight.external_command=green
```

### Namespaces

Every option lives in exactly one namespace, and the dotted path is `{namespace}.{option}` (the usage synopsis above spells this `{category}`; the two terms mean the same thing). Namespaces are not just a naming convention - they are addressable on their own, which is what makes `shopt highlight` a usable way to dump or snapshot one coherent group of settings.

There are seven namespaces, holding 70 options in total:

| Namespace    | Options | Covers                                              |
| ---          | ---     | ---                                                 |
| `core`       | 13      | core shell behavior                                 |
| `history`    | 5       | command history ([Command History](./Command-History)) |
| `line`       | 8       | line editor behavior ([Line Editor](./Line-Editor)) |
| `prompt`     | 8       | completion and prompt display ([Prompt](./Prompt))  |
| `set`        | 15      | POSIX `set -o` options (see [Relationship to set](#relationship-to-set)) |
| `highlight`  | 17      | syntax highlighting colors ([Syntax Highlighting](./Syntax-Highlighting)) |
| `statline`   | 4       | the persistent status line                          |

#### Core options

| Option                 | Default     | Meaning                                                      |
| ---                    | ---         | ---                                                          |
| `autocd`               | `false`     | navigate to a directory by entering its name as a command    |
| `bell_enabled`         | `true`      | allow the terminal bell                                      |
| `bell_style`           | `audible`   | bell form: `audible`, `visible`, or `both`                   |
| `compact_errors`       | `false`     | collapse error stack traces to a single label                |
| `dotglob`              | `false`     | include dotfiles in glob patterns                            |
| `nullglob`             | `false`     | a glob with no matches expands to nothing, not to itself     |
| `fork_trace`           | `false`     | print a profile of every `fork()` the shell performs         |
| `interactive_comments` | `true`      | allow `#` comments in interactive input                      |
| `lastpipe`             | `true`      | run the last pipeline stage in the current shell if it is a builtin or function |
| `max_read_limit`       | `1.0 GiB`   | byte cap on command substitution and pipeline output         |
| `max_recurse_depth`    | `1000`      | maximum recursive function call depth                        |
| `pipeline_style`       | `thread`    | `fork` runs every stage in a new process; `thread` runs builtin stages as in-process threads, while externals still fork |
| `xpg_echo`             | `false`     | make `echo` expand escape sequences by default               |

#### History options

| Option          | Default | Meaning                                                   |
| ---             | ---     | ---                                                       |
| `auto_save`     | `true`  | save commands to history automatically                    |
| `ignore_dupes`  | `true`  | skip duplicate consecutive entries                        |
| `ignore_space`  | `true`  | skip commands that start with a space                     |
| `max_entries`   | `-1`    | maximum entries retained (`-1` for unlimited)             |
| `enable_concat` | `true`  | Shift/Ctrl + Up/Down history concatenation                |

#### Line editor options

| Option                    | Default | Meaning                                              |
| ---                       | ---     | ---                                                  |
| `auto_indent`             | `true`  | auto-indent new lines in multiline input             |
| `auto_suggest`            | `true`  | show history-based autosuggestions                   |
| `line_numbers`            | `true`  | show line numbers in multiline input                 |
| `linebreak_on_incomplete` | `true`  | insert a newline instead of submitting incomplete input |
| `scroll_offset`           | `2`     | lines from the viewport edge that trigger a scroll   |
| `tab_width`               | `4`     | spaces per tab in the editor                         |
| `trim_on_submit`          | `true`  | strip leading and trailing whitespace on submit      |
| `viewport_height`         | `50%`   | maximum editor height, as a line count or a percentage |

Note that `line.highlight` does not exist - the master switch for syntax highlighting is `highlight.enable`.

#### Prompt options

These are the completion and prompt-display options referenced from [Prompt](./Prompt).

| Option                   | Default    | Meaning                                                |
| ---                      | ---        | ---                                                    |
| `comp_limit`             | `100`      | maximum completion candidates shown                    |
| `complete_style`         | `grid`     | completion menu style: `grid` or `fuzzy`               |
| `completion_ignore_case` | `false`    | case-insensitive tab completion                        |
| `expand_aliases`         | `true`     | fish-style alias expansion on the prompt               |
| `idle_timeout`           | unset      | idle seconds before firing `on-idle-timeout` [autocmds](./Autocmds); `0` or empty disables it |
| `leader`                 | `<Space>`  | leader key sequence for [keymap](./Keymaps) bindings   |
| `substitute`             | `true`     | run variable, command, and arithmetic expansion on `PS1` after escapes |
| `trunc_prompt_path`      | `4`        | maximum path segments in the `\W` prompt escape        |

#### Highlight options

Two of these are switches, and the rest are style descriptions - color names (`green`, `bright cyan`), modifiers (`bold`, `italic`, `underline`), hex colors (`#rrggbb`), and backgrounds (`on red`, `on #1e1e2e`).

| Option                 | Default                | Highlights                                   |
| ---                    | ---                    | ---                                          |
| `enable`               | `true`                 | master switch for syntax highlighting        |
| `check_files`          | `true`                 | path validation for filename arguments       |
| `alias`                | `green`                | shell aliases                                |
| `argument`             | `white`                | command arguments                            |
| `argument_file`        | `underline white`      | filename arguments                           |
| `builtin`              | `green`                | builtin commands                             |
| `comment`              | `italic bright black`  | comments                                     |
| `control_flow_keyword` | `magenta`              | `break`, `continue`, `return`                |
| `directory`            | `green`                | directories, when `core.autocd` is enabled   |
| `external_command`     | `green`                | external commands                            |
| `function`             | `green`                | shell functions                              |
| `glob`                 | `bright cyan`          | glob characters                              |
| `invalid_command`      | `bold red`             | unknown commands                             |
| `keyword`              | `yellow`               | shell keywords                               |
| `operator`             | `bold magenta`         | pipes, redirects, `&&`, `\|\|`           |
| `string`               | `yellow`               | string literals                              |
| `variable`             | `cyan`                 | `$VAR` references                            |

#### Status line options

The status line is off by default. The three content options take strings expanded the same way `PS1` and `PSR` are, so every prompt escape is available (see [Prompt](./Prompt)).

| Option          | Default | Meaning                              |
| ---             | ---     | ---                                  |
| `enable`        | `false` | show the status line                 |
| `left_string`   | (set)   | left-justified content               |
| `middle_string` | empty   | center-justified content             |
| `right_string`  | (set)   | right-justified content              |

`left_string` and `right_string` ship with example content; run `shopt statline` to see the current values.

### Relationship to set

The `set.*` namespace is the one place where `shopt` is not the only way in. Its options mirror the POSIX `set -o` options and share the same storage, so `shopt set.xtrace=true` and `set -o xtrace` are two spellings of one change:

```sh
$ shopt set.xtrace=true
$ set +o xtrace
$ shopt set.xtrace
shopt set.xtrace=false
```

| Option       | Default | `set` flag          |
| ---          | ---     | ---                 |
| `allexport`  | `false` | `set -a`            |
| `errexit`    | `false` | `set -e`            |
| `hashall`    | `true`  | `set -h`            |
| `ignoreeof`  | `false` | `set -o ignoreeof`  |
| `monitor`    | `true`  | `set -m`            |
| `noclobber`  | `false` | `set -C`            |
| `noexec`     | `false` | `set -n`            |
| `noglob`     | `false` | `set -f`            |
| `nolog`      | `false` | `set -o nolog`      |
| `notify`     | `false` | `set -b`            |
| `nounset`    | `false` | `set -u`            |
| `pipefail`   | `false` | `set -o pipefail`   |
| `verbose`    | `false` | `set -v`            |
| `vi`         | `false` | `set -o vi`         |
| `xtrace`     | `false` | `set -x`            |

`set.vi` selects the editor's keybinding set: `true` for vi mode, `false` for emacs mode.


## The rc file

`shed` reads three runtime files, each serving a different scope:

| File           | Sourced                                     | Override env var |
| ---            | ---                                         | ---              |
| `shedenv`      | every shell, including non-interactive ones | `SHED_ENV`       |
| `shed_profile` | login shells only, before `shedrc`          | `SHED_PROFILE`   |
| `shedrc`       | interactive shells                          | `SHED_RC`        |

Each name resolves the same way, in order:

1. the override environment variable, if set - used verbatim, with no further searching
2. `$XDG_CONFIG_HOME/shed/{name}`, if it exists as a file
3. `~/.{name}` (so `~/.shedrc`, `~/.shed_profile`, `~/.shedenv`), if it exists as a file

The XDG location is preferred, and the dotfile in `$HOME` is the legacy fallback. If neither exists, `shed` falls back to the XDG path as the location to *create*: on the first interactive start with no runtime files at all, it runs a first-time setup that writes a default `shedrc` there.

Because these are ordinary shell scripts, anything you can type at the prompt belongs in them - `shopt` lines, aliases, functions, `autocmd` hooks, `keymap` bindings, `complete` specs.

### Command-line flags

Three command-line flags control this at launch:

| Flag                       | Effect                                                  |
| ---                        | ---                                                     |
| `--no-rc`                  | skip all runtime files                                  |
| `--rc-path PATH`           | use `PATH` as the runtime commands file                 |
| `--shopt GROUP.NAME=VALUE` | set one option at startup; repeatable                   |

`--shopt` assignments are applied *after* the rc file is sourced, so an invocation-time setting wins over whatever the rc configured:

```sh
shed --shopt core.pipeline_style=fork --shopt core.fork_trace=true
```

## Generating an rc file

`genrc` prints an rc file built from the current shell state to stdout. It is the inverse of sourcing an rc file, and it exists because `shopt` output is already re-sourceable - `genrc` extends that to the rest of the shell's configurable state.

```sh
genrc > ~/.shedrc.new
```

By default it dumps the live state: current `shopt` values, aliases, functions, completion specs, autocmds, and keymaps. Sections are emitted in dependency order - shopts, aliases, functions, completions, autocmds, keymaps, variables - so that later sections can safely reference symbols defined by earlier ones. A `complete -F my_func` line always follows the definition of `my_func`.

Section flags select what to emit. With no section flag every section except variables is included; passing any section flag restricts the output to just those sections. Short flags pack, so `-ak` is the same as `-a -k`.

| Flag | Section                                               |
| ---  | ---                                                   |
| `-s` | shopts                                                |
| `-a` | aliases                                               |
| `-f` | functions                                             |
| `-c` | completion specs                                      |
| `-A` | autocmds                                              |
| `-k` | keymaps                                               |
| `-v` | variables (opt-in; never part of the default dump)    |

The variables section is opt-in because a blind dump of every variable is rarely what you want. Under `-v`, `genrc` emits `declare` statements for user variables and excludes shell-managed ones like `PWD` and `OPTIND`.

Two flags change the output rather than selecting sections:

| Flag            | Effect                                                               |
| ---             | ---                                                                  |
| `--default`     | emit factory defaults instead of live state                          |
| `--no-comments` | strip the header banner, section labels, and trailing `# doc` notes  |

`--default` reproduces the rc file `shed` generates on first run: factory `shopt` values plus the canned example autocmds, keymaps, and completion specs. Aliases and functions are skipped in that mode, since there are no canned examples for them.

`--no-comments` produces output suitable for piping or diffing, which makes it a convenient way to see what you have changed from the defaults:

```sh
diff <(shed --no-rc -c 'genrc --default --no-comments') \
     <(genrc --no-comments)
```

One caveat on `-f`: the emitted functions include every bundled completion helper that happens to be loaded, because [autoloaded](./Autoloading) functions are indistinguishable from your own once they are in the function table.

Welcome to the shed wiki!

This is a general knowledge base of many shed-specific features. General POSIX stuff won't be found here.

Table of Contents:
* [Autocmds](./Autocmds) - Register commands to be executed automatically on certain shell events
* [Command History](./Command-History) - `shed`'s command history implementation
  * [Location](./Command-History#location)
  * [Using History](./Command-History#using-history)
  * [hist builtin](./Command-History#hist-builtin)
  * [Importing Command History](./Command-History#importing-command-history)
* [Configuration](./Configuration) - Runtime command file handling
  * [Generating an rc file](./Configuration#generating-an-rc-file)
  * [Command-line flags](./Configuration#command-line-flags)
  * [The shopt builtin](./Configuration#the-shopt-builtin)
    * [Setting and querying](./Configuration#setting-and-querying)
    * [Relationship to set](./Configuration#relationship-to-set)
    * [Namespaces](./Configuration#namespaces)
* [Ex Mode](./Ex-Mode) - Ex mode commands and grammar docs
  * [Ex Commands](./Ex-Mode#ex-commands)
  * [Custom Commands](./Ex-Mode#custom-commands)
  * [Shell Commands](./Ex-Mode#shell-commands)
  * [Line Addressing](./Ex-Mode#line-addressing)
* [Interactive Documentation](./Interactive-Documentation) - Documentation for the help builtin
  * [Help Builtin](./Interactive-Documentation#help-builtin)
  * [Navigation](./Interactive-Documentation#navigation)
  * [Markup Language](./Interactive-Documentation#markup-language)
* [IPC Socket](./IPC-Socket) - Documentation for `shed`'s IPC socket
  * [Protocol](./IPC-Socket#protocol)
  * [Connecting](./IPC-Socket#connecting)
  * [Messages](./IPC-Socket#messages)
  * [Queries](./IPC-Socket#queries)
  * [Line Editor](./IPC-Socket#line-editor)
  * [Sending Keys](./IPC-Socket#sending-keys)
  * [Subscriptions](./IPC-Socket#subscriptions)
  * [Misc Requests](./IPC-Socket#misc-requests)
* [Keymaps](./Keymaps) - Keymap registration and grammar
* [Line Editor](./Line-Editor) - `shed`'s line editor implementation
  * [Modes](./Line-Editor#modes)
    * [Emacs Mode](./Line-Editor#emacs-mode)
    * [Vi Mode](./Line-Editor#vi-mode)
    * [Ex Mode](./Line-Editor#ex-mode)
  * [Editing files](./Line-Editor#editing-files)
  * [Quirks](./Line-Editor#quirks)
* [Prompt](./Prompt) - Prompt expansion and the status line
  * [Escape Sequences](./Prompt#escape-sequences)
  * [Colors and Styling](./Prompt#colors-and-styling)
  * [Embedding Command Output](./Prompt#embedding-command-output)
  * [Dynamic and Asynchronous Prompts](./Prompt#dynamic-and-asynchronous-prompts)
  * [The Right Prompt](./Prompt#the-right-prompt)
  * [Prompt Options](./Prompt#prompt-options)
  * [Using Escapes Anywhere](./Prompt#using-escapes-anywhere)
  * [The Status Line](./Prompt#the-status-line)
* [shed Scripting Features](./shed-Scripting-Features) - `shed`'s extensions for the POSIX shell scripting language
  * [The try Block](./shed-Scripting-Features#the-try-block)
  * [The defer Block](./shed-Scripting-Features#the-defer-block)
    * [Basic Usage](./shed-Scripting-Features#basic-usage)
    * [Scoping](./shed-Scripting-Features#scoping)
    * [Expansion](./shed-Scripting-Features#expansion)
    * [Error Handling](./shed-Scripting-Features#error-handling)
  * [Shell Quoted Records](./shed-Scripting-Features#shell-quoted-records)
    * [quote](./shed-Scripting-Features#quote)
    * [unquote](./shed-Scripting-Features#unquote)
    * [SQR structure](./shed-Scripting-Features#sqr-structure)
* [Syntax Highlighting](./Syntax-Highlighting) - Customization for the syntax highlighter
  * [Enabling](./Syntax-Highlighting#enabling)
  * [Color Descriptions](./Syntax-Highlighting#color-descriptions)
  * [Highlight Categories](./Syntax-Highlighting#highlight-categories)

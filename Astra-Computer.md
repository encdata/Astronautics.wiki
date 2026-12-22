# Astra Computer

I wanted the A.S.T.R.A. Computer to feel like a thing left in the world, not another menu you open and forget. Each one carries its own identity and files, so when you come back after a restart or a chunk unload, the terminal still feels like yours.

That feeling starts at the terminal. The first time I opened one, `help` seemed like the right place to begin; it gathers the commands and applications Astronautics and installed addons have made available.

## Getting started

You can find the A.S.T.R.A. Computer in the machines section of the Astronautics creative tab. It has no crafting recipe in the current data pack, so for now it is something to place from there.

Once it is placed, use it with an empty hand. It takes a moment to boot on the server, then the terminal opens and the world feels a little more like it has a computer in it.

```text
help
pwd
ls
```

Every new prompt begins in `/home/operator`, or simply `~`. After the first placement, the item tooltip shows that computer's id. I like that small detail because it means a dropped computer is still the same computer when you pick it up and move it, files and terminal state included.

## Working in the terminal

The terminal grew around a small set of jobs rather than trying to become a whole operating system. Commands run one at a time, and quoted arguments can still hold spaces, which makes the simple things feel familiar.

| command | what it does |
| --- | --- |
| `help` | lists available command and application usage |
| `whoami` | prints `Root` |
| `pwd` | prints the current directory |
| `cd [path]` | changes directory and returns home when no path is given |
| `ls [-a|-A] [path...]` | lists files and directories |
| `cat <file...>` | prints text files |
| `mkdir [-p] <directory...>` | creates directories |
| `touch <file...>` | creates empty files |
| `cp <source> <destination>` | copies a file |
| `mv <source> <destination>` | moves a file or directory |
| `rm <file or empty directory...>` | removes files or empty directories |
| `clear` | clears the visible terminal history |
| `astrofetch` | prints computer and storage information |
| `lua <file.lua> [arguments]` | runs a script file |
| `nano [file]` | opens the text editor |

The up and down arrows move through recent commands, while the mouse wheel scrolls terminal output. The terminal keeps the last 100 commands and 256 lines of output.

`clear` also has the alias `clr` and `help` includes aliases from installed addons.

Paths use `/` and are limited to the current computer. `~` means `/home/operator` and relative paths start at the current directory. The terminal does not provide pipes or arbitrary system commands.

## Editing and running a script

When I wanted a way to make a script without leaving the computer, `nano` became the built in editor. A path opens a file, while leaving it out starts with a blank buffer.

```text
nano ~/hello.lua
```

`Ctrl+O` opens the save path prompt and `Ctrl+X` exits. If the text has unsaved changes, Nano asks whether to save or discard them.

The scripting side came next. It uses an embedded Lua like language, enough to print a message or reach the computer's files through the registered `os` module.

```lua
local os = require("os")
print("hello from A.S.T.R.A.")
print(os:CurrentDirectory())
```

The script can start with `lua ~/hello.lua` or by entering `~/hello.lua` directly. Any arguments after the file path are available through `arg`.

The script runtime provides `print` `wait` `require` `tostring` `tonumber` `type` `assert` `pairs` `ipairs` and `select`. It is a Lua like interpreter rather than a promise that every Lua library or syntax feature is present.

The language has local values functions conditionals loops tables and the usual arithmetic comparison and boolean operators. It also supports string concatenation with `..`. Scripts do not get the full Lua standard library or direct access to Java classes.

## Built in script modules

Scripts can load a registered module with `require` or `Modules:GetModule`.

There is no separate desktop launcher. Type the application usage at the terminal prompt and the computer opens it. `nano` is the built in editor today while addons can register more applications.

| module | what it provides |
| --- | --- |
| `os` | `ReadFile` `WriteFile` `ListFiles` `OpenFile` `Exists` `IsDirectory` `MakeDirectory` `Remove` `CurrentDirectory` `ChangeDirectory` `UsedBytes` `FileCount` and `WhoAmI` |
| `input` | `KeyCode` `IsKeyDown` `HideScreen` and `ShowScreen` |
| `shipmodule` | velocity and rotation targets for the ship computation module |

The `shipmodule` functions only work when the computer is on a Sable ship with a Ship Computation Module. Without that ship context the script gets an error instead of silently changing something else.

`os:OpenFile(path)` returns a file value with `name` `path` `isDirectory` and `size` fields and `read` `write` `append` `delete` `exists` and `list` methods.

When `input:HideScreen()` hides the terminal, a script can still read keys with `input:IsKeyDown(input.KeyCode.Space)`. `input:ShowScreen()` brings it back, while `Ctrl+C` cancels a running script.

## Files and persistence

Each computer keeps a separate virtual file system. On the server, its files live in `ASTRAC/<computer id>` inside the world save, with terminal session data beside them. That is what lets the little history of a session survive a restart.

The home directory starts at `/home/operator`. Astronautics creates `home/operator` `.config` and `logs` when the computer first boots. Text files are UTF 8 and each file is limited to 1 MiB. The whole computer is limited to 10 MiB including its saved terminal data.

The terminal saves its working directory command history output and open application state. Running scripts are temporary and stop when their computer unloads or is removed.

Files cannot escape the computer root and symbolic links are rejected. `rm` only removes a file or an empty directory and it protects the computer root and home directories.

If a saved application is no longer registered when the computer boots, Astronautics closes it and prints a message in the terminal. The addon that provides it needs to be present for that application to remain available.

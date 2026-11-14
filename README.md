# todo-nv

A task list is a list of lines that can be marked done. GitHub Flavored
Markdown writes one as `- [ ] text` for a task to do and `- [x] text` for
a task done (the [task list items extension](https://github.github.com/gfm/#task-list-items-extension-)
of the GFM specification). This package is `todo`, a full-screen program
for the terminal that edits such a list in a Markdown file. Space marks and
unmarks a task. The other keys are Vim's, from
[vim-motions-nv](https://novo-lang.org/packages/vim-motions-nv).

Every line of the file that is not a task is kept as it is, byte for byte,
and shown dimmed between the tasks. A file that is opened and written
again without a change is the same file.

## What it is

The program reads one file. The file is one of these, in this order:

1. the file named on the command line;
2. the first of `todo.md`, `TODO.md`, `todo.txt` and `TODO.txt` that is in
   the current folder;
3. the file named by the environment variable `TODO_FILE`;
4. `~/todo.md`.

The header names the file and which of the four chose it. A file that is
not there is created by the first `:w`. A `.txt` file has the same line
rules as a `.md` file. A `.txt` file with no task line is opened anyway,
the status line says so, and `o` adds the first task.

A **task** is a line with optional blanks, a bullet (`-`, `*` or `+`), a
space, a box (`[ ]`, `[x]` or `[X]`) and a space. The text of the task
follows. A task indented under another is a sub-task and stays where it is.
These lines are **notes**, not tasks: `- [] a`, `- [ ]a`, `- [ ]` with
nothing after the box, `1. [ ] a`, and every heading, blank line and
paragraph.

The part of a task line before its text is the **prefix**. The cursor never
enters it. `0` and `^` go to the start of the text, and the columns that
`h`, `l`, `w`, `f` and the other motions count start there.

The program does not read Markdown. It needs no Markdown parser, because
the only line shape it looks at is the one above.

Saving writes the lines back exactly. A line the user did not change is
written from the bytes that were read, so a line that is not valid UTF-8 is
unchanged. A line changed is written as UTF-8. Line endings are kept
per line (`\n` or `\r\n`), a new line takes the ending of the first line
that has one, and a file with no newline at its end has none after the edit.

## Install

```
novo install todo-nv --bin todo
```

From a clone of this repository, build and run the program with:

```
novo pkg build --bin todo
./todo
```

## Example

Start the program in a folder with a `todo.md` file, or give it a file:

```
todo ~/projects/groceries.md
```

A session that adds a task, marks another done, and saves:

```text
:new buy tea      adds "- [ ] buy tea" at the end and puts the cursor on it
gg                goes to the first line
jj<Space>         moves down two lines and marks that task done
dd                deletes the line; p puts it back, still done
ocall back<Esc>   opens a task below with the same bullet and indent
:wq               writes the file and leaves
```

## Keys

The motions, operators, registers, counts and the dot repeat are Vim's.
Columns count characters of the task text. Only the keys that differ from
Vim, or that the program adds, are listed here. The page `:help` shows a
shorter list inside the program.

### Normal mode

| Keys | What they do |
| --- | --- |
| `Space` | Mark an open task done, and a done task open. A count marks that many lines from the cursor. On a note it rings the bell. |
| `h` `j` `k` `l` `w` `b` `e` `0` `^` `$` `gg` `G` `f` `t` `F` `T` `;` `,` | Move, with counts. `j` and `k` move between lines, the others within the text of a line. |
| `/` `?` `n` `N` `*` `#` | Search all lines on show for the text typed. The text is not a pattern. |
| `i` `a` `I` `A` | Insert before or after the cursor, or at the start or end of the text. |
| `o` `O` | Open a task below or above, with the same blanks and bullet and an empty box. On a note they open an empty line, unless the file has no task, when they open the first. |
| `cc` `S` | Replace the text of the line. The prefix stays. |
| `dd` `yy` `D` `x` `d{motion}` `y{motion}` | Delete and yank, into the registers of Vim. |
| `p` `P` | Put a register. A line that was deleted or yanked as a task comes back as the same task. |
| `>>` `<<` | Indent or dedent a task by two spaces. A count moves that many lines. A note is not moved. |
| `J` | Join the next line to this one. The prefix of the next line is dropped. |
| `u` `Ctrl-r` `.` | Undo, redo and repeat the last change. Two hundred steps of undo are kept. |
| `v` `V` | Select characters or lines. |
| `Ctrl-d` `Ctrl-u` `Ctrl-f` `Ctrl-b` `Ctrl-e` `Ctrl-y` `zt` `zz` `zb` | Scroll. |
| `:` | The command line. |

### Visual mode

| Keys | What they do |
| --- | --- |
| `Space` | Mark every task in the selection, each the other way, and leave Visual mode. |
| `d` `y` `>` `<` `J` `u` `U` `~` | As in Vim. |

### Insert mode

| Keys | What they do |
| --- | --- |
| Characters | Typed into the text of the line. |
| `Enter` | Break the line. A task breaks into two tasks, and the later one has an empty box. At the start of a task the task moves down with its box. |
| `Backspace` `Ctrl-w` `Ctrl-u` | Delete a character, a word, or the text typed. They stop at the start of the text. |
| `Alt` and a character | Insert the text the configuration gives for it. |
| `Esc` | Back to Normal mode. |

Replace mode (`R`) types over the text, and takes the same Alt chords.

### Command line

| Command | What it does |
| --- | --- |
| `:w` | Write the file. `:w FILE` writes another file and leaves the buffer as changed. |
| `:q` | Leave. Refused while the file has a change that was not written. |
| `:q!` | Leave and drop the change. |
| `:wq` `:x` | Write, then leave. `:x` writes only a changed file. |
| `:e FILE` | Read another file. `:e!` drops a change, and `:e!` with no name reads the file again. |
| `:new TEXT` | Add the open task `- [ ] TEXT` after the last line. In an empty file it takes the empty line. |
| `:done` `:undone` `:all` | Show only done tasks, only open tasks, or every line. Notes are not shown under a filter. |
| `:sort` | Within each run of consecutive tasks, put the done tasks below the open ones. A task keeps the lines under it that are indented more than the first task of the run. |
| `:N` | Go to line N of those on show. |
| `:help` | Show the keys. Any key closes the page. |

On the command line `Backspace`, `Ctrl-u`, `Ctrl-w`, `Esc` and `Enter` work
as in Vim. `Backspace` on an empty line leaves the command line.

## Configuration

The file `~/.config/todo/config.toml`, or the file named by `--config`, is
TOML. Its `[keys]` table maps an Alt chord to the text it inserts in Insert
mode, Replace mode and the command line. The name is `alt-` and the
character pressed with Alt, which is a letter, a digit, `_` or `-`.

```toml
[keys]
alt-a = "å"
alt-o = "ø"
alt-e = "æ"
alt-A = "Å"
alt-O = "Ø"
alt-E = "Æ"
```

A terminal sends Alt and a letter as the Escape character and the letter.
The program tells the pair from the Escape key by a short wait, as
termios-nv does. A chord with no entry rings the bell. A configuration file
that is not TOML is named in the status line and gives no chords.

## What the package contains

| Module | Contents |
| --- | --- |
| `todorow` | A line of the file: its prefix, its kind, its bytes, and the edits that answer a new line. |
| `todobuf` | The lines as a text for vim-motions-nv, the actions it answers, the undo stack, the registers' rows, the filters, search and sort. |
| `todoapp` | The program without a terminal: one key in, the lines, the cursor, the mode and the command line changed. |
| `todoview` | The frame of cells for the app and the size of the window. |
| `todoterm` | Raw mode, the alternate screen, the read loop and the writing of frames. |
| `todocli` | The arguments and the lookup of the file. |
| `todoconf` | The configuration file. |

## The rules a user needs

1. A line is a task only by its shape. A line typed into a note that gains
   the shape of a task is a task from then on.
2. A task is marked by one character of the box. The rest of the line is
   not rewritten.
3. A line deleted and put back is the same task. The program keeps the
   rows of the last thirty-two deletes and yanks by line, and a put of the
   same text brings the rows back. A line put from a register whose rows
   are no longer kept is a note.
4. A task opened under a filter stays on show until the filter is changed.
5. A tab is shown as one space, and the cursor counts it as one column.
6. A line wider than the window is cut at the right edge. The line the
   cursor is on is moved left far enough to show the cursor.
7. `:w` writes the file in place. It does not check whether another
   program changed the file after it was read.

## What is not Vim

The model is vim-motions-nv's, and its departures from Vim apply: Visual
block mode, wrapping lines, `q` and `@`, the registers `":`, `"/` and `"%`,
text objects for tags, and the other items its README lists. The program
adds these:

- **Search.** The text after `/` or `?` is searched for as written. There
  are no patterns, no ignore-case option and no highlight of matches.
- **Insert mode.** `Ctrl-v`, `Ctrl-o`, completion and digraphs are not
  there.
- **Case changes.** `~`, `gu`, `gU` and `g~` change the case of ASCII,
  Latin-1, Greek and Cyrillic letters.
- **Signals.** The terminal is in full raw mode, so `Ctrl-c` and `Ctrl-z`
  reach the program as keys. A SIGTERM or SIGINT sent from outside ends the
  program, and the terminal is given back.
- **Command line.** There is no history, no completion and no ranges. A
  leading `'<,'>` is dropped.
- **Files.** One file is open at a time. There are no swap files and no
  backup.

## What is not included

- **Markdown rendering.** Notes are shown as text, dimmed.
- **Due dates, priorities and tags.** A task is a line, and the text is
  whatever the user types.
- **Mouse and bracketed paste.** The program asks the terminal for
  neither. Pasted text arrives as keys.
- **Windows.** The terminal interface is POSIX termios.

## Development

The package depends on vim-motions-nv by path, `vim-motions-nv = { path =
"../vim-motions-nv" }` in `novo.toml`, and needs a checkout of it beside
this one. The suites are run with `novo test --isolate tests/NAME_tests.nv`,
and `bash tests/coverage.sh` measures the lines of `src/`. The program
declares no `@ffi` function. The suite `tests/term_tests.nv` declares the
six libc calls that open a pseudoterminal as `@ffi` functions, and drives
the program on it.

## Related packages

[vim-motions-nv](https://novo-lang.org/packages/vim-motions-nv) is the
modal editing model: a key in, actions out.
[termios-nv](https://novo-lang.org/packages/termios-nv) puts the terminal
in raw mode and reads keys.
[keymap-nv](https://novo-lang.org/packages/keymap-nv) decodes the bytes of
those keys. [tui-nv](https://novo-lang.org/packages/tui-nv) holds the
buffer of cells and the difference between two frames.
[ansi-nv](https://novo-lang.org/packages/ansi-nv) builds the escape
sequences and the styles of cells.

## Tests

| Suite | What it asserts |
| --- | --- |
| `tests/file_tests.nv` | What a task is. That each of thirteen files, an empty one, one with Windows endings, one with bytes that are not UTF-8 and one of 5,000 lines among them, is the same bytes after it is opened and written. |
| `tests/session_tests.nv` | Typed sessions: the lines, the cursor, the mode and the written file after Space, `dd` and `p`, `o`, `u`, `/`, Visual mode, the command line, filters and Alt chords. |
| `tests/buffer_tests.nv` | The buffer, the rows, search and sort called without keys. |
| `tests/view_tests.nv` | The frames, as text and as the style of single cells. |
| `tests/cli_tests.nv` | The arguments, the order of the lookup in folders that hold both `todo.md` and `todo.txt`, and the configuration. |
| `tests/term_tests.nv` | The program on a pseudoterminal: the bytes it writes, the exit status, a resize, a request to stop. |
| `tests/speed_tests.nv` | A file of 5,000 lines opens, moves to the end, marks a task and is written in under 50 milliseconds each. |

## Licence

Apache-2.0.

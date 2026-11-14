# Changelog

All notable changes to todo-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.0 — 2026-11-14

The first release. It provides `todo`, a full-screen terminal program over
a Markdown file of tasks.

- A task is a line `- [ ] text` or `- [x] text`, with the bullets `-`, `*`
  and `+` and any indent. Every other line is kept byte for byte, and a
  file read and written without a change is the same bytes, including
  Windows line endings, a missing newline at the end and bytes that are not
  UTF-8.
- The file is the argument, else the first of `todo.md`, `TODO.md`,
  `todo.txt` and `TODO.txt` in the current folder, else `$TODO_FILE`, else
  `~/todo.md`. The header names the file and how it was chosen. A `.txt`
  file with no task line is opened, and `o` adds its first task.
- Normal mode takes Vim's motions, operators, registers, counts, search,
  undo and the dot repeat from vim-motions-nv 0.1.0, over the text of each
  task. Space marks and unmarks the task under the cursor, or every task
  selected in Visual mode.
- Insert mode edits the text of a task. `o`, `O` and Enter open tasks with
  the same bullet and indent. `>>` and `<<` indent a task by two spaces.
- The command line has `:w`, `:q`, `:q!`, `:wq`, `:x`, `:e`, `:new`,
  `:done`, `:undone`, `:all`, `:sort`, `:N` and `:help`.
- `~/.config/todo/config.toml` maps Alt chords to the text they insert in
  Insert mode, Replace mode and the command line.
- The screen is drawn with tui-nv and the terminal is driven with
  termios-nv.
- vim-motions-nv is named by path in `novo.toml` until it is published.

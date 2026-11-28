# Minishell

*As beautiful as a shell.*

A simple UNIX shell implementation written in C as part of the **42 School** curriculum, replicating core functionalities of `bash`.

---

## Features

- **Prompt & History:** Interactive command-line prompt with working command history (`readline`).
- **Execution:** Searches and launches executables based on the `PATH` variable or relative/absolute paths.
- **Quotes Handling:**
  - Single quotes (`'`): Prevent interpretation of all meta-characters.
  - Double quotes (`"`): Prevent interpretation of meta-characters except `$`.
- **Redirections:**
  - `<` Redirect input
  - `>` Redirect output
  - `<<` Heredoc (reads input until a delimiter is seen)
  - `>>` Redirect output in append mode
- **Pipes (`|`):** Connects the standard output of each command to the standard input of the next.
- **Environment Variables:** Expands `$VAR` and `$?` (exit status of the most recently executed foreground pipeline).
- **Signals:** Handles `ctrl-C`, `ctrl-D`, and `ctrl-\` interactively like `bash`.
- **Built-in Commands:**
  - `echo` (with `-n` option)
  - `cd` (relative or absolute path)
  - `pwd` (no options)
  - `export` (no options)
  - `unset` (no options)
  - `env` (no options or arguments)
  - `exit` (no options)

---

## Installation & Usage

### Prerequisites
- `gcc` or `clang`
- `make`
- `readline` library

### Compilation
Clone the repository and compile the project using `make`:

```bash
git clone [https://github.com/o-uno42/minishell.git](https://github.com/o-uno42/minishell.git)
cd minishell
make

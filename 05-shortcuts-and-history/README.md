<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Reference Guide: Command-Line Shortcuts & History

In this section of my Linux learning journey, I explored command-line shortcuts and Bash history features that make navigating, editing, and reusing commands in the Linux terminal more efficient.

Credit to Colt Steele's Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing the foundational knowledge used to create this reference guide.

## Command-Line Shortcuts

Keyboard shortcuts allow users to work more efficiently in the terminal while minimizing the need to move their hands away from the home position on the keyboard.

### Clearing the Terminal

- `Ctrl+l` — Clears the visible terminal screen.
  - Command history is retained.
  - Previous terminal output can be accessed by scrolling up.

### Navigating Within a Line

| Shortcut | Description |
| --- | --- |
| `Ctrl+a` | Moves the cursor to the beginning of the line. |
| `Ctrl+e` | Moves the cursor to the end of the line. |

### Moving Between Characters

| Shortcut | Description |
| --- | --- |
| `Ctrl+f` | Moves the cursor forward one character, equivalent to the right arrow key. |
| `Ctrl+b` | Moves the cursor backward one character, equivalent to the left arrow key. |

### Moving Between Words

| Shortcut | Description |
| --- | --- |
| `Alt+f` | Moves the cursor forward to the end of a word. |
| `Alt+b` | Moves the cursor backward to the beginning of a word. |

### Swapping Characters and Words

- `Ctrl+t` — Swaps the character at the cursor with the character preceding it.
  - Example: `fu|or` → `four`
- `Alt+t` — Swaps the word before the cursor with the word following the cursor, or the last two words if the cursor is at the end of the line.
  - Example: `two one|` → `one two`

The `|` symbol in these examples represents the cursor position and is not part of the command.

### Killing Text

In Bash, "killing" text refers to removing text from the command line and storing it in the kill-ring so that it can be retrieved later.

#### Killing Parts of a Line

- `Ctrl+k` — Kills text from the cursor position to the end of the line.
  - Example: `one |two three` → `one `
- `Ctrl+u` — Kills text from the cursor position to the beginning of the line.
  - Example: `one |two three` → `two three`

#### Killing Parts of a Word

- `Alt+d` — Kills text from the cursor position to the end of the word.
  - Example: `Hello w|orld` → `Hello w`
- `Ctrl+w` or `Alt+Delete` — Kills text from the cursor position to the beginning of the word.
  - Example: `Hello w|orld` → `Hello orld`

#### Deleting a Character

- `Ctrl+d` — Deletes the character at the cursor position.
  - Example: `t|wo` → `to`
  - Unlike killed text, a character deleted this way is not added to the kill-ring.

### Yanking Text from the Kill-Ring

- `Ctrl+y` — Retrieves the most recently killed text from the kill-ring and inserts it at the current cursor position.

## Bash History

Bash maintains a history of previously entered commands, allowing users to review, retrieve, and reuse commands without having to type them again.

By default, Bash stores saved command history in the `~/.bash_history` file.

### History Storage

The amount of history retained by Bash can be configured in a Bash configuration file (`~/.bashrc`).

| Command | Description |
| --- | --- |
| `echo $HISTFILESIZE` | Displays the configured maximum number of lines retained in the history file. |
| `echo $HISTSIZE` | Displays the configured maximum number of commands retained in the in-memory history list. |

The in-memory history list may contain commands from previous sessions as well as the current session. Commands are typically saved to the history file when the shell exits.

### Navigating Command History

- `Up Arrow` — Scrolls up in the history one command at a time to older commands.
- `Down Arrow` — Scrolls down in the history one command at a time to more recent commands.

### Viewing Command History

- `history` — Displays a numbered list of commands in the current history list.
- `history | less` — Displays command history through the `less` pager, making longer histories easier to navigate.

When viewing history using `less`, the following shortcuts are available:

| Shortcut | Description |
| --- | --- |
| `Space` or `f` | Moves forward one page. |
| `b` | Moves backward one page. |
| `q` | Exits the page. |

### History Expansion

History expansion allows users to re-execute previously entered commands without having to type them again.

**Syntax:**

`!<number>`

**Example:**

`!20`

This re-executes the command associated with history entry number 20.

It is important to verify which command is associated with a history entry before re-executing it, especially when working with commands that modify or delete files.

### Searching Command History

The `Ctrl+r` shortcut activates Bash's reverse incremental search, displayed as `reverse-i-search`.

1. Press `Ctrl+r` to activate the search.
2. Begin typing a portion of a previously entered command. Bash will display a matching command from its history.
3. Press `Ctrl+r` again to cycle backward through additional matches.
4. Press `Enter` to execute the displayed command, or use the left or right arrow key to exit the search and edit the command before executing it.
5. Press `Ctrl+g` to cancel the search without executing the command.

## Additional Reference

- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)

---

✨ Although this section of the course didn't include a formal exercise, I took some time to practice the shortcuts and explore Bash's history features to become more familiar with them. I thought it would be helpful to create a reference guide that I can revisit as I continue learning Linux and that others can use as well.

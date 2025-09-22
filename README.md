# vim
how to use vim text edior

# Vim Cheat Sheet

## Modes
- **Normal mode**: Navigation and commands (press `ESC` to return here)
- **Insert mode**: Text editing (`i` to enter)
- **Visual mode**: Text selection (`v` to enter)
- **Command mode**: Enter commands (`:` to enter)

## Basic Navigation
| Command | Action                        |
|---------|-------------------------------|
| `h`     | Move left                    |
| `j`     | Move down                    |
| `k`     | Move up                      |
| `l`     | Move right                   |
| `0`     | Start of line                |
| `^`     | First non-blank character    |
| `$`     | End of line                  |
| `w`     | Jump to next word            |
| `b`     | Jump to previous word        |
| `gg`    | Go to first line             |
| `G`     | Go to last line              |
| `:n`    | Go to line n (example: `:10`) |

## Insert Mode Commands
| Command | Action                      |
|---------|-----------------------------|
| `i`     | Insert before cursor        |
| `a`     | Insert after cursor         |
| `I`     | Insert at beginning of line |
| `A`     | Insert at end of line       |
| `o`     | Open new line below         |
| `O`     | Open new line above         |
| `ESC`   | Exit insert mode            |

## Editing Text
| Command     | Action                           |
|-------------|---------------------------------|
| `x`         | Delete character under cursor   |
| `dw`        | Delete from cursor to next word |
| `dd`        | Delete current line             |
| `yy` (or `Y`)| Yank (copy) current line        |
| `p`         | Paste after cursor              |
| `u`         | Undo                           |
| `Ctrl + r`  | Redo                           |
| `r<char>`   | Replace character with `<char>` |
| `~`         | Toggle case of character        |

## Visual Mode
| Command | Action                       |
|---------|------------------------------|
| `v`     | Start visual mode (char-wise selection) |
| `V`     | Start linewise visual mode   |
| `Ctrl+v`| Start blockwise visual mode  |
| `y`     | Yank (copy) selected text    |
| `d`     | Delete selected text         |
| `>`     | Indent selected text right   |
| `<`     | Indent selected text left    |
| `ESC`   | Exit visual mode             |

## Searching
| Command | Action                          |
|---------|--------------------------------|
| `/pattern` | Search forward for "pattern"  |
| `?pattern` | Search backward for "pattern" |
| `n`       | Repeat search in same direction|
| `N`       | Repeat search in opposite direction |

## Saving & Exiting
| Command | Action             |
|---------|--------------------|
| `:w`    | Save file          |
| `:q`    | Quit Vim           |
| `:wq`   | Save and quit      |
| `:q!`   | Quit without saving|

## Splits & Tabs
| Command  | Action                  |
|----------|-------------------------|
| `:split` | Horizontal split        |
| `:vsplit`| Vertical split          |
| `Ctrl+w, h/j/k/l` | Move between splits |

## Marks & Jumps
| Command | Action                          |
|---------|--------------------------------|
| `m{a-z}`| Mark current cursor position with letter |
| `'a`    | Jump to line of mark `a`       |
| `` `a`` | Jump to exact cursor position of mark `a` |

---

*This cheat sheet covers essential Vim operations for beginners and intermediate users.*  

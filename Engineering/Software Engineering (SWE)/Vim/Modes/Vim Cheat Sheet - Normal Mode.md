# Vim Cheat Sheet - Normal Mode

<a href="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_normal_mode.jpeg" target="_blank">

<img src="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_normal_mode.jpeg" width="600" alt="Cheat Sheet">

</a>

Normal mode is the default mode in Vim. It's designed for navigating and manipulating text efficiently.

## Navigation

### Basic Movement
| Key | Action |
|-----|--------|
| `h` | Move left |
| `j` | Move down |
| `k` | Move up |
| `l` | Move right |
| `gj` | Move down (display line) |
| `gk` | Move up (display line) |

### Word Movement
| Key | Action |
|-----|--------|
| `w` | Jump to start of next word |
| `W` | Jump to start of next WORD (whitespace-delimited) |
| `e` | Jump to end of word |
| `E` | Jump to end of WORD |
| `b` | Jump to start of previous word |
| `B` | Jump to start of previous WORD |
| `ge` | Jump to end of previous word |

### Line Movement
| Key | Action |
|-----|--------|
| `0` | Jump to start of line |
| `^` | Jump to first non-blank character |
| `$` | Jump to end of line |
| `g_` | Jump to last non-blank character |
| `+` | Move to first non-blank of next line |
| `-` | Move to first non-blank of previous line |

### Screen Movement
| Key | Action |
|-----|--------|
| `H` | Move to top of screen |
| `M` | Move to middle of screen |
| `L` | Move to bottom of screen |
| `Ctrl+f` | Page down |
| `Ctrl+b` | Page up |
| `Ctrl+d` | Half page down |
| `Ctrl+u` | Half page up |
| `Ctrl+e` | Scroll down one line |
| `Ctrl+y` | Scroll up one line |
| `zz` | Center cursor on screen |
| `zt` | Position cursor at top |
| `zb` | Position cursor at bottom |

### Document Movement
| Key | Action |
|-----|--------|
| `gg` | Go to first line |
| `G` | Go to last line |
| `{number}G` | Go to line {number} |
| `{number}gg` | Go to line {number} |
| `%` | Jump to matching bracket |

### Character Search (within line)
| Key | Action |
|-----|--------|
| `f{char}` | Jump to next occurrence of {char} |
| `F{char}` | Jump to previous occurrence of {char} |
| `t{char}` | Jump to before next occurrence of {char} |
| `T{char}` | Jump to after previous occurrence of {char} |
| `;` | Repeat last f, F, t, or T |
| `,` | Repeat last f, F, t, or T (reverse) |

### Search
| Key | Action |
|-----|--------|
| `/{pattern}` | Search forward for pattern |
| `?{pattern}` | Search backward for pattern |
| `n` | Repeat search in same direction |
| `N` | Repeat search in opposite direction |
| `*` | Search forward for word under cursor |
| `#` | Search backward for word under cursor |
| `g*` | Search forward (partial match) |
| `g#` | Search backward (partial match) |

## Editing

### Delete
| Key | Action |
|-----|--------|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `dd` | Delete entire line |
| `D` | Delete from cursor to end of line |
| `d{motion}` | Delete text covered by motion |
| `dw` | Delete word |
| `diw` | Delete inner word |
| `daw` | Delete a word (including space) |
| `dis` | Delete inner sentence |
| `dip` | Delete inner paragraph |
| `di"` | Delete inside quotes |
| `di(` | Delete inside parentheses |
| `di{` | Delete inside braces |
| `di[` | Delete inside brackets |
| `dit` | Delete inside HTML/XML tag |

### Change
| Key | Action |
|-----|--------|
| `c{motion}` | Change text covered by motion |
| `cc` | Change entire line |
| `C` | Change from cursor to end of line |
| `cw` | Change word |
| `ciw` | Change inner word |
| `ci"` | Change inside quotes |
| `ci(` | Change inside parentheses |
| `ct{char}` | Change until character |
| `s` | Substitute character (delete and enter insert) |
| `S` | Substitute line |
| `r{char}` | Replace character with {char} |
| `R` | Enter Replace mode |

### Copy and Paste
| Key | Action |
|-----|--------|
| `y{motion}` | Yank (copy) text covered by motion |
| `yy` | Yank entire line |
| `Y` | Yank entire line (same as yy) |
| `yw` | Yank word |
| `yiw` | Yank inner word |
| `y$` | Yank to end of line |
| `p` | Paste after cursor |
| `P` | Paste before cursor |
| `gp` | Paste and move cursor after |
| `gP` | Paste before and move cursor after |
| `]p` | Paste with auto-indent |

### Undo and Redo
| Key | Action |
|-----|--------|
| `u` | Undo |
| `Ctrl+r` | Redo |
| `U` | Undo all changes on current line |
| `.` | Repeat last change |

### Indentation
| Key | Action |
|-----|--------|
| `>>` | Indent line |
| `<<` | Unindent line |
| `>{motion}` | Indent text covered by motion |
| `<{motion}` | Unindent text covered by motion |
| `==` | Auto-indent current line |
| `={motion}` | Auto-indent text covered by motion |
| `gg=G` | Auto-indent entire file |

### Text Manipulation
| Key | Action |
|-----|--------|
| `~` | Toggle case of character |
| `g~{motion}` | Toggle case of motion |
| `gu{motion}` | Lowercase |
| `gU{motion}` | Uppercase |
| `guu` | Lowercase entire line |
| `gUU` | Uppercase entire line |
| `J` | Join current line with next |
| `gJ` | Join lines without space |

## Marks and Jumps

| Key | Action |
|-----|--------|
| `m{a-z}` | Set local mark |
| `m{A-Z}` | Set global mark |
| `'{mark}` | Jump to line of mark |
| `` `{mark} `` | Jump to exact position of mark |
| `''` | Jump to last jump position |
| ``` `` ``` | Jump to exact last position |
| `Ctrl+o` | Jump to older position in jump list |
| `Ctrl+i` | Jump to newer position in jump list |
| `:marks` | List all marks |

## Registers

| Key | Action |
|-----|--------|
| `"{register}` | Use specified register for next operation |
| `"ayy` | Yank line into register a |
| `"ap` | Paste from register a |
| `"+y` | Yank to system clipboard |
| `"+p` | Paste from system clipboard |
| `"0p` | Paste from yank register |
| `:reg` | Show register contents |

## Macros

| Key | Action |
|-----|--------|
| `q{register}` | Start recording macro |
| `q` | Stop recording |
| `@{register}` | Play macro |
| `@@` | Replay last macro |
| `{count}@{register}` | Play macro {count} times |

## Switching Modes

| Key | Action |
|-----|--------|
| `i` | Enter Insert mode before cursor |
| `I` | Enter Insert mode at start of line |
| `a` | Enter Insert mode after cursor |
| `A` | Enter Insert mode at end of line |
| `o` | Open line below, enter Insert mode |
| `O` | Open line above, enter Insert mode |
| `v` | Enter Visual mode |
| `V` | Enter Visual Line mode |
| `Ctrl+v` | Enter Visual Block mode |
| `:` | Enter Command-line mode |

## Folding

| Key | Action |
|-----|--------|
| `zo` | Open fold |
| `zc` | Close fold |
| `za` | Toggle fold |
| `zR` | Open all folds |
| `zM` | Close all folds |
| `zj` | Move to next fold |
| `zk` | Move to previous fold |

## Windows and Tabs

| Key | Action |
|-----|--------|
| `Ctrl+w s` | Split window horizontally |
| `Ctrl+w v` | Split window vertically |
| `Ctrl+w w` | Switch windows |
| `Ctrl+w h/j/k/l` | Navigate windows |
| `Ctrl+w c` | Close window |
| `Ctrl+w o` | Close all other windows |
| `Ctrl+w =` | Equalize window sizes |
| `gt` | Next tab |
| `gT` | Previous tab |
| `{n}gt` | Go to tab {n} |

## Miscellaneous

| Key | Action |
|-----|--------|
| `ZZ` | Save and quit |
| `ZQ` | Quit without saving |
| `Ctrl+g` | Show file info |
| `g Ctrl+g` | Show detailed cursor position |
| `ga` | Show ASCII value of character |
| `gf` | Open file under cursor |
| `K` | Look up word under cursor in man pages |

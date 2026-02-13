# Vim Cheat Sheet - Insert Mode

<a href="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_insert_mode.jpeg" target="_blank">

<img src="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_insert_mode.jpeg" width="600" alt="Cheat Sheet">

</a>

Insert mode is where you type and edit text directly, similar to most other text editors.
## Entering Insert Mode

From Normal mode, use these keys to enter Insert mode:

| Key | Action |
|-----|--------|
| `i` | Insert before cursor |
| `I` | Insert at beginning of line (first non-blank) |
| `gI` | Insert at column 1 |
| `a` | Append after cursor |
| `A` | Append at end of line |
| `o` | Open new line below |
| `O` | Open new line above |
| `s` | Substitute character (delete char, enter insert) |
| `S` | Substitute line (delete line, enter insert) |
| `c{motion}` | Change text (delete motion, enter insert) |
| `C` | Change to end of line |
| `cc` | Change entire line |
| `gi` | Insert at last insert position |

## Exiting Insert Mode

| Key | Action |
|-----|--------|
| `Esc` | Return to Normal mode |
| `Ctrl+[` | Return to Normal mode (alternative) |
| `Ctrl+c` | Return to Normal mode (may cancel operations) |
| `Ctrl+o` | Execute one Normal mode command, then return |

## Navigation in Insert Mode

While in Insert mode, you can navigate using:

| Key | Action |
|-----|--------|
| `Arrow keys` | Move cursor |
| `Home` | Move to start of line |
| `End` | Move to end of line |
| `Page Up` | Move page up |
| `Page Down` | Move page down |
| `Ctrl+Left` | Move word left |
| `Ctrl+Right` | Move word right |

### Ctrl+O Navigation

Using `Ctrl+o`, you can execute any Normal mode command and return to Insert mode:

| Key | Action |
|-----|--------|
| `Ctrl+o h` | Move left |
| `Ctrl+o l` | Move right |
| `Ctrl+o j` | Move down |
| `Ctrl+o k` | Move up |
| `Ctrl+o w` | Move word forward |
| `Ctrl+o b` | Move word backward |
| `Ctrl+o 0` | Move to start of line |
| `Ctrl+o $` | Move to end of line |
| `Ctrl+o gg` | Go to beginning of file |
| `Ctrl+o G` | Go to end of file |

## Deleting Text

| Key | Action |
|-----|--------|
| `Backspace` | Delete character before cursor |
| `Delete` | Delete character under cursor |
| `Ctrl+h` | Delete character before cursor (same as Backspace) |
| `Ctrl+w` | Delete word before cursor |
| `Ctrl+u` | Delete from cursor to start of line |
| `Ctrl+k` | Delete from cursor to end of line (if digraphs enabled) |

## Special Insertions

### Registers and Special Characters

| Key | Action |
|-----|--------|
| `Ctrl+r {register}` | Insert contents of register |
| `Ctrl+r "` | Insert unnamed register (last delete/yank) |
| `Ctrl+r 0` | Insert yank register |
| `Ctrl+r +` | Insert system clipboard |
| `Ctrl+r *` | Insert primary selection (X11) |
| `Ctrl+r =` | Insert expression result (expression register) |
| `Ctrl+r /` | Insert last search pattern |
| `Ctrl+r :` | Insert last command |
| `Ctrl+r %` | Insert current filename |
| `Ctrl+r #` | Insert alternate filename |

### Literal and Special Characters

| Key | Action |
|-----|--------|
| `Ctrl+v {char}` | Insert character literally |
| `Ctrl+v {number}` | Insert character by decimal code |
| `Ctrl+v x{hex}` | Insert character by hex code |
| `Ctrl+v u{hex}` | Insert Unicode character |
| `Ctrl+v Tab` | Insert literal Tab |
| `Ctrl+v Esc` | Insert literal Escape character |
| `Ctrl+q` | Same as Ctrl+v (on some systems) |
| `Ctrl+k {char1}{char2}` | Insert digraph |

### Common Digraphs

| Keys | Result | Description |
|------|--------|-------------|
| `Ctrl+k Co` | © | Copyright |
| `Ctrl+k Rg` | ® | Registered |
| `Ctrl+k TM` | ™ | Trademark |
| `Ctrl+k +-` | ± | Plus-minus |
| `Ctrl+k 12` | ½ | One-half |
| `Ctrl+k ->` | → | Right arrow |
| `Ctrl+k <-` | ← | Left arrow |
| `Ctrl+k OK` | ✓ | Checkmark |

## Auto-Completion

| Key | Action |
|-----|--------|
| `Ctrl+n` | Complete next match (generic) |
| `Ctrl+p` | Complete previous match (generic) |
| `Ctrl+x Ctrl+n` | Complete from current file |
| `Ctrl+x Ctrl+i` | Complete from included files |
| `Ctrl+x Ctrl+f` | Complete filename |
| `Ctrl+x Ctrl+l` | Complete whole line |
| `Ctrl+x Ctrl+k` | Complete from dictionary |
| `Ctrl+x Ctrl+t` | Complete from thesaurus |
| `Ctrl+x Ctrl+]` | Complete from tags |
| `Ctrl+x Ctrl+o` | Omni completion |
| `Ctrl+x Ctrl+u` | User-defined completion |
| `Ctrl+x Ctrl+v` | Vim command completion |
| `Ctrl+x Ctrl+d` | Complete macro definitions |
| `Ctrl+x Ctrl+s` | Spelling suggestions |

### Navigating Completion Menu

| Key | Action |
|-----|--------|
| `Ctrl+n` | Select next item |
| `Ctrl+p` | Select previous item |
| `Ctrl+y` | Accept selected item |
| `Ctrl+e` | Cancel and return to original text |
| `Enter` | Accept and insert newline |
| `Esc` | Cancel completion |

## Indentation

| Key | Action |
|-----|--------|
| `Ctrl+t` | Increase indent |
| `Ctrl+d` | Decrease indent |
| `0 Ctrl+d` | Remove all indentation |
| `^ Ctrl+d` | Remove indent, restore on next line |
| `Tab` | Insert Tab or trigger completion |

## Line Operations

| Key | Action |
|-----|--------|
| `Enter` | Insert new line |
| `Ctrl+j` | Insert new line (same as Enter) |
| `Ctrl+m` | Insert new line (same as Enter) |
| `Ctrl+a` | Insert previously inserted text |
| `Ctrl+@` | Insert previously inserted text and exit |
| `Ctrl+y` | Insert character from line above |
| `Ctrl+e` | Insert character from line below |

## Expression Register

The expression register (`Ctrl+r =`) lets you insert the result of a Vim expression:

| Example | Result |
|---------|--------|
| `Ctrl+r =5*5` | Inserts 25 |
| `Ctrl+r =strftime('%Y-%m-%d')` | Inserts current date |
| `Ctrl+r =expand('%')` | Inserts current filename |
| `Ctrl+r =line('.')` | Inserts current line number |

## Scrolling While in Insert Mode

| Key | Action |
|-----|--------|
| `Ctrl+o zz` | Center screen on cursor |
| `Ctrl+o zt` | Scroll cursor to top |
| `Ctrl+o zb` | Scroll cursor to bottom |
| `Ctrl+o Ctrl+e` | Scroll down one line |
| `Ctrl+o Ctrl+y` | Scroll up one line |

## Tips and Tricks

### Quick Corrections

| Pattern | Usage |
|---------|-------|
| `Ctrl+w` | Made a typo? Delete the whole word |
| `Ctrl+u` | Delete to start and retype |
| `Ctrl+o u` | Undo last change, stay in insert |

### Efficient Insertions

| Pattern | Usage |
|---------|-------|
| `Ctrl+a` | Repeat last inserted text |
| `Ctrl+r "` | Paste last yanked/deleted text |
| `Ctrl+r +` | Paste from system clipboard |

### Common Workflows

**Duplicating a line:**
1. `Esc` to Normal mode
2. `yyp` to yank and paste
3. `A` to append at end

**Quick formatting:**
1. `Ctrl+o gqap` - Format paragraph
2. Continue typing

**Insert mode escape sequences:**

| Sequence | Purpose |
|----------|---------|
| `Ctrl+o :w Enter` | Save without leaving insert |
| `Ctrl+o /pattern Enter` | Search, then continue insert |
| `Ctrl+o @@` | Run last macro, continue insert |

## Insert Mode Settings

These commands affect Insert mode behavior (run in Command-line mode):

| Command | Effect |
|---------|--------|
| `:set paste` | Disable auto-indent for pasting |
| `:set nopaste` | Re-enable auto-indent |
| `:set showmatch` | Briefly jump to matching bracket |
| `:set smartindent` | Enable smart auto-indenting |
| `:set autoindent` | Copy indent from current line |
| `:set expandtab` | Use spaces instead of tabs |
| `:set tabstop=4` | Set tab width |
| `:set softtabstop=4` | Set soft tab width |
| `:set shiftwidth=4` | Set indent width |

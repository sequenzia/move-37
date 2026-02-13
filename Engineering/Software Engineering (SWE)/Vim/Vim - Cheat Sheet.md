# Vim - Cheat Sheet

## Modes

| Key | Action |
|-----|--------|
| `i` | Insert mode (before cursor) |
| `I` | Insert at beginning of line |
| `a` | Insert mode (after cursor) |
| `A` | Insert at end of line |
| `o` | Open new line below |
| `O` | Open new line above |
| `v` | Visual mode (character) |
| `V` | Visual mode (line) |
| `Ctrl+v` | Visual block mode |
| `R` | Replace mode |
| `Esc` | Return to Normal mode |

## Navigation

### Basic Movement

| Key  | Action                           |
| ---- | -------------------------------- |
| `h`  | Left                             |
| `j`  | Down                             |
| `k`  | Up                               |
| `l`  | Right                            |
| `w`  | Next word (start)                |
| `W`  | Next WORD (whitespace-delimited) |
| `e`  | Next word (end)                  |
| `E`  | Next WORD (end)                  |
| `b`  | Previous word (start)            |
| `B`  | Previous WORD                    |
| `ge` | Previous word (end)              |

### Line Navigation

| Key | Action |
|-----|--------|
| `0` | Beginning of line |
| `^` | First non-blank character |
| `$` | End of line |
| `g_` | Last non-blank character |
| `f{char}` | Jump to next {char} on line |
| `F{char}` | Jump to previous {char} on line |
| `t{char}` | Jump to before next {char} |
| `T{char}` | Jump to after previous {char} |
| `;` | Repeat last f/F/t/T |
| `,` | Repeat last f/F/t/T (reverse) |

### Document Navigation

| Key | Action |
|-----|--------|
| `gg` | Go to first line |
| `G` | Go to last line |
| `{n}G` | Go to line n |
| `:{n}` | Go to line n |
| `Ctrl+f` | Page down |
| `Ctrl+b` | Page up |
| `Ctrl+d` | Half page down |
| `Ctrl+u` | Half page up |
| `H` | Top of screen |
| `M` | Middle of screen |
| `L` | Bottom of screen |
| `zz` | Center cursor on screen |
| `zt` | Cursor to top of screen |
| `zb` | Cursor to bottom of screen |
| `%` | Jump to matching bracket |
| `{` | Previous paragraph |
| `}` | Next paragraph |
| `(` | Previous sentence |
| `)` | Next sentence |

## Editing

### Basic Operations

| Key | Action |
|-----|--------|
| `x` | Delete character under cursor |
| `X` | Delete character before cursor |
| `r{char}` | Replace single character |
| `s` | Substitute character (delete + insert) |
| `S` | Substitute line |
| `C` | Change to end of line |
| `D` | Delete to end of line |
| `J` | Join line below |
| `gJ` | Join line below (no space) |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat last command |
| `~` | Toggle case |
| `gU{motion}` | Uppercase |
| `gu{motion}` | Lowercase |

### Delete Commands

| Key | Action |
|-----|--------|
| `dd` | Delete line |
| `dw` | Delete word |
| `d$` or `D` | Delete to end of line |
| `d0` | Delete to beginning of line |
| `dgg` | Delete to beginning of file |
| `dG` | Delete to end of file |
| `d{motion}` | Delete over motion |
| `diw` | Delete inner word |
| `daw` | Delete a word (with space) |
| `di"` | Delete inside quotes |
| `da"` | Delete around quotes |
| `di(` | Delete inside parentheses |
| `di{` | Delete inside braces |
| `dit` | Delete inside HTML tag |

### Change Commands

| Key | Action |
|-----|--------|
| `cc` | Change entire line |
| `cw` | Change word |
| `c$` or `C` | Change to end of line |
| `ciw` | Change inner word |
| `ci"` | Change inside quotes |
| `ci(` | Change inside parentheses |
| `ci{` | Change inside braces |
| `cit` | Change inside HTML tag |
| `c{motion}` | Change over motion |

### Yank (Copy) and Put (Paste)

| Key | Action |
|-----|--------|
| `yy` | Yank line |
| `yw` | Yank word |
| `y$` | Yank to end of line |
| `y{motion}` | Yank over motion |
| `p` | Put after cursor |
| `P` | Put before cursor |
| `"ay` | Yank to register a |
| `"ap` | Put from register a |
| `"+y` | Yank to system clipboard |
| `"+p` | Put from system clipboard |
| `"0p` | Put from yank register (not deleted text) |

### Indentation

| Key | Action |
|-----|--------|
| `>>` | Indent line |
| `<<` | Outdent line |
| `>{motion}` | Indent over motion |
| `<{motion}` | Outdent over motion |
| `=` | Auto-indent |
| `gg=G` | Auto-indent entire file |

## Search and Replace

### Search

| Key | Action |
|-----|--------|
| `/{pattern}` | Search forward |
| `?{pattern}` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `*` | Search word under cursor (forward) |
| `#` | Search word under cursor (backward) |
| `:noh` | Clear search highlighting |

### Replace

| Key | Action |
|-----|--------|
| `:s/old/new/` | Replace first on line |
| `:s/old/new/g` | Replace all on line |
| `:%s/old/new/g` | Replace all in file |
| `:%s/old/new/gc` | Replace all with confirmation |
| `:%s/old/new/gi` | Replace all (case insensitive) |

## Visual Mode

| Key | Action |
|-----|--------|
| `v` | Start visual (character) |
| `V` | Start visual (line) |
| `Ctrl+v` | Start visual (block) |
| `o` | Move to other end of selection |
| `O` | Move to other corner (block mode) |
| `aw` | Select a word |
| `ab` | Select a block with () |
| `aB` | Select a block with {} |
| `ib` | Select inner block with () |
| `iB` | Select inner block with {} |
| `gv` | Reselect previous selection |

### Visual Mode Operations

| Key | Action |
|-----|--------|
| `d` | Delete selection |
| `y` | Yank selection |
| `c` | Change selection |
| `>` | Indent selection |
| `<` | Outdent selection |
| `u` | Lowercase selection |
| `U` | Uppercase selection |
| `~` | Toggle case |
| `:` | Command on selection |
| `I` | Insert at start of each line (block) |
| `A` | Append at end of each line (block) |

## Marks and Jumps

| Key | Action |
|-----|--------|
| `m{a-z}` | Set mark (local to file) |
| `m{A-Z}` | Set mark (global) |
| `'{mark}` | Jump to mark (line) |
| `` `{mark} `` | Jump to mark (exact position) |
| `''` | Jump to last jump location |
| ``` `` ``` | Jump to last edit location |
| `Ctrl+o` | Jump back in jump list |
| `Ctrl+i` | Jump forward in jump list |
| `:marks` | List all marks |

## Macros

| Key | Action |
|-----|--------|
| `q{register}` | Start recording macro |
| `q` | Stop recording |
| `@{register}` | Play macro |
| `@@` | Replay last macro |
| `{n}@{register}` | Play macro n times |

## Buffers, Windows, and Tabs

### Buffers

| Key | Action |
|-----|--------|
| `:e {file}` | Edit file |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |
| `:bd` | Delete buffer (close file) |
| `:ls` | List buffers |
| `:b{n}` | Go to buffer n |
| `:b {name}` | Go to buffer by name |

### Windows (Splits)

| Key | Action |
|-----|--------|
| `:sp {file}` | Horizontal split |
| `:vsp {file}` | Vertical split |
| `Ctrl+w s` | Horizontal split |
| `Ctrl+w v` | Vertical split |
| `Ctrl+w h/j/k/l` | Navigate windows |
| `Ctrl+w H/J/K/L` | Move window |
| `Ctrl+w w` | Cycle windows |
| `Ctrl+w q` | Close window |
| `Ctrl+w o` | Close all other windows |
| `Ctrl+w =` | Equal size windows |
| `Ctrl+w _` | Maximize height |
| `Ctrl+w |` | Maximize width |
| `Ctrl+w +/-` | Increase/decrease height |
| `Ctrl+w >/<` | Increase/decrease width |

### Tabs

| Key | Action |
|-----|--------|
| `:tabnew {file}` | Open in new tab |
| `:tabc` | Close tab |
| `:tabo` | Close all other tabs |
| `gt` | Next tab |
| `gT` | Previous tab |
| `{n}gt` | Go to tab n |

## Files and Sessions

| Key | Action |
|-----|--------|
| `:w` | Save |
| `:w {file}` | Save as |
| `:wq` or `ZZ` | Save and quit |
| `:q` | Quit |
| `:q!` or `ZQ` | Force quit |
| `:qa` | Quit all |
| `:wqa` | Save and quit all |
| `:x` | Save and quit (only if changed) |
| `:e!` | Reload file |
| `:r {file}` | Read file into buffer |
| `:r !{cmd}` | Read command output |

## Useful Commands

| Command | Action |
|---------|--------|
| `:set number` | Show line numbers |
| `:set relativenumber` | Relative line numbers |
| `:set paste` | Paste mode (no auto-indent) |
| `:set nopaste` | Disable paste mode |
| `:set ignorecase` | Case insensitive search |
| `:set smartcase` | Smart case search |
| `:set hlsearch` | Highlight search |
| `:set incsearch` | Incremental search |
| `:set expandtab` | Use spaces instead of tabs |
| `:set tabstop=4` | Tab width |
| `:set shiftwidth=4` | Indent width |
| `:syntax on` | Enable syntax highlighting |
| `:help {topic}` | Open help |
| `:!{cmd}` | Run shell command |
| `Ctrl+z` | Suspend Vim (return with `fg`) |

## Text Objects Reference

Text objects follow the pattern: `{operator}{a|i}{object}`

| Object | Meaning |
|--------|---------|
| `w` | word |
| `W` | WORD |
| `s` | sentence |
| `p` | paragraph |
| `"` | double quotes |
| `'` | single quotes |
| `` ` `` | backticks |
| `(` or `)` or `b` | parentheses |
| `{` or `}` or `B` | braces |
| `[` or `]` | brackets |
| `<` or `>` | angle brackets |
| `t` | HTML/XML tag |

`a` = around (includes delimiters), `i` = inner (excludes delimiters)

Examples: `diw` (delete inner word), `ca"` (change around quotes), `yi(` (yank inner parens)

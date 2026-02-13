# Vim Cheat Sheet - Cmdline Mode

<a href="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_cmdline_mode.jpeg" target="_blank">
  <img src="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_cmdline_mode.jpeg" width="600" alt="Cheat Sheet">
</a>

Command-line mode (also called Ex mode or Cmdline mode) is entered by pressing `:` from Normal mode. It allows you to execute commands, configure settings, and perform powerful text operations.

## Entering Command-Line Mode

| Key | Action                                             |
| --- | -------------------------------------------------- |
| `:` | Enter command mode                                 |
| `/` | Enter search forward mode                          |
| `?` | Enter search backward mode                         |
| `!` | Filter through external command (in Normal/Visual) |

## Exiting Command-Line Mode

| Key | Action |
|-----|--------|
| `Enter` | Execute command |
| `Esc` | Cancel and return to Normal mode |
| `Ctrl+c` | Cancel and return to Normal mode |
| `Ctrl+[` | Cancel and return to Normal mode |

## File Operations

### Opening and Saving

| Command | Action |
|---------|--------|
| `:w` | Save current file |
| `:w filename` | Save as filename |
| `:w!` | Force save (override read-only) |
| `:w !sudo tee %` | Save with sudo |
| `:wa` | Save all open buffers |
| `:e filename` | Edit/open file |
| `:e!` | Revert to last saved version |
| `:e .` | Open file explorer |
| `:r filename` | Read file and insert below cursor |
| `:r !command` | Insert output of command |
| `:saveas filename` | Save as and switch to new file |

### Quitting

| Command | Action |
|---------|--------|
| `:q` | Quit (fails if unsaved changes) |
| `:q!` | Force quit without saving |
| `:qa` | Quit all windows |
| `:qa!` | Force quit all |
| `:wq` | Save and quit |
| `:wqa` | Save all and quit |
| `:x` | Save and quit (only writes if changed) |
| `ZZ` | Save and quit (Normal mode) |
| `ZQ` | Quit without saving (Normal mode) |

### File Information

| Command | Action |
|---------|--------|
| `:f` or `Ctrl+g` | Show filename and position |
| `:pwd` | Show current directory |
| `:cd path` | Change directory |
| `:lcd path` | Change directory for current window only |

## Navigation and Line Addressing

### Go to Line

| Command | Action |
|---------|--------|
| `:{number}` | Go to line number |
| `:0` | Go to start of file |
| `:$` | Go to end of file |
| `:+5` | Go 5 lines down |
| `:-3` | Go 3 lines up |

### Line Ranges

Ranges specify which lines a command operates on:

| Range | Meaning |
|-------|---------|
| `%` | Entire file (same as 1,$) |
| `.` | Current line |
| `$` | Last line |
| `1` | First line |
| `'a` | Line with mark a |
| `'<` | Start of visual selection |
| `'>` | End of visual selection |
| `/pattern/` | Next line matching pattern |
| `?pattern?` | Previous line matching pattern |

### Range Examples

| Command | Action |
|---------|--------|
| `:1,10d` | Delete lines 1-10 |
| `:.,$d` | Delete from current line to end |
| `:%d` | Delete all lines |
| `:.,+5y` | Yank current line and next 5 |
| `:'a,'bd` | Delete from mark a to mark b |
| `:'<,'>s/old/new/g` | Substitute in visual selection |
| `:g/pattern/d` | Delete all lines matching pattern |

## Search and Replace

### Basic Search

| Command | Action |
|---------|--------|
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `:noh` | Clear search highlighting |
| `:set hlsearch` | Enable search highlighting |
| `:set nohlsearch` | Disable search highlighting |

### Substitute Command

Basic syntax: `:[range]s/pattern/replacement/[flags]`

| Command | Action |
|---------|--------|
| `:s/old/new/` | Replace first on current line |
| `:s/old/new/g` | Replace all on current line |
| `:%s/old/new/g` | Replace all in file |
| `:%s/old/new/gc` | Replace all with confirmation |
| `:%s/old/new/gi` | Replace all, case insensitive |
| `:5,10s/old/new/g` | Replace in lines 5-10 |
| `:'<,'>s/old/new/g` | Replace in visual selection |

### Substitute Flags

| Flag | Meaning |
|------|---------|
| `g` | Global (all occurrences on line) |
| `c` | Confirm each replacement |
| `i` | Case insensitive |
| `I` | Case sensitive |
| `n` | Count matches, don't replace |
| `e` | Suppress errors |
| `&` | Use previous flags |

### Special Replacement Characters

| Character | Meaning |
|-----------|---------|
| `&` | Entire matched pattern |
| `\0` | Entire matched pattern |
| `\1` to `\9` | Captured groups |
| `\u` | Uppercase next character |
| `\l` | Lowercase next character |
| `\U` | Uppercase until \E |
| `\L` | Lowercase until \E |
| `\E` | End case modification |
| `\r` | Newline |
| `\t` | Tab |

### Substitute Examples

| Command | Action |
|---------|--------|
| `:%s/\s\+$//g` | Remove trailing whitespace |
| `:%s/^\s\+//g` | Remove leading whitespace |
| `:%s/^/#/` | Add # to start of each line |
| `:%s/$/;/` | Add ; to end of each line |
| `:%s/\v(\w+)/\u\1/g` | Capitalize first letter of words |
| `:%s/\<word\>/new/g` | Replace whole word only |
| `:%s/\n//g` | Remove all newlines |
| `:%s/\r//g` | Remove Windows line endings |

## Global Commands

The global command executes a command on lines matching a pattern.

Syntax: `:[range]g/pattern/command`

| Command | Action |
|---------|--------|
| `:g/pattern/d` | Delete lines matching pattern |
| `:g!/pattern/d` | Delete lines NOT matching pattern |
| `:v/pattern/d` | Same as g! (inverse global) |
| `:g/pattern/y A` | Yank matching lines to register a |
| `:g/pattern/m$` | Move matching lines to end |
| `:g/pattern/t$` | Copy matching lines to end |
| `:g/^$/d` | Delete empty lines |
| `:g/pattern/normal @a` | Run macro on matching lines |
| `:g/TODO/p` | Print lines containing TODO |

## Buffers

| Command | Action |
|---------|--------|
| `:ls` or `:buffers` | List all buffers |
| `:b {number}` | Switch to buffer number |
| `:b {name}` | Switch to buffer by name |
| `:bn` | Next buffer |
| `:bp` | Previous buffer |
| `:bf` | First buffer |
| `:bl` | Last buffer |
| `:bd` | Delete (close) current buffer |
| `:bd!` | Force delete buffer |
| `:bd {number}` | Delete specific buffer |
| `:%bd` | Delete all buffers |
| `:bufdo {cmd}` | Execute command in all buffers |

## Windows

| Command | Action |
|---------|--------|
| `:sp` or `:split` | Split horizontally |
| `:sp filename` | Split and open file |
| `:vs` or `:vsplit` | Split vertically |
| `:vs filename` | Vertical split and open file |
| `:new` | New horizontal split with empty buffer |
| `:vnew` | New vertical split with empty buffer |
| `:close` or `:clo` | Close current window |
| `:only` or `:on` | Close all other windows |
| `:resize {n}` | Set window height |
| `:vertical resize {n}` | Set window width |
| `:windo {cmd}` | Execute command in all windows |

## Tabs

| Command | Action |
|---------|--------|
| `:tabnew` | New tab |
| `:tabnew filename` | Open file in new tab |
| `:tabc` or `:tabclose` | Close current tab |
| `:tabo` or `:tabonly` | Close all other tabs |
| `:tabn` or `:tabnext` | Next tab |
| `:tabp` or `:tabprevious` | Previous tab |
| `:tabfirst` | First tab |
| `:tablast` | Last tab |
| `:tabs` | List all tabs |
| `:tabm {n}` | Move tab to position n |
| `:tabdo {cmd}` | Execute command in all tabs |

## Marks

| Command | Action |
|---------|--------|
| `:marks` | List all marks |
| `:marks {marks}` | List specific marks |
| `:delmarks {marks}` | Delete specific marks |
| `:delmarks!` | Delete all lowercase marks |

## Registers

| Command | Action |
|---------|--------|
| `:reg` or `:registers` | Show all registers |
| `:reg {reg}` | Show specific register |
| `:let @a = "text"` | Set register content |
| `:put {reg}` | Put register content below cursor |
| `:Put {reg}` | Put register content above cursor |

## Settings and Options

### Viewing Settings

| Command | Action |
|---------|--------|
| `:set` | Show all changed settings |
| `:set all` | Show all settings |
| `:set {option}?` | Show current value |
| `:set {option}` | Enable boolean option |
| `:set no{option}` | Disable boolean option |
| `:set {option}!` | Toggle boolean option |
| `:set {option}={value}` | Set option value |
| `:set {option}+=value` | Append to option |
| `:set {option}-=value` | Remove from option |

### Common Settings

| Command | Action |
|---------|--------|
| `:set number` | Show line numbers |
| `:set relativenumber` | Show relative line numbers |
| `:set nonumber` | Hide line numbers |
| `:set wrap` | Enable line wrapping |
| `:set nowrap` | Disable line wrapping |
| `:set ignorecase` | Case insensitive search |
| `:set smartcase` | Smart case search |
| `:set incsearch` | Incremental search |
| `:set hlsearch` | Highlight search results |
| `:set expandtab` | Use spaces instead of tabs |
| `:set tabstop=4` | Tab width |
| `:set shiftwidth=4` | Indent width |
| `:set autoindent` | Auto indent |
| `:set smartindent` | Smart indent |
| `:set cursorline` | Highlight current line |
| `:set colorcolumn=80` | Show column marker |
| `:set list` | Show invisible characters |
| `:set paste` | Paste mode (disable auto-indent) |
| `:set mouse=a` | Enable mouse |
| `:set clipboard=unnamedplus` | Use system clipboard |
| `:syntax on` | Enable syntax highlighting |
| `:syntax off` | Disable syntax highlighting |
| `:filetype plugin indent on` | Enable filetype detection |

## Macros and Commands

| Command | Action |
|---------|--------|
| `:@{register}` | Execute register as command |
| `:normal {commands}` | Execute Normal mode commands |
| `:normal @a` | Run macro a on current line |
| `:%normal @a` | Run macro a on all lines |
| `:execute {expr}` | Execute expression as command |

## External Commands

| Command | Action |
|---------|--------|
| `:!{command}` | Run external command |
| `:r !{command}` | Insert command output |
| `:.!{command}` | Replace line with command output |
| `:%!{command}` | Filter entire file through command |
| `:'<,'>!{command}` | Filter selection through command |
| `:shell` | Open shell (exit returns to Vim) |
| `:terminal` | Open terminal in Vim |

### Common External Commands

| Command | Action |
|---------|--------|
| `:!ls` | List directory |
| `:r !date` | Insert current date |
| `:%!sort` | Sort entire file |
| `:%!sort -u` | Sort and remove duplicates |
| `:%!uniq` | Remove duplicate adjacent lines |
| `:'<,'>!column -t` | Align columns in selection |
| `:%!jq .` | Format JSON |
| `:%!python -m json.tool` | Format JSON (alternative) |
| `:%!xmllint --format -` | Format XML |

## Help System

| Command | Action |
|---------|--------|
| `:help` | Open help |
| `:help {topic}` | Help on specific topic |
| `:help :command` | Help on command |
| `:help 'option'` | Help on option |
| `:help function()` | Help on function |
| `:helpgrep {pattern}` | Search help files |
| `Ctrl+]` | Follow help tag |
| `Ctrl+o` | Go back |
| `:q` | Close help window |

## Command-Line Editing

While in command-line mode:

| Key | Action |
|-----|--------|
| `Left/Right` | Move cursor |
| `Ctrl+b` | Move to beginning |
| `Ctrl+e` | Move to end |
| `Ctrl+w` | Delete word before cursor |
| `Ctrl+u` | Delete to beginning |
| `Ctrl+r {reg}` | Insert register contents |
| `Ctrl+r Ctrl+w` | Insert word under cursor |
| `Ctrl+r Ctrl+a` | Insert WORD under cursor |
| `Ctrl+r Ctrl+l` | Insert line under cursor |
| `Ctrl+r Ctrl+f` | Insert filename under cursor |
| `Up/Down` | Command history |
| `Ctrl+p/Ctrl+n` | Previous/next history |
| `Tab` | Command completion |
| `Ctrl+d` | List completions |

## Command History

| Command | Action |
|---------|--------|
| `:history` | Show command history |
| `:history /` | Show search history |
| `q:` | Open command history window |
| `q/` | Open search history window |
| `Ctrl+f` | Edit current command in window |

## Scripting and Automation

### Variables

| Command | Action |
|---------|--------|
| `:let var = value` | Set variable |
| `:echo var` | Print variable |
| `:echo &option` | Print option value |
| `:echo @register` | Print register content |
| `:unlet var` | Delete variable |

### Conditionals and Loops

```vim
:if condition
:  commands
:elseif condition
:  commands
:else
:  commands
:endif

:for item in list
:  commands
:endfor

:while condition
:  commands
:endwhile
```

### Common Functions

| Function | Usage |
|----------|-------|
| `expand('%')` | Current filename |
| `expand('%:p')` | Full path |
| `expand('%:h')` | Directory |
| `expand('%:t')` | Filename only |
| `expand('%:e')` | Extension |
| `line('.')` | Current line number |
| `col('.')` | Current column |
| `strftime('%Y-%m-%d')` | Format date |
| `system('command')` | Run system command |

## Useful Command Combinations

| Command | Action |
|---------|--------|
| `:windo diffthis` | Diff all windows |
| `:bufdo %s/old/new/g` | Replace in all buffers |
| `:tabdo %s/old/new/g` | Replace in all tabs |
| `:cdo s/old/new/g` | Replace in quickfix list |
| `:argdo %s/old/new/g \| w` | Replace in all args and save |
| `:%y+` | Yank entire file to clipboard |
| `:%d_` | Delete all without affecting registers |
| `:g/^/m0` | Reverse line order |

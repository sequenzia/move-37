# Vim Cheat Sheet - Visual Mode

<a href="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_visual_mode.jpeg" target="_blank">

<img src="https://storage.googleapis.com/sequenzia-public/assets/images/vim/vim_visual_mode.jpeg" width="600" alt="Cheat Sheet">

</a>

Visual mode allows you to select text visually before performing operations on it. Vim offers three visual selection modes.

## Entering Visual Mode

From Normal mode:

| Key | Action |
|-----|--------|
| `v` | Character-wise Visual mode |
| `V` | Line-wise Visual mode |
| `Ctrl+v` | Block-wise Visual mode (column selection) |
| `gv` | Reselect last visual selection |
| `gn` | Select next search match |
| `gN` | Select previous search match |

## Switching Between Visual Modes

While in any Visual mode:

| Key | Action |
|-----|--------|
| `v` | Switch to character-wise (or exit if already) |
| `V` | Switch to line-wise (or exit if already) |
| `Ctrl+v` | Switch to block-wise (or exit if already) |
| `o` | Move to other end of selection |
| `O` | Move to other corner (block mode) |

## Exiting Visual Mode

| Key | Action |
|-----|--------|
| `Esc` | Exit Visual mode |
| `Ctrl+c` | Exit Visual mode |
| `Ctrl+[` | Exit Visual mode |
| `v/V/Ctrl+v` | Exit if pressing same key used to enter |

## Expanding Selection

### Motion Commands

All Normal mode motions work in Visual mode to expand selection:

| Key | Action |
|-----|--------|
| `h/j/k/l` | Extend selection by character/line |
| `w` | Extend to start of next word |
| `e` | Extend to end of word |
| `b` | Extend to start of previous word |
| `W/E/B` | Same for WORD (whitespace-delimited) |
| `0` | Extend to start of line |
| `$` | Extend to end of line |
| `^` | Extend to first non-blank |
| `gg` | Extend to start of file |
| `G` | Extend to end of file |
| `{` | Extend to previous paragraph |
| `}` | Extend to next paragraph |
| `(` | Extend to previous sentence |
| `)` | Extend to next sentence |
| `%` | Extend to matching bracket |
| `f{char}` | Extend to next {char} |
| `t{char}` | Extend to before next {char} |
| `/{pattern}` | Extend to search match |

### Text Objects

Expand selection to text objects (extremely useful):

| Key | Action |
|-----|--------|
| `aw` | Select a word (includes surrounding space) |
| `iw` | Select inner word |
| `aW` | Select a WORD |
| `iW` | Select inner WORD |
| `as` | Select a sentence |
| `is` | Select inner sentence |
| `ap` | Select a paragraph |
| `ip` | Select inner paragraph |
| `a"` | Select quoted string (including quotes) |
| `i"` | Select inside quotes |
| `a'` | Select single-quoted string |
| `i'` | Select inside single quotes |
| `` a` `` | Select backtick-quoted string |
| `` i` `` | Select inside backticks |
| `a)` or `ab` | Select a block with () |
| `i)` or `ib` | Select inside () |
| `a]` | Select a block with [] |
| `i]` | Select inside [] |
| `a}` or `aB` | Select a block with {} |
| `i}` or `iB` | Select inside {} |
| `a>` | Select a block with <> |
| `i>` | Select inside <> |
| `at` | Select a tag block (HTML/XML) |
| `it` | Select inside tag |

### Quick Selection Shortcuts

| Key | Action |
|-----|--------|
| `vaw` | Select a word |
| `viw` | Select inner word |
| `vis` | Select inner sentence |
| `vip` | Select inner paragraph |
| `vi"` | Select inside double quotes |
| `vi(` | Select inside parentheses |
| `vi{` | Select inside braces |
| `vit` | Select inside HTML tag |
| `vat` | Select entire HTML tag |
| `V%` | Select to matching bracket (line-wise) |

## Operations on Selection

Once text is selected, apply operations:

### Delete, Change, Yank

| Key | Action |
|-----|--------|
| `d` | Delete selection |
| `x` | Delete selection (same as d) |
| `c` | Change selection (delete and enter Insert) |
| `s` | Substitute selection (same as c) |
| `y` | Yank (copy) selection |
| `Y` | Yank selection (line-wise in visual) |

### Case Modification

| Key | Action |
|-----|--------|
| `~` | Toggle case |
| `u` | Convert to lowercase |
| `U` | Convert to uppercase |
| `g~` | Toggle case (alternative) |
| `gu` | Convert to lowercase (alternative) |
| `gU` | Convert to uppercase (alternative) |

### Indentation

| Key | Action |
|-----|--------|
| `>` | Indent selection |
| `<` | Unindent selection |
| `=` | Auto-indent selection |
| `gq` | Format/rewrap text |
| `gw` | Format text, keep cursor position |

### Join and Format

| Key | Action |
|-----|--------|
| `J` | Join selected lines |
| `gJ` | Join lines without spaces |
| `gq` | Format lines (wrap to textwidth) |

### Registers

| Key | Action |
|-----|--------|
| `"{register}y` | Yank to specific register |
| `"+y` | Yank to system clipboard |
| `"*y` | Yank to primary selection |
| `"{register}d` | Delete to specific register |
| `"{register}c` | Change, saving to register |

### Filtering and External Commands

| Key | Action |
|-----|--------|
| `!` | Filter through external command |
| `:!sort` | Sort selected lines |
| `:!uniq` | Remove duplicate lines |
| `:!fmt` | Format with fmt command |

## Visual Block Mode (Ctrl+v) Special Operations

Block mode enables column editing:

### Selection

| Key | Action |
|-----|--------|
| `o` | Move to opposite corner (horizontal) |
| `O` | Move to opposite corner (vertical) |
| `$` | Extend to end of all lines in block |

### Block Insert and Append

| Key | Action |
|-----|--------|
| `I` | Insert at start of each line in block |
| `A` | Append at end of each line in block |
| `c` | Change each line in block |
| `C` | Change to end of line for each line |
| `r{char}` | Replace each character with {char} |

### Block Operations

| Key | Action |
|-----|--------|
| `d` | Delete block |
| `y` | Yank block |
| `>` | Shift block right |
| `<` | Shift block left |
| `~` | Toggle case of block |

### Inserting Text in Block Mode

1. `Ctrl+v` to enter block mode
2. Select column with `j`/`k`
3. `I` to insert at start OR `A` to append at end
4. Type your text
5. `Esc` to apply to all lines

Example: Adding `// ` comment prefix to multiple lines
1. `Ctrl+v` at start of first line
2. `jjj` to select lines
3. `I` to insert
4. Type `// `
5. `Esc` to apply

## Visual Line Mode (V) Tips

| Key | Action |
|-----|--------|
| `V` | Select current line |
| `Vj` | Select current and next line |
| `Vip` | Select paragraph (line-wise) |
| `V}` | Select to end of paragraph |
| `VG` | Select to end of file |
| `Vgg` | Select to start of file |

## Useful Command-Line Operations on Selection

After making a visual selection, press `:` to enter command mode with range:

| Command | Action |
|---------|--------|
| `:'<,'>s/old/new/g` | Substitute in selection |
| `:'<,'>!sort` | Sort selected lines |
| `:'<,'>!sort -u` | Sort and remove duplicates |
| `:'<,'>!column -t` | Align columns |
| `:'<,'>normal @a` | Run macro on each line |
| `:'<,'>normal A;` | Append ; to each line |
| `:'<,'>normal I#` | Prepend # to each line |
| `:'<,'>center` | Center lines |
| `:'<,'>left` | Left-align lines |
| `:'<,'>right` | Right-align lines |
| `:'<,'>w filename` | Write selection to file |
| `:'<,'>y a` | Yank to register a |

## Tips and Patterns

### Select and Search

| Pattern | Usage |
|---------|-------|
| `viwy` then `/<Ctrl+r>"` | Select word, search for it |
| `*` in normal mode | Faster way to search word |
| `gn` | Select next match |

### Common Workflows

**Comment multiple lines (block mode):**
1. `Ctrl+v` to start block mode
2. `jjj` to select lines
3. `I` to insert
4. Type `# ` or `// `
5. `Esc` to apply

**Uncomment multiple lines:**
1. `Ctrl+v` to start block mode
2. `jjj` to select lines
3. `l` (or `ll`) to widen selection
4. `d` to delete

**Wrap selection in quotes:**
1. Select text with `v`
2. `c"` to change and type quote
3. `Ctrl+r "` to paste original
4. Type closing `"`

**Duplicate selection:**
1. Select with `v` or `V`
2. `y` to yank
3. `p` to paste after, or `P` to paste before

**Move selection:**
1. Select with `V` (lines)
2. `d` to delete
3. Move cursor to destination
4. `p` to paste

### Visual Mode Marks

| Mark | Meaning |
|------|---------|
| `'<` | Start of visual selection |
| `'>` | End of visual selection |
| `` `< `` | Exact start position |
| `` `> `` | Exact end position |

Access these marks even after exiting Visual mode:

| Command | Action |
|---------|--------|
| `gv` | Reselect last visual selection |
| ``'<`` | Jump to start of last selection |
| ``'>`` | Jump to end of last selection |

## Visual Mode Options

| Setting | Effect |
|---------|--------|
| `:set virtualedit=block` | Allow cursor beyond line end in block mode |
| `:set selection=inclusive` | Include character under cursor |
| `:set selection=exclusive` | Exclude character under cursor |

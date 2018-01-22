[Commands](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Motions](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Text Objects](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Visual Block Mode](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Views](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Windows](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Tabs](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Searching](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Substitutions](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Buffers](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Mapping](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Interacting with the Shell](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Vimrc](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Mapping](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Buffers](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Leaders](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Buffers](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Mapping](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)
[Buffers](https://github.com/paulghaddad/dotfiles/wiki/Vim#motions)
[Mapping](https://github.com/paulghaddad/dotfiles/wiki/Vim#commands)

# Native Vim

## Commands
* Change command; change an entire line: `c and cc`
* Yank (copy) command; copy an entire line: `y and yy`
* Delete command; delete an entire line: `d and dd`
* Reformat (reindent, break long lines, etc): `=, ==`
* Repeat the last command: `.`
* Append: `A`
* Put: `p` 
* Replace: `r` 
* Add new line under the line you are currently on and enter insert mode: `o`
* Visually select: `v` 
* Indent, Dedent: `>>, <<`
* Change to EOL (equivalent to c$): `C`
* Substitute Line (equivalent to ^c): `S`
* Insert at BOL (equivalent to ^i ): `I`
* Append after current cursor position (this is a big one so I don’t need to use i and than space over): `a`
* Delete character and entere insert mode; this help in swapping text out and making it repeatable, so you can use the `.` command: `s`
* Correct typing in Insert mode::  `C-h` (backspace); `C-w` (delete backward one word); `C-u` (delete to beginning of line)
* Undo: `u` (the granularity of this command is dependent on exiting insert mode; an “undo chunk” consists of entering insert mode and then exiting)

## Motions
* Move forward to the (e)nd a word: `e`
* Vim: N - repeat last search in opposite direction
* Vim: C-u, C-d - move (u)p or (d)own
* Vim: dj - Delete down a line (current and one below)
* Vim: d/world - Delete up until the first search match for "world"
* Vim: de - Delete to the end of the current word
* Vim: d2e - Delete to the end of next word
* Vim: de) - Delete up until next closing parenthesis
* Vim: ;  -repeat last f, t, F, or T command
* Vim: , -repeat last f, t, F, or T command, but in opposite direction

## Text Objects
* "inner word"; "a word" (a word includes the space): `iw; aw`
* "inner paragraph", "a paragraph" ("a" includes the newline): `ip; ap`
* "inner parenthesis", "a parenthesis" (includes the parens): `i); a)` 
* "inner single quote", "a single quote" (includes the quotes): `i’, a’` 
* "inner double quote", "a double quote" (includes the quotes): `i”, a”`
* "inner tag", "a tag" (includes the open and closing tag): `it, at`  
* Operator for Swap case on a text object: `g~` 
* Operator to make text object lowercase: `gu` 
* Operator to make text object uppercase: `gU` 

## Visual Block Mode
* Enter visual block mode: `<C-v>`
* Visual block mode with `x`, `c`, `r`, `I` (insert text before the block) or `A` (insert text after the block)

## Views
* Move (H)igh, (M)iddle, or (L)ow within the viewport: `H, M, L`
* Center the current line within the window: `zz` 
* Bring the current line to the top of the window: `zt` 
* Bring the current line to the bottom of the window: `zb` 

## Windows
* Open a new window above the current window: `:new [filename]`
* Open a new window beside the current window: `:vnew [filename]`
* Edit the specified file in new window above the current window: `:split <filename>`
* Edit the specified file in new window beside the current window: `:vsplit <filename>` 
* Navigate to the window in the given direction (<C-w>j navigates down): `<C-w>h,j,k,l`
* Move the current window in the given direction (<C-w>J moves it down): `<C-w>H,J,K,L`
* Decrease/Increase the height of the current window by count: `[count]<C-w>- or +`
* Decrease/Increase the width of the current window by count: `[count]<C-w>< or >`
* Equalize the width and height of all windows: `<C-w> =`
* Split go to into horizontal split: `<C-w> <C-]>`

## Tabs
* Open a new tab: `:tabnew or :tabe`
* Edit the file with the provided name in a new tab: `:tabedit <filename>`
* Go to next tab (wraps around to beginning): `gt` 
* Go to previous tab (wraps around to end): `gT`
* Break the current window out to a new tab: `<C-w>T`
* Go directly to a  tab: `2gt; 3gt, etc.`
* Move tabs (will move the current tab after the first tab; use 0 to move it to the front): `:tabm 1` 

## Search
* Grep word under cursor: `K`
* Search file for word under cursor: `*`
* Cycle through search results: `n`

## Substitutions
* Substitution: `:%s/content/copy/g`
* Repeat a substitution command: `&`

## Buffers
* List buffers: `:ls`
* Switch to next buffer: `:bnext` or `:bn`
* Switch to previous buffer: `:bprev` or `:bp`
* Switch to first buffer in the buffer list: `:bfirst`:
* Switch to last buffer in the buffer list: `:blast`:
* Toggle between buffers: `<ctl> ^`
* Go to a buffer by number: `:buffer N`
* Go a buffer by fuzzy search: `:buffer {name}`
* Delete a buffer (only the in-memory representation; not the file): `:bdelete N1, N2` 

## Mapping
* Example: `:map ,t :w\|:!python3 test_file.py<cr>`

## Interacting with the Shell
* Suspend Vim:  `ctrl-z` (go back by typing `fg`)

## Vimrc
* Open vimrc: `<leader>vr`
* Reload vimrc: `<leader>so`

## Leaders
* Leader key: <space>
* Zoom a Vim pane: `<leader> -`
* Unzoom and equalize Vim panes: `<leader> =`
* Toggle off search highlighting: `<leader>nh`
* Switch between last two files: `<leader><leader>`

* Vim: jk or kj - rapidly exit insert mode

# Plugins

## [Exuberant Ctags](http://ctags.sourceforge.net/)
* Re-index: `<leader>ct`

## [Vim RSpec](https://github.com/thoughtbot/vim-rspec)
* Run all specs: `map <Leader>a`
* Run current spec file: `map <Leader>t`
* Run nearest spec: `map <Leader>s`
* Run last spec: `map <Leader>l`

## [CtlP](https://github.com/ctrlpvim/ctrlp.vim)
* Open the highlighted file in a new tab: `<C-t>` 
* Open the highlighted file in a new split: `<C-s>` 
* Open the highlighted file in a new vertical split: `<C-v>` 
* Cycle through previous CtrlP searches (<C-n> goes forward): `<C-p>, <C-n>` 

# Others
* [Vim Commentary](https://github.com/tpope/vim-commentary)
* [Vim Repeat](https://github.com/tpope/vim-repeat)
* [Vim Surround](https://github.com/tpope/vim-surround)











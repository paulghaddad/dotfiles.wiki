# Native Vim

## Windows
* Open a new window above the current window: `:new [filename]`
* Open a new window beside the current window: `:vnew [filename]`
* Edit the specified file in new window above the current window: `:split <filename>`
* Edit the specified file in new window beside the current window: `:vsplit <filename>` 
* Navigate to the window in the given direction (<C-w>j navigates down): `<C-w>h,j,k,l`
* Move the current window in the given direction (<C-w>J moves it down): `<C-w>H,J,K,L`
* Decrease/Increase the height of the current window by count: `[count]<C-w>- or +`
* Decrease/Increase the width of the current window by count: `[count]<C-w>< or >`

## Tabs
* Open a new tab: `:tabnew or :tabe`
* Edit the file with the provided name in a new tab: `:tabedit <filename>`
* Go to next tab (wraps around to beginning): `gt` 
* Go to previous tab (wraps around to end): `gT`
* Break the current window out to a new tab: `<C-w>T`
* Go directly to a  tab: `2gt; 3gt, etc.`
* Move tabs (will move the current tab after the first tab; use 0 to move it to the front): `:tabm 1` 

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
* Vim: =, == - reformat (reindent, break long lines, etc)
* Vim: e -move forward to the (e)nd a word
* Vim: ;  -repeat last f, t, F, or T command
* Vim: , -repeat last f, t, F, or T command, but in opposite direction
* Vim: H, M, L -move (H)igh, (M)iddle, or (L)ow within the viewport
* Vim: N - repeat last search in opposite direction
* Vim: d and dd - Delete command; delete an entire line
* Vim: C-u, C-d - move (u)p or (d)own
* Vim: c and cc - Change command; change an entire line
* Vim: y and yy - yank (copy) command; copy an entire line
* Vim: v - visually select
* Vim: >>, << - indent, dedent
* Vim: dj - Delete down a line (current and one below)
* Vim: d/world - Delete up until the first search match for "world"
* Vim: de - Delete to the end of the current word
* Vim: d2e - Delete to the end of next word
* Vim: de) - Delete up until next closing parenthesis
* Vim: iw; aw - "inner word", "a word" (a word includes the space)
* Vim: ip; ap - "inner paragraph", "a paragraph" ("a" includes the newline)
* Vim: i); a) - "inner parenthesis", "a parenthesis" (includes the parens)
* Vim: i’, a’ - "inner single quote", "a single quote" (includes the quotes)
* Vim: i”, a” - "inner double quote", "a double quote" (includes the quotes)
* Vim: it, at -  "inner tag", "a tag" (includes the open and closing tag)
* Vim: dot command
* Vim: A - append
* Vim: p (put operator)
* Vim: r (replace operator)
* Vim: o - Add new line under the line you are currently on and enter insert mode


* Vim: zz - Center the current line within the window
* Vim: zt - Bring the current line to the top of the window
* Vim: zb - Bring the current line to the bottom of the window
* Vim: Absolute line numbers: d25G (delete to line 25)
* Vim: <C-w> = - Equalize the width and height of all windows
* Vim: <C-w> <C-]> - Split go to into horizontal split

* Vim: <C-v> - Visual block mode with x, c, r, I (insert text before the block) or A (insert text after the block)
* Vim: <space> - Leader key
* Vim: <leader><leader> <c-^> - switch between last two files
* Vim Commentary: https://github.com/tpope/vim-commentary
* Vim Repeat: https://github.com/tpope/vim-repeat
* Vim Surround: https://github.com/tpope/vim-surround

* Vim: jk or kj - rapidly exit insert model
* Vim: <leader>nh - toggle off search highlighting
* Vim: <leader>vr - open vimrc
* Vim: <leader>so - reload vimrc

* Vim C - equivalent to c$ (Change to EOL)
* Vim S - equivalent to ^c (Substitute Line)
* Vim I - equivalent to ^i (Insert at BOL)
* Vim a - append after current cursor position (this is a big one so I don’t need to use i and than space over)
* Vim s - deletes character and enters insert mode; this help in swapping text out and making it repeatable, so you can use the . command
* Vim :%s/content/copy/g : Substitution
* Vim & - repeat a substitution command (:s/target/replacement)
* Vim: Place cursor under word to find and press *: searches file for that word; you can then press n to cycle through.
* Vim <leader> - :  Zoom a Vim pane
* Vim <leader> = : Unzoom and equalize Vim panes
* Vim: u - undo command; the granularity of this command is dependent on exiting insert mode; an “undo chunk” consists of entering insert mode and then exiting.
* Vim: g~ Operator for Swap case on a text object
* Vim: gu: Operator to make text object lowercase
* Vim: gU: Operator to make text object uppercase
* Vim: Suspend vim with ctrl-z; go back by typing fg
* Vim: Mapping: :map ,t :w\|:!ruby test_spec.rb<cr>
* Vim: K to grep word under cursor
* Vim: Use ag instead of grep in Vim
* Vim/Unix: Correct typing in Insert mode: C-h (backspace); C-w (delete backward one word); C-u (delete to beginning of line)
* Vim:  Execute one command, return to Insert mode: CTRL-O (useful with zz)

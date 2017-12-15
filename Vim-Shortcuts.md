[x] Vim: =, == - reformat (reindent, break long lines, etc)
[x] Vim: e -move forward to the (e)nd a word
[x] Vim: ;  -repeat last f, t, F, or T command
[x] Vim: , -repeat last f, t, F, or T command, but in opposite direction
[x] Vim: H, M, L -move (H)igh, (M)iddle, or (L)ow within the viewport
[x] Vim: N - repeat last search in opposite direction
[x] Vim: d and dd - Delete command; delete an entire line
[x] Vim: C-u, C-d - move (u)p or (d)own
[x] Vim: c and cc - Change command; change an entire line
[x] Vim: y and yy - yank (copy) command; copy an entire line
[x] Vim: v - visually select
[x] Vim: >>, << - indent, dedent
[x] Vim: dj - Delete down a line (current and one below)
[x] Vim: d/world - Delete up until the first search match for "world"
[x] Vim: de - Delete to the end of the current word
[x] Vim: d2e - Delete to the end of next word
[x] Vim: de) - Delete up until next closing parenthesis
[x] Vim: iw; aw - "inner word", "a word" (a word includes the space)
[x] Vim: ip; ap - "inner paragraph", "a paragraph" ("a" includes the newline)
[x] Vim: i); a) - "inner parenthesis", "a parenthesis" (includes the parens)
[x] Vim: i’, a’ - "inner single quote", "a single quote" (includes the quotes)
[x] Vim: i”, a” - "inner double quote", "a double quote" (includes the quotes)
[x] Vim: it, at -  "inner tag", "a tag" (includes the open and closing tag)
[x] Vim: dot command
[x] Vim: A - append
[x] Vim: p (put operator)
[x] Vim: r (replace operator)
[x] Vim: o - Add new line under the line you are currently on and enter insert mode
[x] Vim: :new [filename] - Open a new window above the current window
[x] Vim: :vnew [filename] - Open a new window beside the current window
[x] Vim: :split <filename> - Edit the specified file in new window above the current window
[x] Vim: :vsplit <filename> - Edit the specified file in new window beside the current window
[x] Vim: <C-w>h,j,k,l - Navigate to the window in the given direction (<C-w>j navigates down)
[x] Vim: <C-w>H,J,K,L - Move the current window in the given direction (<C-w>J moves it down)
[x] Vim: [count]<C-w>- or + - Decrease/Increase the height of the current window by count
[x] Vim: [count]<C-w>< or > - Decrease/Increase the width of the current window by count
[x] Vim: :tabnew or :tabe -  Open a new tab
[x] Vim: :tabedit <filename> - Edit the file with the provided name in a new tab
[x] Vim: gt - Go to next tab (wraps around to beginning)
[x] Vim: gT - Go to previous tab (wraps around to end)
[x] Vim: zz - Center the current line within the window
[x] Vim: zt - Bring the current line to the top of the window
[x] Vim: zb - Bring the current line to the bottom of the window
[x] Vim: Absolute line numbers: d25G (delete to line 25)
[x] Vim: <C-w> = - Equalize the width and height of all windows
[x] Vim: <C-w> <C-]> - Split go to into horizontal split
[x] Vim: <C-w>T - Break the current window out to a new tab
[x] Vim: <C-v> - Visual block mode with x, c, r, I (insert text before the block) or A (insert text after the block)
[x] Vim: <space> - Leader key
[x] Vim: <leader><leader> <c-^> - switch between last two files
[x] Vim Fuzzy Finder: <C-t> Open the highlighted file in a new tab
[x] Vim Fuzzy Finder: <C-s> Open the highlighted file in a new split
[x] Vim Fuzzy Finder: <C-v> Open the highlighted file in a new vertical split
[x] Vim Fuzzy Finder: <C-p>, <C-n> -  Cycle through previous CtrlP searches (<C-n> goes forward)
[x] Vim Commentary: https://github.com/tpope/vim-commentary
[x] Vim Repeat: https://github.com/tpope/vim-repeat
[x] Vim Surround: https://github.com/tpope/vim-surround
[x] Vim Spec: map <Leader>s :call RunNearestSpec()<CR>
[x] Vim: jk or kj - rapidly exit insert model
[x] Vim: <leader>nh - toggle off search highlighting
[x] Vim: <leader>vr - open vimrc
[x] Vim: <leader>so - reload vimrc
[x] Vim Spec: map <Leader>a :call RunAllSpecs()<CR>d
[x] Vim Spec: map <Leader>t :call RunCurrentSpecFile()<CR>
[x] Vim Spec: map <Leader>l :call RunLastSpec()<CR>
[x] Vim C - equivalent to c$ (Change to EOL)
[x] Vim S - equivalent to ^c (Substitute Line)
[x] Vim I - equivalent to ^i (Insert at BOL)
[x] Vim a - append after current cursor position (this is a big one so I don’t need to use i and than space over)
[x] Vim s - deletes character and enters insert mode; this help in swapping text out and making it repeatable, so you can use the . command
[x] Vim :%s/content/copy/g : Substitution
[x] Vim & - repeat a substitution command (:s/target/replacement)
[x] Vim: Place cursor under word to find and press *: searches file for that word; you can then press n to cycle through.
[x] Vim <leader> - :  Zoom a Vim pane
[x] Vim <leader> = : Unzoom and equalize Vim panes
[x] Vim: u - undo command; the granularity of this command is dependent on exiting insert mode; an “undo chunk” consists of entering insert mode and then exiting.
[x] Vim: g~ Operator for Swap case on a text object
[x] Vim: gu: Operator to make text object lowercase
[x] Vim: gU: Operator to make text object uppercase
[x] Vim: Suspend vim with ctrl-z; go back by typing fg
[x] Vim: Mapping: :map ,t :w\|:!ruby test_spec.rb<cr>
[x] Vim: K to grep word under cursor
[x] Vim: Use ag instead of grep in Vim
[x] Vim/Unix: Correct typing in Insert mode: C-h (backspace); C-w (delete backward one word); C-u (delete to beginning of line)
[x] Vim:  Execute one command, return to Insert mode: CTRL-O (useful with zz)

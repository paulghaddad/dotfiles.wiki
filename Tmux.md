# Tmux Objects

* Client - Contains one or more sessions. Recommend only having a single client.
* Session - A named collection of one or more windows.
* Window - A single screen within tmux, similar to tabs in terminal applications. At any given time, a client will be attached to a single window.
* Pane - A portion of a window running a single process, e.g. Vim, zsh, man, etc. Panes can be oriented either vertically or horizontally and resized as needed.

# Sessions

* Create session: `tmux new-session -s home`
* Switch sessions: `tmux switch-client -t home`
* Kill session: `tmux kill-session -t session_name`
* Toggle to last session: `<prefix> L`

# Interacting with Tmux

* Normally, you just use the tmux executable: `tmux`.
* If you're in the context of another process, ie Vim, you won't be able to use the normal bind-key to execute Tmux commands. But if you add a colon, you can: `<prefix>:`.

# Commands

* Swap panes: `<prefix> {`
* Switch sessions using Choose Tree: `<prefix> <ctr> - t`
* Open new window: `<ctr> c`
* Rename window: `<prefix> ,`
* Zoom into/out of pane: `<prefix> z`
* Break pane out into new window: `<prefix> d`
* Select text in copy mode: v to start selection
* Yank text in copy mode: y to copy the highlighted/selected text

# Resources

* Scrollback / Copy Mode: http://robots.thoughtbot.com/tmux-copy-paste-on-os-x-a-better-future
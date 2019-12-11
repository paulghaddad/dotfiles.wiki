# Basics

* List all commands: `tmux list-commands`
* List all current key bindings: `tmux list-keys`
* Overlap current key bindings: `<prefix> ?`

# Tmux Objects

* Client - Contains one or more sessions. Recommend only having a single client.
* Session - A named collection of one or more windows.
* Window - A single screen within tmux, similar to tabs in terminal applications. At any given time, a client will be attached to a single window.
* Pane - A portion of a window running a single process, e.g. Vim, zsh, man, etc. Panes can be oriented either vertically or horizontally and resized as needed.

# Interacting with Tmux

* Normally, you just use the tmux executable: `tmux`.
* If you're in the context of another process, ie Vim, you won't be able to use the normal bind-key to execute Tmux commands. But if you add a colon, you can: `<prefix>:`.

# Commands for sessions

* Create session: `tmux new-session -s home`
* Switch sessions: `tmux switch-client -t home`
* Kill session: `tmux kill-session -t session_name`
* Break out of a session: `<prefix> d`
* Switch sessions using Choose Tree: `<prefix> <ctr> t`
* **Switch between two sessions**: `prefix L`
* Use the `tat` command (which is a shell program) to create a new session automatically based on the name of the directory.

# Commands for panes

* Split pane horizontally: `<prefix> -`
* Split pane vertically: `<prefix> \`
* Resize panes in small increments: `<Shift> arrow`
* Resize panes in big increments: `<Ctl> arrow`
* **Swap panes**: `<prefix> {`
* Zoom into/out of pane: `<prefix> z`

# Commands for windows

* Navigate to a specific window: `<prefix> <window-number>`
* Navigate to the last window: `<ctl> l`
* Open new window: `<ctr> c`
* Rename window: `<prefix> ,`
* Break pane out into new window: `<prefix> d`

# Commands for scrollback
* Start copy model: `<prefix [`
  * You can then move around using Vim key bindings, like paging up or searching.
* Select text in copy mode: v to start selection
* Yank text in copy mode: y to copy the highlighted/selected text

# Resources

* Scrollback / Copy Mode: http://robots.thoughtbot.com/tmux-copy-paste-on-os-x-a-better-future
* Cheatsheet: https://gist.github.com/MohamedAlaa/2961058
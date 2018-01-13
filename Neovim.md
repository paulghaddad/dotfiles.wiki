# Topics

* [Packages](https://github.com/paulghaddad/dotfiles/wiki/Neovim#packages)
* [minpac](https://github.com/paulghaddad/dotfiles/wiki/Neovim#minpac)
* [Meet Neovim](https://github.com/paulghaddad/dotfiles/wiki/Neovim#meet-neovim)
* [:CheckHealth](https://github.com/paulghaddad/dotfiles/wiki/Neovim#checkhealth)
* [New Little Neovim Features](https://github.com/paulghaddad/dotfiles/wiki/Neovim#neat-little-neovim-features)
* [Neovim Terminal Emulator](https://github.com/paulghaddad/dotfiles/wiki/Neovim#neovim-terminal-emulator)
* [Creating mappings for terminal](https://github.com/paulghaddad/dotfiles/wiki/Neovim#creating-mappings-for-terminal)
* [Pasting into a terminal buffer](https://github.com/paulghaddad/dotfiles/wiki/Neovim#pasting-into-a-terminal-buffer)
* [Sending commands to a terminal buffer](https://github.com/paulghaddad/dotfiles/wiki/Neovim#sending-commands-to-a-terminal-buffer)
* [Neovim-remote as preferred editor](https://github.com/paulghaddad/dotfiles/wiki/Neovim#neovim-remote-as-preferred-editor)


***

## Packages

For the sake if this demo, I'm starting out with a fresh installation of Vim 8 and no plugins.

If we inspect the `runtimepath` we'll see that it includes the default directories for configuring Vim, but it does not reference any plugins.

```
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after
```

We'll start by creating a directory where we can put our plugins:

```
mkdir -p ~/.vim/pack/bundle/start
```

We have to create the `pack` and `start` directories, because they have special significance for Vim's packages feature. The other directory can be named any way you like. Here, we'll use `bundle` as the name of our package.

Now let's switch to the `start` directory: `cd ~/.vim/pack/bundle/start`

If we place a subdirectory here containing the source code for a Vim plugin, then Vim will automatically add that directory to our runtimepath. Let's grab a couple of plugins from tpope.

```
git clone git@github.com:tpope/vim-surround.git
git clone git@github.com:tpope/vim-unimpaired.git
```

Let's launch Vim and inspect our runtimepath:

```
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after,~/dotfiles/vim/pack/bundle/start/vim-surround,~/dotfiles/vim/pack/bundle/start/vim-unimpaired
```

now it references the paths of the two plugins that we just installed.

We can toggle line numbering using the `con` mapping (which is supplied by unimpaired). And we can quickly swap between different types of parentheses using the mappings supplied by the surround plugin.

We can now use the features from these plugins, but there's one thing missing: documentation. If we try to look up the help pages:

```
:help unimpaired
:help surround
```

we get nothing.

That's because we haven't generated the helptags for these plugins. Here's what our `bundle` directory looks like at present:

```
:!tree
.
├── vim-surround
│   ├── README.markdown
│   ├── doc
│   │   ├── surround.txt
│   └── plugin
│       └── surround.vim
└── vim-unimpaired
    ├── README.markdown
    ├── doc
    │   └── unimpaired.txt
    └── plugin
        └── unimpaired.vim

6 directories, 8 files
```

We can fix this by running the command: `:helptags ALL`

Our plugins now contain tags files in their doc directories:

```
:!tree
.
├── vim-surround
│   ├── README.markdown
│   ├── doc
│   │   ├── surround.txt
│   │   └── tags
│   └── plugin
│       └── surround.vim
└── vim-unimpaired
    ├── README.markdown
    ├── doc
    │   ├── tags
    │   └── unimpaired.txt
    └── plugin
        └── unimpaired.vim

6 directories, 8 files
```

And we can look up the documentation for the plugins:

```
:help unimpaired
:help surround
```

### Installing optional plugins

Our `bundle` package currently contains a `start` subdirectory. Any plugins that we install here will be loaded when Vim starts up. We can add another subdirectory called `opt`, for optional plugins.

```
mkdir -p ~/.vim/pack/bundle/opt
```

This is handy if you have plugins that you use only occasionally.

Let's try installing another one of tpope's plugins: scriptease. This plugin adds features that are useful when working with Vimscript, which you may not need to use every day.

```
cd ../opt
git clone git@github.com:tpope/vim-scriptease.git
```

Let's restart Vim and inspect our runtimepath:

```
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after,~/dotfiles/vim/pack/bundle/start/vim-surround,~/dotfiles/vim/pack/bundle/start/vim-unimpaired
```

It includes the plugins from our `start` subdirectory, but not `scriptease`. And if we try using any of the features from that plugin, we'll find them unavailable:

```
:Scriptnames
E492: Not an editor command: Scriptnames
```

We can activate this optional plugin using the :packadd command: `:packadd vim-scriptease`

Now `scriptease` appears in our runtimepath:

```
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after,~/dotfiles/vim/pack/bundle/start/vim-surround,~/dotfiles/vim/pack/bundle/opt/vim-scriptease,~/dotfiles/vim/pack/bundle/start/vim-unimpaired
```

And its features are available to us: `:Scriptnames`

### Migrating from pathogen to packages

Before version 8 came out, Vim's built-in support for installing `plugins` was lousy. Tim Pope created the `pathogen` plugin to ease the pain of installing plugins. The packages feature in Vim 8 basically implements the same features as `pathogen`, with the addition of support for optional plugins. If you're currently using `pathogen`, I would recommend upgrading to Vim 8 and uninstalling pathogen.

If you're currently using a package manager such as `vim-plug` or `Vundle`, check out the next video on `minpac` for a modern alternative.


***


## Minpac

### Installing minpac

For the sake if this demo, we'll start out with a fresh installation of Vim 8 and no plugins.

We'll start by creating a new package for minpac, naming it after the plugin itself:

```
mkdir -p ~/.vim/pack/minpac/opt
```

The `minpac` plugin should be installed as an optional plugin, so we'll change to the `opt` subdirectory and clone it there:

```
cd ~/.vim/pack/minpac/opt
git clone https://github.com/k-takata/minpac.git
```

Let's open up our `vimrc` file... and we'll add two lines:

```
packadd minpac
call minpac#init()
```

to load the plugin then initialize it.

Now let's reload our `vimrc` file and inspect our runtimepath:

```
:source ~/.vimrc
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after,~/dotfiles/vim/pack/minpac/opt/minpac
```

Minpac is now installed.

### Adding plugins

We can add plugins by calling the `minpac#add()` function. This takes as an argument a string representing the author's github username and the name of the plugin itself. Let's add the `surround`, `unimpaired`, and `scriptease` plugins:

```
call minpac#add('tpope/vim-surround')
call minpac#add('tpope/vim-unimpaired')
call minpac#add('tpope/vim-scriptease')
```

This function takes an optional second argument, which can be a dictionary of config options. By default, `minpac` installs plugins to the `start` directory, but we could override this by specifying `'type': 'opt'`. We'll use this method to register the `scriptease` plugin:

```
call minpac#add('tpope/vim-scriptease', {'type':'opt'})
```

And while we're at it let's register `minpac` as well, so that our package manager can update itself: `call minpac#add('k-takata/minpac', {'type':'opt'})`

We can install these plugins by reloading our `vimrc` then calling the `minpac#update()` function:

```
:source ~/.vimrc
:call minpac#update()
```

For each plugin that's been registered, `minpac` will either install it fresh, or fetch the latest version from github. As each plugin is processed `minpac` logs a message. In this case the messages went by too quickly to see, but we can view the logs by running the `:messages` command:

```
:messages
Installing vim-scriptease
Installing vim-surround
Installing vim-unimpaired
Finished
```

Now let's look inside our `minpac` package:

```
:!tree ~/.vim/pack/minpac
/Users/drew/.vim/pack/minpac/
├── opt
│   └── minpac
│       ├── README.md
│       ├── autoload
│       │   └── minpac
│       │       ├── LICENSE-async-vim.txt
│       │       ├── impl.vim
│       │       └── job.vim
│       ├── doc
│       │   └── minpac.txt
│       ├── plugin
│       │   └── minpac.vim
│       └── tools
│           └── pull-async-vim.sh
└── start
    ├── vim-surround
    │   ├── README.markdown
    │   ├── doc
    │   │   ├── surround.txt
    │   │   └── tags
    │   └── plugin
    │       └── surround.vim
    └── vim-unimpaired
        ├── README.markdown
        ├── doc
        │   ├── tags
        │   └── unimpaired.txt
        └── plugin
            └── unimpaired.vim

14 directories, 15 files
```

The plugins have been added to our package, but we can't use them yet. To make Vim load these plugins, we'll have to restart.

Now if we inspect our runtimepath:

```
:set rtp?
runtimepath=~/.vim,/usr/local/share/vim/vimfiles,/usr/local/share/vim/vim80,/usr/local/share/vim/vimfiles/after,~/.vim/after,~/dotfiles/vim/pack/bundle/start/vim-surround,~/dotfiles/vim/pack/bundle/start/vim-unimpaired
```

it includes the plugins that we installed to the `start` directory, as well as `minpac` itself.

We can toggle line numbering using the `con` mapping (which is supplied by unimpaired). And we can quickly swap between different types of parentheses using the mappings supplied by the surround plugin.

We can also consult the documentation for our newly installed plugins: `:help surround`

because `minpac` automatically generates helptags each time it updates a plugin.

### Removing plugins

`minpac` also makes it easy to uninstall plugins using the `minpac#clean()` function. Let's remove the `scriptease` plugin. Then we'll save and reload our vimrc and call the `clean()` function:

```
:source %
:call minpac#clean()
/Users/demo/.vim/pack/minpac/opt/vim-scriptease
Removing the above directory. [y/N]?
```

We get a prompt asking if we're sure we want to remove the directory. I'll answer `y` for yes. And that's all there is to it.

### Convenience commands

As the name suggests, `minpac` is a minimal package manager. It doesn't [define any commands](https://github.com/k-takata/minpac#usage) it only defines functions, which we can execute via the `:call` command. We can create our own commands for ease of use. We'll create shorthand commands for the update and clean tasks.

```
" minpac commands:
command! PackUpdate call minpac#update()
command! PackClean call minpac#clean()
```

If I save my vimrc and reload it, I can now test these commands:

```
:w
:source %
:PackUpdate
All plugins are up to date
:PackClean
Already clean
```

### Migrating from other plugin managers

Plugin managers such as `Vundle` and `vim-plug` pre-date the native packages feature that came out with version 8 of Vim. These plugins had to invent their own solutions for managing the runtimepath, whereas minpac simply builds on top of the packages feature and gets the runtimepath management for free.

Minpac can install and update plugins in parallel. This is made possible by Vim's job control feature, which is also new in version 8.

```
:help channel
```

By building on top of native functionality, `minpac` is able to provide the basic features of a package manager with a very minimal codebase.

## Meet Neovim

### Installing NeoVim

The NeoVim wiki page has installation instructions for various unix platforms, as well as showing how to build from source.

I'm running mac os ten, so I'll follow the advice on how to install neovim using homebrew.

```
brew install neovim/neovim/neovim
```

This command fetches the latest stable release, which is currently 0.1.7. If you want to get all of the latest features and fixes, you might prefer to follow HEAD. The NeoVim wiki documents any breaking changes that you may need to be aware of. I usually run the latest release and rarely have any problems, but for this video we'll stick with the stable release.

Once NeoVim is installed, we can launch it with the `nvim` command.

### Migrating from Vim

NeoVim works fine but it doesn't load any of our vim configuration files. At a glance, you can see that vim is using my chosen colorscheme: solarized8, whereas nvim is using a default colorscheme. Let's set things up so that NeoVim uses our existing Vim configuration.

Vim looks in the user's home directory for a `.vim` directory which may contain runtime files. And the `.vimrc` file is also typically kept in the user's home directory. NeoVim doesn't follow the same conventions here as Vim. Instead, it conforms to the XDG Base Directory Specification.

```
:help base-directories
```

That means we should keep all of our NeoVim configuration in a `.config/nvim` directory. And instead of looking for a `.vimrc` file in our home directory, NeoVim looks within its config directory for a file called `init.vim`.

We can make Vim and NeoVim use the same configuration files by setting up a minimal `init.vim` file.

We'll create the `~/.config/nvim` directory. Then we'll create an `init.vim` file inside the new directory.

```
mkdir -p ~/.config/nvim
nvim ~/.config/nvim/init.vim
```

Here, we're going to add the `~/.vim` directory to NeoVim's runtimepath, and the `after` subdirectory too. We'll also add the `~/.vim` directory as a `packpath`, so that any plugins loaded by the packages feature are also available to NeoVim. And finally, we'll source our `.vimrc` file.

```
set runtimepath+=~/.vim,~/.vim/after
set packpath+=~/.vim
source ~/.vimrc
```

Now when we launch `nvim`, we can see right away that it's loaded the solarized8_light colorscheme. Both Vim and NeoVim are now loading the same `vimrc` and the same set of runtimefiles.

### Plugins generally work fine

NeoVim can run most Vim plugins just fine. For example, I've got the surround.vim plugin installed. The mappings work just the same in NeoVim as they do in Vim. As a general rule, if a plugin has been around since before version 8 of Vim came out, then you can be confident that it will work fine in NeoVim.

The one area where you have to be cautious is with any plugin that uses job control to perform work asynchronously. NeoVim came out with this feature first, way back in 2014. Vim released a similar feature with version 8, but the job control APIs are different. Some plugins offer async functionality whether you run them in Vim 8 or in NeoVim, but some plugins may only work in one or the other. Since the job control functionality is relatively new, this problem doesn't affect that many plugins, but it is something to watch out for. This problem doesn't affect that many plugins since the job control functionality is relatively new, but it is something to watch out for.

NeoVim can run any plugin written in Vimscript. But it also supports remote plugins, which can be written in any language. These run in a separate process, using remote procedure calls (RPC) to communicate with the neovim process. Remote plugins are a game changer for plugin authors.

On the wiki, there's a [list of plugins](https://github.com/neovim/neovim/wiki/Related-projects#plugins) that exploit NeoVim's features, such as remote plugins and the built in terminal. I expect to see this list growing over time.

The unite.vim plugin by Shougo makes an interesting case study. This is a popular plugin, but it's always been plagued by poor performance. It's implemented in Vimscript, which is very slow for the kind of work that unite does. The author has given up on trying to fix these performance issues, and started a new plugin called Denite. All of the heavy-lifting is now performed in a separate Python process. Denite does not yet support all of the features of unite.vim, but it performs much more snappily. If you want to extend the functionality of Denite, you can do so by writing your own plugin in Python. It's a good showcase for NeoVim's remote plugins.

## CheckHealth

Let's run the `:CheckHealth` command to see what happens.

```
:CheckHealth
## Configuration
  - INFO: found sensible.vim plugin:
  - ERROR: sensible.vim plugin is not needed; Nvim has the same defaults
  built-in. Also, sensible.vim sets 'ttimeoutlen' to a sub-optimal value.
    - SUGGESTIONS:
      - Remove sensible.vim plugin, or wrap it in a `if !has('nvim')` check.
```

Straight away it uncovers a problem: it advises us that sensible.vim is not needed. This plugin by Tim Pope aims to specify a universal set of default values for Vim users. Neovim has adopted these values and made them defaults out of the box, so there's no need to use this plugin.

Let's modify our `vimrc` file, making it skip the `sensible` plugin when running `nvim`:

```
if has('nvim')
  let g:loaded_sensible=0
endif
```

This lets us continue to use the sensible plugin when we're running Vim.

Let's restart Neovim and run `:CheckHealth` again.

The warning about sensible.vim has gone away.

### Providers

Neovim uses `providers` to implement some features whose behaviour may depend on the system and environment. Currently Neovim ships with providers for clipboard support, python integration, and ruby integration.

The `:CheckHealth` command runs diagnostics for each provider. My local nvim installation gives you an idea of how things look when all of the providers are correctly configured. For the sake of comparison, I've set up an Ubuntu machine with a fresh installation of Neovim.

Let's run `:CheckHealth` here...

It looks like we've got a few things to set up.

### Clipboard providers

First up, lets compare the clipboard providers. In OS ten, we get the message:

```
## Clipboard
  - SUCCESS: Clipboard tool found: pbcopy
```

Whereas on Ubuntu we get the message:

No clipboard tool found.

```
## Clipboard
  - WARNING: No clipboard tool found. Clipboard registers will not work.
    - SUGGESTIONS:
      - See ":help clipboard".
```

The message points us towards the appropriate help page, which gives us more information.

Clipboard access is implicitly enabled if any of the following clipboard tools are found in your `$PATH`.

Since we're running Ubuntu headless, there's no system clipboard to interact with. If we were running Ubuntu with a graphical user interface, then we might have access to the `xclip` provider, or possibly the `xsel` provider. When a suitable provider is available, NeoVim gets clipboard support without any further configuration.

### Python integration
If you want to use plugins that are implemented using python, then you'll need to install the appropriate provider. Providers are available for both python2 and python3. `:CheckHealth` points us towards the appropriate help page, where detailed instructions are provided.

```
:help provider-python
```

We need to install the python-client, which is available as a Python package called `neovim`. We'll go ahead and install it for both python2 and python3.

```
$ sudo pip2 install --upgrade neovim
$ sudo pip3 install --upgrade neovim
```

Now when we run the `:CheckHealth` command, we get the 'Success' message for each of our python providers.

### Ruby integration

Ruby integration is also handled by a provider. The ruby-client is available as a gem called `neovim`:

```
$ sudo gem install neovim
```

So let's install the gem...

And now Neovim has ruby integration.

Once again, this step is only necessary if you want to use plugins that are implemented using Ruby. The `neovim` ruby gem supports legacy plugins written using Vim's ruby support, as well as the new remote plugins that use RPC to communicate with Neovim.

### Comparison with Vim

Providers make it possible to dynamically enable functionality in Neovim when the necessary tools are available in the environment. Contrast this with the approach that Vim takes: where optional functionality can be enabled or disabled at compile time.

The version of Vim that Apple ships with OS ten was compiled without clipboard support. So if you want Vim with clipboard support on OS ten, you have to either recompile it or reinstall it.

```
$ /usr/bin/vim --version
-clipboard
-xterm_clipboard
-python
+python3
-ruby
```

The approach that Neovim takes is more flexible and more convenient for users.

## Neat little Neovim features

Vim's substitute command is not interactive.

When we use the `:substitute` command, we first type out the pattern, then the replacement text, but it's only when we press the enter key that any changes are made to our document.

```
:s/not/not really
```

Vim's substitute command is not really interactive.

It's not really interactive.

In NeoVim, we can set the `inccommand` option so that we get interactive feedback as we compose our substitute command. Let's try this out.

We'll set the `inccommand` to `nosplit`:

```
:set inccommand=nosplit
```

Now let's use the substitute command to change this text:

```
:s/not really/totally
```

Notice that as I type the search pattern, the first match gets highlighted. And when I type the replacement field, the document is modified live.

If I press the `escape` key, the substitute command is aborted and the document instantly reverts to how it looked before. Or if I press the `enter` key, the substitute command is executed and the changes persist.

### Changing flags and patterns

Let's look at a slightly more complex example. Suppose that we want to modify this text so that the word 'branch' is changed to 'stick':

A pattern is one or more branches, separated by "|". It matches anything that matches one of the branches. Example: "foo|beep" matches "foo" and matches "beep". If more than one branch matches, the first one is used.

We'll type out a basic version of the substitute command:

```
:s/branch/stick
```

Without even executing the command, we can see that it will modify the first occurrence, but it will leave the other matches unchanged. Let's add the `g` flag:

```
:s/branch/stick/g
```

Now our command will change all occurrences on this line.

But there's a wrinkle with this example: some of the matches are plural, some are not. The plural of 'sticks' should not have an `e` before the `s`.

Let's back up and modify our pattern so that it optionally matches the `e` character:

```
:s/branche\?/stick/g
```

Now our substitute command correctly handles the plural and singular cases, so we'll press enter to finalise the changes.

### Previewing changes in a split window

Here's a document that spans multiple lines. Let's change every occurrence of the word `pattern` to `shape`.

```
:%s/pattern/shape/g
```

The live feedback works just as you'd expect in this case too. But note that there are some matches that we can't see because they are off-screen.

I'll just undo that last change...

Now let's change the `inccommand` setting to `split`:

```
:set inccommand=split
```

We'll type out the same substitute command as before. This time, a temporary split window appears, showing the first few lines that match the pattern. This lets us preview changes that would happen to parts of the document that are not currently visible.

Suppose that we want to yank the text inside these quotes:

```
call minpac#add('tpope/vim-surround')
```

We can do so by pressing `yi'` "wye-eye-single-quote". And if we inspect the yank register:

```
:reg 0
```

We can check that it worked.

Vim doesn't give much in the way of feedback when we perform a yank operation like this. The document doesn't change. The cursor ends up on the first character of the text that was yanked, so if it wasn't already there before you did the operation then that movement gives you a clue that your keypresses actually did something. But that's not a lot to go on!

The highlightedyank plugin changes this behaviour by briefly applying a highlight to the region of text that was yanked.

Let's quickly install it:

```
call minpac#add('machakann/vim-highlightedyank')

:w
:source %
:call minpac#update()

```

...and restart NeoVim.

This time when we use the `yi'` "wye-eye-single-quote" command on the same example, the range of text is briefly highlighted.

I find this especially useful if I'm using the yank command with a text object. Observe the difference when I use `yi)` "wye-eye-paren" Or `ya)` "wye-ay-paren".

Since installing this plugin I've been surprised by how much I've come to like it. I find it reassuring to see the highlight when I yank text.

You can use the highlightedyank plugin in both Vim and NeoVim. To make it work in Vim, you have to remap the `y` command. In NeoVim this is not necessary. That's because NeoVim provides an autocommand called `TextYankPost`.

```
:h TextYankPost
```

The highlightedyank plugin uses this hook to trigger the highlight.

## Neovim Terminal Emulator

In NeoVim, we can launch a terminal emulator by running the `:terminal` command. Now we're running a shell inside of our text editor. We can run commands in the shell as usual.

```
> pwd
> ls
> cat abstract.md
> exit
```

When we exit the shell, the terminal emulator closes and NeoVim switches us back to a regular buffer.

Let's fire up another terminal emulator:

```
:terminal
```

Notice that at the bottom of the screen it shows that we're in `TERMINAL` mode. As long as we're in this mode, all keys and chords that we press are sent to the terminal emulator. There's one single exception: if we press control-backslash then control-N, we'll switch back to Normal mode.

### Interacting with a Terminal buffer in Normal mode

In Normal mode, we can move the cursor using all the usual motions. (demo h, j, k, l, w, b) We can scroll the terminal buffer up and down a line at a time using control-e and control-y. We can switch to Visual mode and make a selection. And we can use the `y` command to copy text into a register.

```
:reg "
```

But if we attempt to use any commands that would modify the text in the buffer, NeoVim shows us an error message:

E21: Cannot make changes, 'modifiable' is off

In effect, all of the text in a terminal buffer is readonly, apart from the current command line which may be edited while in Terminal mode.

### Switching between Normal and Terminal modes

Any time we want to switch back into Terminal mode, we can do so by pressing the i key. In a regular text buffer, we can use shift-A to insert at the end of a line, or shift-I to insert at the start of a line. Using these keys in a terminal buffer will switch to Terminal mode, but the cursor always resumes from where we left off.

When I first started to use NeoVim's terminal emulator, I found myself trying to use the escape key to exit Terminal mode. That doesn't work! When we use the escape key in Terminal mode, NeoVim forwards it to the shell. Remember: in Terminal mode, NeoVim forwards all keys to the underlying program, the only exception being: control-backslash-control-N, which is how we get back to Normal mode. In another video, we'll look at how we can create a mapping to make the escape key exit Terminal mode.

### Split windows and hidden terminal buffers

The `gf` command works fine in terminal buffers, so if we run a command that outputs filepaths:

```
ls -d1 ~/.config/nvim/*
/Users/demo/.config/nvim/init.vim
/Users/demo/.config/nvim/pack
```

We can switch to Normal mode, move our cursor to a filepath, then quickly open the file under the cursor by pressing `gf`. Our terminal buffer is now the alternate file for this window:

```
:ls
  1 #h-  "term://.//98835:/bin/bash"    line 2
  2 %a   "~/.config/nvim/init.vim"      line 1
```

So we can quickly switch back again by pressing control-caret.

Let's open another file in a split window:

```
:split abstract.md
```

We can switch the focus between these splits using the usual window switching commands.

I'm just going to launch an installer, as an example of a long-running process.

```
gem install rails
```

We can close the window containing the terminal buffer.

Any processes that are running the terminal will continue to run even while the buffer is not visible. If we list the buffers:

```
:ls
```

The terminal buffer shows up in the list.

We can easily switch back to it again with the `:b bash` command:

```
:b bash
```

And we're just in time to see the installer process completing.

Let's just quickly set up a rails app for demonstration purposes... Then we'll switch to the directory of the new app.

### Multiple terminals

When we run the `:terminal` command, we can also supply a command as an argument, and the specified program will be spawned in the new terminal emulator. Here, I'll launch a rails server in one terminal, and a `top` process in another.

```
:terminal rails server
:terminal top
```

These terminal buffers will also show up in our buffer listing.

```
:ls
```

We can run as many terminal emulators as we like inside of NeoVim.

There are a few ways that we can shut down our terminal emulators. If we take note of the buffer number, we can pass it as an argument to the bdelete-bang command

:bdelete! 6

Or we could activate the terminal buffer, switch to Terminal mode, then kill the process in the usual manner.

Finally, when we quit NeoVim, any remaining terminal buffers will be killed. As you can see my rails server is currently running.

[visit localhost:3000 - see rails welcome page]

But after I quit NeoVim, the server is down.

[refresh localhost:3000 - see nothing]

Here's one final tip: we can start NeoVim in Terminal mode by running:

```
nvim +terminal
```

I frequently use this when opening a project where I need to spin up a server or something before I can start work.

## Creating mappings for terminal

In Neovim, the terminal UI has been refactored to use libtermkey under the hood. As a result, it's now possible to create mappings using the meta key, which isn't possible when running Vim in the terminal. This opens up new space for creating chords, and meta key mappings are unlikely to conflict with your terminal app.

https://neovim.io/news/2015/april/#terminal-ui-tui

If you want to use meta key chords in iterm2, you may have to specify how the option keys work. Open iterm2 preferences, go to "profiles", then select the "Keys" tab. Here, you can configure the behaviour of your option keys. I've configured my left option key to act as "+Esc", and I've left my right option key to behave as normal.

If you're using a different terminal app, you may have to follow similar steps to get the same behaviour.

### Getting out of Terminal mode

To get out of Terminal mode, we have to press control-backslash-control-n. That's awkward! Whether you're in Insert mode, Visual mode, or Commandline mode, the escape key usually gets you back into Normal mode. Let's set up a mapping so that pressing the escape key has the same effect:

```
if has('nvim')
  tnoremap <Esc> <C-\><C-n>
endif
```

Let's save and reload...

Although I talk about pressing escape, I tend to prefer using "control-open-bracket", which has the same effect.

```
:h i_ctrl-[
```

Vim's documentation suggests that you train yourself to use this chord, because on many keyboards it's easier to reach than the escape key. Having created this mapping, we can now use "control-open-bracket" (or the escape key) to exit Terminal mode.

Our new mapping creates a new problem for us: we can no longer send the escape key to the underlying program in our terminal buffer. Let's set up another mapping to work around this:

```
if has('nvim')
  tnoremap <A-[> <Esc>
endif
```

I've chosen to use "alt-open-bracket" here, because (on my keyboard at least), it feels similar to pressing "control-open-bracket", so I've found it easy to train my fingers to do this.

Now if we reload the vimrc and start up terminal mode, we can try these out.

Using "alt-open-bracket" sends an escape key to the terminal. And using "control-open-bracket" switches us back to Normal mode. That feels much more user-friendly now.

### Window switching

Here, we have Neovim open with two split windows: one containing a regular buffer, and the other containing a terminal buffer.

Let's focus the terminal buffer and switch to Terminal mode. We can now interact with the terminal emulator. If we want to switch to the other split window, we first have to leave terminal mode, then we can activate the other window by pressing control-w-h. That's four keystrokes!

Let's make this workflow more convenient by setting up some mappings. We'll use the alt key with h, j, k, and l, to create window switching chords for Terminal mode:

```
if has('nvim')
  tnoremap <a-h> <c-\><c-n><c-w>h
  tnoremap <a-j> <c-\><c-n><c-w>j
  tnoremap <a-k> <c-\><c-n><c-w>k
  tnoremap <a-l> <c-\><c-n><c-w>l
endif
```

Let's break down how this mapping works:

* `tnoremap` - in Terminal mode,
* `<a-h>` if I press alt-h
* interpret as though I pressed control-backslash-control-N (which switches to Normal mode) followed by control-w-h (which moves the focus to the left)

While we're at it, let's set up equivalent mappings for Normal mode:

```
nnoremap <a-h> <c-w>h
nnoremap <a-j> <c-w>j
nnoremap <a-k> <c-w>k
nnoremap <a-l> <c-w>l
```

Let's source our vimrc so that we can try out our new mappings:

```
:source %
```

And we'll add a couple more split windows so we can move in all four directions... We can now switch windows using alt with h, j, l, or k, whether we're in Normal mode or Terminal mode.

If you're used to using vim and tmux together, you may have installed the vim-tmux-navigator plugin. This uses some clever tricks to let you use

https://github.com/christoomey/vim-tmux-navigator

## Pasting into a terminal buffer

### Pasting into the Terminal

Here we've got a text buffer containing a list of commands. Let's say that we want to execute these commands one by one in our Terminal emulator.

We can use the `yy` command to yank a line of text. And if we switch over to our terminal emulator, we can use the Normal mode `p` command to paste the text on the command line. We can then execute the command line by switching to Terminal mode and pressing the enter key.

Notice that when we use the `p` command in a regular buffer, the text is pasted at the current cursor position. In a terminal buffer, it doesn't matter where Vim's cursor is positioned. The `p` command always puts the text on the current command line. This makes sense when you recall that the only part of a terminal buffer that can be modified is the current command line.

Now watch this: I'm going to switch to Terminal mode and enter some text, then I'll move my cursor to the start of the command line. Then I'll switch back to Normal mode and yank another command from my text buffer. This time when I use the `p` command, the text is inserted at the start of the command line. Where the text appears is determined by the position of the Terminal cursor, which is distinct from Vim's Normal mode cursor.

I'm currently using the `solarized8` colorscheme, which has full support for Neovim's terminal emulator. If I switch to the default colorscheme, you'll see that the Terminal cursor is no longer visible. It's still in the same place, but this colorscheme doesn't have the appropriate highlight groups configured to make it visible outside of Terminal mode.

NeoVim defines two syntax groups that let us style the terminal cursor when the terminal is active or inactive.

```
:help TermCursor
```

I'll just paste this into my command line to style the `TermCursorNC` highlight group:

```
hi! TermCursorNC ctermfg=15 guifg=#fdf6e3 ctermbg=14 guibg=#93a1a1 cterm=NONE gui=NONE
```

That makes the terminal cursor visible again. Without this, it's hard to tell where the text is going to appear when we use the `p` command. If the colorscheme you're using doesn't already define highlight groups for the `TermCursor`, then I'd encourage you to add them to your colorscheme.

Here's how it looks in solarized8. It just means adding a couple of lines of code.

### Pasting a register in Terminal mode

In Insert mode, we can paste the contents of a register by pressing control-r followed by the address of the register.

```
:h i_ctrl-r
```

I'll demonstrate here by yanking some text. Switching to insert mode. Then pressing control-r followed by zero, to specify the yank register.

It would be handy if we could also do this in Terminal mode. Let's try it and see what happens...

Our command line now shows the prompt: `(reverse-i-search)`. That's because in my bash shell, the control-r chord is mapped to do an incremental history search. Remember: in terminal mode, all keys and chords are forwarded to the underlying program. So it looks like we can't use control-r to paste a register in Terminal mode the way that we can in Insert mode.

We don't get this functionality out of the box, but we can create a mapping that gives us this behavior.

I like the incremental search feature in bash and I've already got muscle memory for using it, so I'm not going to clobber the control-r mapping. Instead, we're using alt-r to trigger our customisation.

```
:tnoremap <expr> <A-r> '<C-\><C-n>"'.nr2char(getchar()).'pi'
```

The right-hand side of this mapping is tricky to parse! We're building a string will be evaluated as an expression. If we switch the function calls for a `{register}` placeholder, the meaning should become clearer.

```
<C-\><C-n>"[reg]pi
```

We're exiting terminal mode, then pasting the specified register, then switching back into Terminal mode.

Let's write and reload our vimrc:

```
:source %
```

And let's see this new mapping in action... I'll yank some text from this regular buffer. Then switch to Terminal mode... When I press alt-r, Neovim waits for me to specify a register, in this case I'll use zero to specify the yank register. There we have it: we've pasted the contents of a register without having to leave Terminal mode.

## Sending commands to a terminal buffer

Here we have a fresh Neovim instance. I'm going to open up two split windows side by side, with a terminal buffer in each one.

```
:split | terminal
:vsplit | terminal
```

If we want to run a command in either of these terminals, we could do so directly by activating that split window, switching to Terminal mode, and typing the command right there. But Neovim also lets us manipulate these terminal buffers programatically, via the `jobsend()` command.

```
:help jobsend()
```

This takes two arguments: the `jobid`, and the data to be sent to that job. We can discover the `jobid` of our two existing terminal buffers by inspecting their `b:terminal_job_id` variables.

```
:echo b:terminal_job_id
```

Here we've got job numbers one and two. Let's feed those job ids into the `jobsend()` function.

```
:call jobsend(1, "echo 'Hello from terminal one'\n")
:call jobsend(2, "echo 'Hello from terminal two'\n")
```

And those commands are run in their respective terminal buffers.

You probably don't want to be calling the `jobsend()` command by hand in this manner. But you could create custom commands and mappings that call this function under the hood. Let's have a look at a plugin that does just that.

### Meet Neoterm

The Neoterm plugin, by Kassio Borges, adds some extra convenience around Neovim's built-in terminal buffers. I've already installed the neoterm plugin, so let's run through a demonstration.

We can open a new Neoterm by running:

```
:Tnew
```

The terminal can be identified by the `neoterm-1` title. Then we can send commands to the Neoterm using the big-T command:

```
:T pwd
:T ls
:T echo 'Hello Neoterm!'
```

We can clear the Neoterm with:

```
:Tclear
```

And we can close it with:

```
:Tclose
```

That closes the window and hides the terminal buffer, but the terminal buffer is still there and we can send commands to it while it's hidden.

```
:ls 
:T echo 'Commands can run in the background'
```

Then we can open the Neoterm again with:

```
:Topen
```

As you can see, the echo command ran just fine while the terminal was hidden.

### tab completion

The big-T command is convenient, because it lets you run commands directly from Vim's commandline mode. But it does have one notible weakness: you don't get the same tab complete behaviour as you would in the shell. For example, if I use big-T then type out an incomplete git command, pressing the tab key doesn't provide any useful suggestions.

```
:T git checkout fea<Tab>
```

To get around this, we can activate the neoterm buffer and switch to terminal mode. This time, if I type out the same git command, pressing the tab key provides useful suggestions.

```
git checkout fea<Tab>
```

### Getting the path of the current buffer

In Ex commands, we can use the `%` symbol as a shorthand for the path of the buffer that is currently active.

```
:help cmdline-special
```

This works nicely with the big-T command. For example, we can run "cat percent" to output the contents of a file:

```
:e fib.rb
:T cat %
```

The resulting commandline replaces the `%` symbol with the filepath of the active buffer. We could just as easily execute the file:

```
:T ruby %
```

Neoterm really comes into its own when you want to run a command that uses the filepath or contents of the buffer that's currently active.

### REPL

We can use Neoterm to send the contents of a buffer to a REPL. Here, I've got a ruby file open.

```
:e scratch.rb
```

We can run the command:

```
:TREPLSendFile
```

Neoterm has detected that the current file is a ruby file, so it automatically launches an IRB session.

We could send the current line of code only to the REPL using:

```
:TREPLSendLine
```

Or we could send selected text only to the REPL using:

```
:TREPLSendSelection
```

If you're using Neoterm with a repl like this, you'll probably want to create mappings for each of those commands to make things more convenient.

### Test runner

Here we've got a ruby file containing tests. Running the current file via Neoterm is simple:

```
:T ruby %
```

You could set up a simple mapping to run this command.

Alternatively, I suggest installing another plugin: vim-test, by Janko Marohnić. This plugin integrates nicely with Neoterm.

Having installed the plugin, I can run the command:

```
:TestFile
```

The default strategy is to run the command using colon-bang.

But we can change the strategy to use Neoterm by running:

```
:let test#strategy='neoterm'
```

Now when we run the `:TestFile` command, the tests are run in the Neoterm buffer.

The `vim-test` plugin also provides a `:TestNearest` command, which runs the test closest to the cursor position.

And also a `:TestLast` command, which re-runs the most recent test (regardless of where your cursor is now).

The `vim-test` plugin supports lots of different languages and testing frameworks. And besides integrating with Neoterm, it supports a range of different strategies. It's a good one to add to your toolbox.

## Neovim-remote as preferred editor

I'm running a stock bash shell here with very little customisation. Here's a neat feature from bash: if I type out a command line and press control-x followed by control-e, it opens up a text editor containing that command line. In this case, the default editor is emacs. I can modify the command line here, then when I save the file and exit, bash executes the command as it was saved in the text editor.

Some command-line tools that expect text input can be configured to open a text editor. For example, if I run `git commit`:

```
git commit
error: unable to start editor ''
```

I get an error message: "Unable to start editor".

We can specify our preferred text editor by setting the `VISUAL` variable. Let's set this to use Neovim:

```
export VISUAL='nvim'
```

Now if I run `git commit`, it launches Neovim. And if I use the control-x-control-e mapping, that too launches Neovim.

So far that's pretty straightforward. Now let's complicate matters by launching a terminal emulator inside of Neovim:

```
nvim +terminal
```

Our `VISUAL` variable is still set to `nvim`.

```
echo $VISUAL
```

In this context, if I type out a command line and use the control-x-control-e mapping, it launches a fresh `nvim` instance inside of our existing `nvim` instance. I find this confusing, so I try to avoid getting into this scenario.

Wouldn't it be cool if we could set things up so that bash would open a buffer in the existing `nvim` instance?

[quit the existing nvim instance]

Let me introduce a tool that makes this possible: neovim-remote, by Marco Hinz. This can be installed using pip:

```
pip3 install --user neovim-remote
```

Although the package is called "neovim-remote", the executable is shortened to `nvr`. Let's check it's installed by looking up the help:

```
nvr -h | less
```

Ok, it looks like we're all set.

Let's launch a fresh instance of Neovim with a terminal emulator.

```
nvim +terminal
```

In this context, we can use the `nvr` executable to open files in the current instance of Neovim:

```
nvr abstract.md
```

By default, that replaces the current Vim window.

[use `<c-^>` to switch back to terminal buffer]

We can use the dash-oh flag to open in a split window:

```
nvr -o abstract.md
```

Or dash-big-oh to open in a vertical split window:

```
nvr -O abstract.md
```

If we set our `$VISUAL` variable to `nvr`, then we can make bash use the current `nvim` instance whenever it tries to invoke a text editor. We'll make `nvr` open the buffer in a split window. And we'll use the `--remote-wait` option, which tells `nvr` to block until the buffer gets deleted.

```
export VISUAL='nvr -cc split --remote-wait'
```

Let's try using the control-x-control-e mapping to edit a command line. Now we've got a new split window containing the command line in a temporary file. Notice that in our terminal buffer, the `nvr` command has blocked: the command line won't be evaluated until our temporary buffer is deleted.

It's not enough to write and quit our temporary buffer:

```
:wq
```

If we inspect the buffer list, you'll see that it's still listed:

```
:ls
```

It's only when I delete the buffer that our terminal becomes unblocked and executes the command line.

```
:bwipe 2
```

It would be more convenient if the temporary buffer were deleted when we closed the window containing it. We can acheive this by setting the `bufhidden` option to `wipe`:

:help bufhidden

Let's modify our `$VISUAL` variable so that this option is set for the temporary buffer:

```
export VISUAL="nvr -cc split --remote-wait +'set bufhidden=wipe'"
```

This time, when we use control-x-control-e to edit a command line, the buffer is automatically wiped as soon as we close it, which causes the command line to be executed. That means we can use `:wq` or zee-zee to save and execute our command line. That's pretty neat!

Let's open up the `bashrc` file and set our preferred text editor there. If the `$NVIM_LISTEN_ADDRESS` variable is set, we can assume that bash is running inside of a neovim terminal emulator, and we'll use `nvr` as our preferred text editor. Otherwise, we'll just launch a new `nvim` instance.

Now let's source our `bashrc` file. In this context, control-x-control-e launches a fresh `nvim` instance. But if we run bash inside of a Neovim terminal emulator, the same mapping opens the command line in the current `nvim` instance. The same is true also for `git commit`, and most other commands that open a text editor.
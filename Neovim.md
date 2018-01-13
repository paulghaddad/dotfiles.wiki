# Topics

* [Packages](https://github.com/paulghaddad/dotfiles/wiki/Neovim#packages)
* [minpac](https://github.com/paulghaddad/dotfiles/wiki/Neovim#minpac)
* [Meet Neovim](https://github.com/paulghaddad/dotfiles/wiki/Neovim#meet-neovim)
* [:CheckHealth](https://github.com/paulghaddad/dotfiles/wiki/Neovim#checkhealth)
* [New Little Neovim Features](https://github.com/paulghaddad/dotfiles/wiki/Neovim#neat-little-neovim-features)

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


## Neovim's Terminal Emulator

## Creating mappings for terminal

## Pasting into a terminal buffer

## Sending commands to a terminal buffer

## Neovim-remote as preferred editor





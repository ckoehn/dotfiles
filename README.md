# dotfiles

## Installation
1. Clone this repository: `git clone git@github.com:ckoehn/dotfiles.git ~/.dotfiles`
2. `cd ~/.dotfiles`
3. Use any of the individual make targets.

## Updating
### Prezto
`make zsh` clones [Prezto](https://github.com/sorin-ionescu/prezto) to `~/.zprezto`, but nothing keeps it up to date. To update it, run this in a zsh session:

```zsh
zprezto-update
```

It fast-forwards `~/.zprezto` to the latest `master` and syncs its submodules. If it can't fast-forward, `cd ~/.zprezto` and run `git pull` to merge by hand. Restart open shells afterwards (`exec zsh`).

### Vim
Restart Vim after any of the updates below.

#### Plugins
Plugins are managed by [vim-plug](https://github.com/junegunn/vim-plug). To update them, including [coc.nvim](https://github.com/neoclide/coc.nvim), run this in Vim:

```vim
:PlugUpdate
```

To update vim-plug itself, run `:PlugUpgrade` and commit the changed `vim/.vim/autoload/plug.vim`.

#### coc extensions
coc manages its own extensions (`coc-pyright`, `coc-json`, `coc-yaml`), so `:PlugUpdate` doesn't cover them. Update them separately:

```vim
:CocUpdate
```

If coc misbehaves after an update, check `:CocInfo` and `:CocOpenLog`.

#### Python
Python linting and formatting use [ruff](https://docs.astral.sh/ruff/), which is installed via Homebrew: `brew upgrade ruff`.

#### Go
[vim-go](https://github.com/fatih/vim-go) installs its tools (`dlv`, `goimports`, `staticcheck`, …) into `$GOPATH/bin`. `:PlugUpdate` doesn't update them. vim-go is lazy-loaded, so open a `.go` file first, then run:

```vim
:GoUpdateBinaries
```

The exception is gopls, which is installed via Homebrew: `brew upgrade gopls`. `.vimrc` sets `g:go_search_bin_path_first = 0`, so vim-go picks tools from `$PATH` before `$GOPATH/bin`, and the Homebrew gopls wins even if `:GoUpdateBinaries` also installs a copy. To check which one is used, run `:echo go#path#CheckBinPath('gopls')` in a Go buffer.

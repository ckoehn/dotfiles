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

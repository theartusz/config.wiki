## Fish setup
- copy content of `config.fish` and paste it to `~/.config/fish/config.fish`
```
cp -a <config-git-repo-path>  ~/.config/fish/config.fish
```
## Other
- export variable
```
set -x VARIABLE_NAME VARIABLE_VALUE
```
- add timestamp to command history
```
history --show-time
```
- reload config
```
source ~/.config/fish/config.fish
```
- create permanent alias in ~/.config/fish/config.fish
```
alias <desired shortcut>=<actual command>
```
## starship
- instalation
```
sh -c "$(curl -fsSL https://starship.rs/install.sh)"
```
- add to ~/.config/fish/config.fish
```
starship init fish | source
```
- create soft link to point to starship.toml
```
sudo ln -s <config-git-repo-location> ~/.config/starship.toml
```

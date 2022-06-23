## Fish and Starship setup
```
# install fish
sudo apt-add-repository ppa:fish-shell/release-3
sudo apt update
sudo apt install fish

# initiate fish shell
fish

# copy content of `config.fish` and paste it to `~/.config/fish/config.fish`
cp -a ~/repos/toolkit/config.fish ~/.config/fish/config.fish

# set fish as default shell
chsh -s $(which fish)

# install starship
curl -sS https://starship.rs/install.sh | sh

# change default starship config location
set -x STARSHIP_CONFIG ~/repos/toolkit/starship.toml

```
- copy content of `config.fish` and paste it to `~/.config/fish/config.fish`
```
cp -a <config-git-repo-path>  ~/.config/fish/config.fish
```
- set fish as default shell
```
chsh -s $(which fish)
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

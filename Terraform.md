- set environment variables for to use as terraform variables - in fish shell - ~/.config/fish/config.fish
```
set -x TF_VAR_GITHUB_OWNER theartusz
```

`{for key in [{name = "katrine", surname = "bruvik"}, {name = "artur", surname = "ferfecki"}]: key.name => key}`

gives result:
```
{
  "artur" = {
    "name" = "artur"
    "surname" = "ferfecki"
  }
  "katrine" = {
    "name" = "katrine"
    "surname" = "bruvik"
  }
}
```
- terraform can have trouble tonnecting to azurerm on WSL2. In this case run (link)[https://github.com/microsoft/WSL/issues/5420#issuecomment-646479747]:
```
sudo rm /etc/resolv.conf
sudo bash -c 'echo "nameserver 8.8.8.8" > /etc/resolv.conf'
sudo bash -c 'echo "[network]" > /etc/wsl.conf'
sudo bash -c 'echo "generateResolvConf = false" >> /etc/wsl.conf'
sudo chattr +i /etc/resolv.conf
```
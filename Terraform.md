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
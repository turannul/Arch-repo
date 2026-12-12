## Looking for KaiT2en packages? moved [here](https://github.com/kaiT2en/KaiT2en-Arch/)


## Adding repo

```ini
[turann-s-place]
Server = https://turannul.github.io/Arch-repo/x86_64
SigLevel = Never
```
The repo signature is entirely optional.
```bash
# Import key
curl -fsSL https://turannul.github.io/Arch-repo/key.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key turannul
```
If key is added can change Never to Required
```ini
SigLevel = Required
```

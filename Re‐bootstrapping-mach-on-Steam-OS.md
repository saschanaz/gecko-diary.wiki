No need to bootstrap everything again.

```
sudo steamos-readonly disable

sudo pacman-key --init
sudo pacman-key --populate archlinux
sudo pacman-key --populate holo

sudo pacman -S make m4 python-pip

sudo steamos-readonly enable
```
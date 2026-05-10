# spiderale-arch-config

Dotfiles y configuraciones de mi Arch Linux con Hyprland + KDE Plasma.

## Estructura
- `config/` — Configuraciones de ~/.config
- `home/` — Archivos de home (.zshrc, .bash_profile, etc)
- `system/` — Configuraciones del sistema (/etc)
- `pkglist.txt` — Paquetes de pacman
- `aur-pkglist.txt` — Paquetes del AUR

## Restaurar paquetes
```bash
sudo pacman -S --needed $(cat pkglist.txt)
yay -S --needed $(cat aur-pkglist.txt)
```

## Restaurar configuraciones
```bash
cp -r config/* ~/.config/
cp home/.zshrc ~/
cp home/.bash_profile ~/
```

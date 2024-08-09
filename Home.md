# Breve guía de instalación de Sebekdots

Este es tan sólo un texto muy breve de cómo instalar los dotfiles, y no pretende ser nada más. Para una mejor comprensión de la instalación, visita mi [canal de YouTube](https://www.youtube.com/@DeNoobAProEnLinux)

## Pasos a seguir

1. Instalar cmake para poder instalar Yay

`sudo pacman -S cmake git`

2. Instalar Yay

Alternativa 1 (usé esta en el video):

* `sudo pacman -S --needed git base-devel`
* `git clone https://aur.archlinux.org/yay.git`
* `cd yay`
* `makepkg -si`

Alternativa 2:

* `sudo pacman -S --needed git base-devel`
* `git clone https://aur.archlinux.org/yay-bin.git`
* `cd yay-bin`
* `makepkg -si`

3. Instalar Chaotic-AUR (página https://aur.chaotic.cx/):

* `sudo pacman-key --recv-key 3056513887B78AEB --keyserver keyserver.ubuntu.com`
* `sudo pacman-key --lsign-key 3056513887B78AEB`
* `sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-keyring.pkg.tar.zst'`
* `sudo pacman -U 'https://cdn-mirror.chaotic.cx/chaotic-aur/chaotic-mirrorlist.pkg.tar.zst'`

Añadir el repositorio en pacman.conf:

> [chaotic-aur]
>
> Include = /etc/pacman.d/chaotic-mirrorlist 

4. Clonar Sebekdots 2.2:

`git clone https://github.com/andrewsebek/Sebekdots-sway.git`

5. Instalar Dependencias:

* `sudo pacman -S waybar nwg-look nwg-menu rofi-wayland swww grim swappy slurp network-manager-applet pacman-contrib trizen blueman kooha udiskie python-pywal`
* `yay -S hyprlock swaync-git swayosd-git`

6. Crea la carpeta /home/user/Imágenes/Wallpapers y dentro de esa carpeta crea la carpeta "Set", y coloca un wallpaper allí

7. Corta/copia la fuente "neuropolitical rg.otf" a la carpeta "fonts" (debes crearla en /home/user/.local/share)

8. Descarga una fuente [Nerd Font](https://www.nerdfonts.com/font-downloads) (Recomendada Iosevka Nerd Font) y cópiala en /home/user/.local/share/fonts

9. Entra en una terminal e instala las fuentes con el comando:

`fc-cache -f -v`

10. Copia las carpetas **hypr, kitty, nwg-panel, rofi, sway y wal** de /donde/clonaste/Sebekdots a /home/user/.config, y la carpeta **dotfiles** a tu directorio **home**

11. Abre una terminal y entra en la carpeta /home/user/dotfiles/waybar y dale permisos de ejecución a todos los scripts que aparecen allí con el siguiente comando:

`sudo chmod +x installupdates.sh launcher.sh launch.sh load.sh menubottom.sh menutop.sh reload.sh updates.sh wallpaper.sh`

Luego entra a la carpeta "themes" dentro de la ruta anterior y dale permisos de ejecución a themeswitcher.sh:

`sudo chmod +x themeswitcher.sh`

12. Vuelve a la carpeta anterior y ejecuta el script "wallpaper.sh" poniendo en una terminal:

`./wallpaper.sh`

13. Presiona el keybinding **Super + Shift + Q** para cargar la barra Waybar por defecto (Flotante/Clásica - Arriba)

14. Usa el botón de **Cambio de Tema de Waybar** para seleccionar otro tema y así escribir los cambios en el sistema

15. Descarga un pack de íconos (recomendado [BeautySolar](https://store.kde.org/p/2037657/)) y luego de descomprimir la carpeta, la copias en la carpeta /home/user/.icons **(si no la tienes, créala)**

16. Abre GTK Settings y selecciona tu pack de íconos.

**¡DISFRUTA TUS DOTFILES!**




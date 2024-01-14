# Categories

- [Themes](#star-themes)
- [Gallery](#ocean-gallery)
- [Zsh Functions](#zshell-functions)
- [Zsh Aliases](#zshell-aliases)

# Features Overview

- Multiple Themes:
    - Colorful Mode
    - Dark Mode
    - Light Mode
- Wallpaper:
    - Wallpaper selector and preview
    - Wallpaper changer
    - Video wallpaper support
    - Apply system colors according to the wallpaper when `colorful mode` is enabled
- Bars:
    - Multiple Bars:
        - Daku
        - Dakura
        - Shisuru
        - Karafuru
    - Bar Locations:
        - Top of screen
        - Bottom of screen
    - Bar Features:
        - Copy IP to clipboard
- Window Manager
    - Dynamic resolution scaling 
    - Preselect color
    - Change window corners to square or rounded shapes
- Zsh
    - Pen Test Functions
- Tmux
    - Dynamic bar colors
- Neovim
    - NvChad Custom Configuration

## :star: Themes

<div align="center">
<b>Colorful Theme / Dynamic Random Colors</b>

Change colors dynamically by enabling the `colorful` theme with the following command.

```sh
enable-colorful-theme
```

Alternatively, we can use `alt` + `windows/super` + `c` to enable it.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/themes/colorful-daku.png" width="500px" alt="colorful preview"></a>
> **Note**: Wallpaper can be changed
</div>

<div align="center">
<b>Light Theme</b>

The theme can be enabled with the following command.

```sh
enable-light-theme
```

Alternatively, we can use `alt` + `windows/super` + `l` to enable it.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/themes/light-daku.png" width="500px" alt="colorful preview"></a>
> **Note**: Wallpaper can be changed 
</div>

<div align="center">
<b>Dark Theme</b>

The theme can be enabled with the following command.

```sh
enable-dark-theme
```

Alternatively, we can use `alt` + `windows/super` + `d` to enable it.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/themes/dark-daku.png" width="500px" alt="colorful preview"></a>
> **Note**: Wallpaper can be changed 
</div>

<!-- GALLERY -->
## :ocean: Gallery

<b>Colorful Preview</b>

Colors can be changed dynamically.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/change-colors.gif" width="500px" alt="colorful preview"></a>

<b>Animated Wallpapers</b>

We can use videos as wallpapers with the following.

```sh
video-wallpaper --start <video-path>
```

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/video-wallpaper.gif" width="500px" alt="colorful preview"></a>

We can stop a video wallpaper with the following.

```sh
video-wallpaper --stop
```

<b>Multiple Bars</b>

There are multiple `polybars` and the UI bar of `awesome`.

If the bar disappears just reload `bspwm` or `awesome` with `Super` + `Alt` + `R`.

All in one bar:

```sh
default-polybar daku
```

Separated bars:

```sh
default-polybar dakura
```

Transparent bars:

```sh
default-polybar shisuru
```

Colorful bars:

```sh
default-polybar karafuru
```

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/default-polybar.gif" width="500px" alt="colorful preview"></a>

<b>Change Polybar Location</b>

Change the current `polybar` to the bottom:

```
move-polybar --bottom
```

Change the current `polybar` to the top:

```
move-polybar --top
```

<b>Dynamic Resolution</b>

If you're in a virtual machine you don't have to worry about the resolution because it is restarted automatically.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/resolution-resize.gif" width="500px" alt="colorful preview"></a>

<b>Bar To Clipboard</b>

The content of the bar can be copied to the clipboard by clicking on the left mouse button.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/copy.gif" width="500px" alt="colorful preview"></a>

<b>Change Corners</b>

We can change the corners of the windows and bars with `alt` + `windows/super` + `b` to square or rounded

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/change-corners.gif" width="500px" alt="colorful preview"></a>

<b>Change Wallpapers</b>

We can change the wallpapers with `alt` + `windows/super` + `w`.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/change-wallpaper.gif" width="500px" alt="colorful preview"></a>

It's recommended to download at least five (5) wallpapers in the `/home/$USER/Pictures/Wallpapers/` directory.

<b>Wallpapers Selector</b>

We can select the wallpapers with `alt` + `windows/super` + `e` and activate it with `ctrl+x` and then apply it with `w`.

<img src="https://raw.githubusercontent.com/pwnlog/Daku/main/.github/assets/animations/wallpaper-selector.gif" width="500px" alt="colorful preview"></a>

# ZShell Functions

Set the target on the bar:

```sh
setarget <Target IP>
```

Remove the target on the bar:

```sh
notarget
```

Extract and copy the ports to the clipboard:

```sh
xp filename.gnmap
```

Extract the host information from Nmap:

```sh
hmap <target>
```

Determine the operating system:

```sh
os <target>
```

Create working folders:

```sh
mk
```

Shred a file:

```sh
remove <filename>
```

# ZShell Aliases

Switch to python2 version:

```sh
py2
```

Switch to python3 version:

```sh
py3
```

Find your public IP:

```sh
myip
```

Find open ports:

```sh
openports
```

Find DNS information:

```sh
dnsinfo
```

Flush DNS information:

```sh
flushdns
```

Find routes:

```sh
routes
```

Internet connections information:

```sh
ic
```

Listening connections information:

```sh
lc
```
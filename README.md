<p align="center">
  <img src="assets/arteriole.svg" width="100%" alt="arteriole, a fast terminal for Wayland that rests in 600 KB of memory, written in Blood">
</p>

# arteriole: a fast, lightweight terminal emulator for Wayland

**arteriole is a small terminal emulator for Linux and Wayland, written in [Blood](https://blood-lang.org/). It shows kitty images, ligatures and color emoji, paints on the CPU or on the GPU with Vulkan, and rests in 600 KB of memory.**

It follows [st](https://st.suckless.org/): one window, one shell, and a configuration that is source code. Save it and arteriole rebuilds itself.

[Install](#install) · [Configure](#configure) · [Shortcuts](#shortcuts) · [Features](#features) · [Numbers](#numbers) · [Limits](#limits) · [FAQ](#faq)

<p align="center">
  <img src="assets/screenshot.png" width="100%" alt="The arteriole terminal on Wayland with Blood code, a git log, ligatures, emoji, Chinese, Japanese and Korean text, and a drop of blood shown with the kitty graphics protocol">
</p>

> [!WARNING]
> arteriole is at version 0.1.0 and Blood is pre-alpha. Expect changes.

## Install

> [!IMPORTANT]
> `config.blood` holds its author's choices, and its shell is `/usr/bin/nu`. If you don't use Nushell, set `SHELL` to `""` before you build, and arteriole starts the shell in your `$SHELL`. Otherwise the window closes as soon as it opens.

### Arch Linux

```sh
git clone https://github.com/CRAG666/arteriole
cd arteriole
$EDITOR config.blood
cd arch && makepkg -si
```

The package downloads the Blood compiler it needs and leaves it out of your system.

### Other distributions

You need Clang 16 or newer, lld, libxkbcommon and fontconfig, and Blood 0.0.28:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.28
git clone https://github.com/CRAG666/arteriole
cd arteriole
$EDITOR config.blood
blood build --release --pgo use=arteriole.profdata -o arteriole
./arteriole
```

By default the build is for an Intel Haswell or AMD Zen CPU or newer. For an older one, put `BLOOD_CPU=generic` before `makepkg` or `blood build`.

## Configure

The configuration is [`config.blood`](config.blood): fonts, colors, shell, scrollback and shortcuts.

```blood
pub const FONT_SIZE: f32 = 18.0
pub const LIGATURES: bool = true
pub const USE_GPU: bool = false
pub const SHELL: str = ""
pub const SCROLLBACK: u64 = 2000
pub const APPEARANCE: arteriole.Appearance = .System
```

- **Installed from the package:** copy the file to your own folder. With `blood` in your `PATH`, arteriole builds your version in `~/.cache/arteriole`.

  ```sh
  mkdir -p ~/.config/arteriole
  cp /usr/share/arteriole/config.blood ~/.config/arteriole/
  ```

- **Built by hand:** edit the `config.blood` next to the program.

arteriole rebuilds when you save, and new windows use the new version. If the build fails, you keep the version that worked and get a notification with the error.

## Shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste |
| `Ctrl+Insert` / `Shift+Insert` | Copy / paste the primary selection |
| `Ctrl+Shift+F` | Open the history in your pager, to search it |
| `Ctrl+Shift+Up` / `Ctrl+Shift+Down` | Previous / next prompt |
| `Ctrl` with `+`, `-` or `0` | Bigger, smaller or normal text |
| `Shift+PageUp` / `Shift+PageDown` | Scroll one page |
| `Shift+Home` / `Shift+End` | Go to the top / bottom |
| `Ctrl` and click | Open a link |

Jumping between prompts and command notifications need a shell that marks its commands (OSC 133), as Nushell and fish do.

```
arteriole [--title=TITLE] [--class=CLASS] [--working-directory=DIR] [-e] [COMMAND...]
```

## Features

- **Images in the terminal:** the kitty graphics protocol, with animations and Unicode placeholders, and Sixel.
- **Sharp text:** subpixel rendering, ligatures, color emoji and fractional scaling.
- **Little memory:** each row of the window is a surface of its own. Only the rows that change take pixels, and they go back as soon as the compositor has its copy. Scrolling moves the rows, it does not paint them again.
- **CPU or GPU:** the CPU paints by default because it uses less memory. Set `USE_GPU` to paint with Vulkan. If the GPU can't be used, arteriole goes back to the CPU.
- **Made for Wayland:** it speaks the protocol itself, without a toolkit or libwayland.
- **Made for terminal programs:** the kitty keyboard protocol, synchronized output, hyperlinks (OSC 8), clipboard (OSC 52) and resize reports.
- **Notifications:** from programs, and when a command of more than 10 seconds ends while you look at another window.
- **Light and dark:** it follows your desktop, also while it runs.
- **Reflow:** long lines wrap again when the window changes size.

## Numbers

<p align="center">
  <img src="assets/numbers.svg" width="100%" alt="600 KB of resident memory at rest, 0.09 ms of CPU for each key, about 200 MB/s of output, and a 2.2 MB program">
</p>

| What | Result |
| --- | --- |
| Memory at rest (RSS) | 600 KB |
| Memory while you type (RSS) | 2.1 MB |
| Memory while the whole window changes (RSS) | 8 MB more, the pixels of the rows that change, until 50 ms after they stop |
| Address space (virtual) | 11 MB, plus the files of the bold, italic, emoji and CJK fonts once a character needs them |
| CPU at rest | 0% |
| CPU for each key typed | 0.09 ms |
| First key after a pause | on the screen in 1.7 ms |
| 41 MB of colored text | 0.21–0.23 s |
| Size of the program | 2.2 MB |

Measured on an Intel i7-9750H with a 1908×1068 window, painting on the CPU, against a simulated Wayland compositor. Your numbers will change with your machine, window and fonts. Most of the memory while you type is code of the program and of libc, which other programs share.

## Limits

- Wayland only: no X11, macOS or Windows.
- No tabs or splits. Use your window manager, tmux or Zellij.
- No input methods yet, so you can read Chinese, Japanese and Korean but not type them with an IME. Dead keys and Compose work.
- No search of its own: `Ctrl+Shift+F` opens the history in `less`.
- The GPU painter has been tested on one NVIDIA card, and the ARM build has not been tested.

## FAQ

### Does arteriole support the kitty graphics protocol?

Yes. Programs that show images with it work, and so do those that use Sixel. By default arteriole also sets `KITTY_WINDOW_ID`, for programs that look for kitty by name.

### Is arteriole GPU accelerated?

It can be. Set `USE_GPU` to `true` to paint with Vulkan. The default is the CPU, which needs less memory.

### Does it work on Hyprland, Sway, GNOME or KDE Plasma?

It is used every day on newm. It has not been tested on the others. If something fails on yours, [open an issue](https://github.com/CRAG666/arteriole/issues).

### How is it different from st, foot, kitty, Alacritty or Ghostty?

Like st, you configure it in its source code, but it runs on Wayland and rebuilds itself. Like foot, it is only for Wayland and paints on the CPU by default. Like kitty and Ghostty, it shows kitty images. Unlike kitty and Ghostty, it has no tabs or splits.

### What is Blood?

[Blood](https://blood-lang.org/) is a compiled programming language. All of arteriole is written in it, except its GPU shaders.

## Develop

```sh
blood test
```

Report bugs in [the issues](https://github.com/CRAG666/arteriole/issues), with your compositor and the program that fails.

## License

[AGPL-3.0-only](LICENSE). `vt/` is the terminal emulator of Blood with faster paths for output, under its own [MIT license](vt/LICENSE). The letters in the images come from [Anton](https://fonts.google.com/specimen/Anton) and OpenMono, both under the SIL Open Font License.

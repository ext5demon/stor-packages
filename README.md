# stor-packages

Packages for **stor**, a small storage server OS. Its package manager `stopkg` downloads them from here:

```
stopkg -get                show what is available
stopkg -get xorg stord     download packages (stopkg -get editors/ takes a whole folder)
stopkg -ins                install what was downloaded
stopkg -up                 download newer versions of what is installed, the system included
stopkg -up -ins            the same, and install them right away (stor 1.5 and later)
```

stopkg installs only what you ask for. If a package needs another one, it tells you which.

| folder | package | what it is | licence | original source |
|---|---|---|---|---|
| base | kernel | the stor kernel | see `boot/LICENSES` in the package | |
| base | base | init, shell, file server, stopkg | see `boot/LICENSES` in the package | |
| base | limine | the boot loader | BSD-2-Clause | https://github.com/limine-bootloader/limine |
| desktop | xorg | X server (TinyX), fonts, startx | MIT / X11 | https://github.com/tinycorelinux/tinyx |
| desktop | stord | the desktop: windows, files, terminal, editor, settings (network, Wi-Fi, sound, password, updates), screenshots with Ctrl+Shift+S; needs xorg | Go fonts: BSD-3-Clause | `source/ports.zip` |
| drivers | advancedstor | stor's own graphics driver for AMD Renoir and Lucienne (Ryzen 4000/5000 laptops): OpenGL on the graphics chip, with the `mesa` package. 3D starts by itself when the computer starts; `advancedstor off` stops it and keeps it off, `advancedstor on` turns it on again, `advancedstor` describes the chip. Needs stor 1.9, opengl 1.7.0-2 and mesa | register names: AMD, MIT; `renoir_*.bin`: AMD's firmware, unchanged, see `LICENSE.amdgpu` | `source/ports.zip`, https://gitlab.com/kernel-firmware/linux-firmware |
| drivers | mesa | Mesa 25.0: OpenGL 4.6, drawn by the graphics chip where `advancedstor` runs, otherwise by the processor (llvmpipe), 66 MB to download; needs glibc and opengl | MIT; LLVM: Apache-2.0 with exception; all texts in `share/licenses/mesa` | Debian 13, https://sources.debian.org/src/mesa/ |
| editors | nano | text editor | GPL-3.0-or-later | https://www.nano-editor.org |
| editors | vim | text editor | Vim licence | https://github.com/vim/vim |
| games | prismlauncher | Prism Launcher 12.0.0, a launcher for Minecraft, compiled from its unchanged source for stor (`ports/prism`), 50 MB to download; needs xorg, glibc, opengl, mesa and stor 1.8. You need your own Minecraft account; the game and its Java are downloaded from Mojang by the launcher and are not part of this package. Not made or endorsed by the Prism Launcher project, Mojang or Microsoft | GPL-3.0-only; Qt: LGPL-3.0; all texts in `share/licenses/prismlauncher` | `source/PrismLauncher-12.0.0.tar.gz`, https://github.com/PrismLauncher/PrismLauncher; libraries: Debian 13, https://sources.debian.org |
| misc | fastfetch | system information | MIT | https://github.com/fastfetch-cli/fastfetch |
| misc | storcord | an unofficial Discord client for the desktop (text chat, pictures, files; no voice); needs xorg. Not made or endorsed by Discord, whose rules do not allow unofficial clients | emoji: Twemoji, CC-BY 4.0; Noto Sans: OFL; BearSSL: MIT | `source/ports.zip`, https://bearssl.org |
| misc | chromium | the Chromium web browser, 217 MB to download and 480 MB installed; needs xorg and stor 1.7; plays sound. The ready-made build of Alpine Linux v3.25; the only change is in the C library beside it (`ports/chromium/muslfix.py`). Not made or endorsed by Google or Alpine. It runs as an ordinary user and inside Chromium's own sandbox. Everything is drawn by the processor | BSD-3-Clause; its libraries: see `share/licenses/chromium/README` in the package | https://www.chromium.org, https://gitlab.alpinelinux.org/alpine/aports |
| net | rsync | file copying | GPL-3.0-or-later | https://rsync.samba.org |
| net | ssh | SSH server and client (Dropbear 2026.95, unchanged source) with stor's own login adapter and SFTP server (`ports/ssh`). `sshd` turns the server on, `sshd key <file.pub>` lets a key log in, `sshd off` turns it off. Starts by itself after a restart from stor 1.8.1 on | MIT style | https://matt.ucc.asn.au/dropbear/dropbear.html |
| system | glibc | the GNU C library 2.41 and common libraries, for programs made for Linux; needs stor 1.8 | LGPL-2.1-or-later; the others in `share/licenses/glibc` | Debian 13, https://sources.debian.org/src/glibc/ |
| system | opengl | the front of OpenGL: libGL, libEGL (libglvnd) and stor's own GLX (`ports/opengl/glx.c`), for the X server has none; needs glibc | MIT style | Debian 13, https://sources.debian.org/src/libglvnd/ |
| system | hwlist | lists the hardware of the computer with the graphics and sound chips in detail, and saves it, the logs and the BIOS of an AMD graphics chip to the shared files (`hwlist -save`); works on stor 1.2 and later | names: PCI and USB ID lists, BSD-3-Clause | `source/ports.zip` |
| system | btop | resource monitor | Apache-2.0 | https://github.com/aristocratos/btop |
| system | htop | process viewer | GPL-2.0-or-later | https://github.com/htop-dev/htop |

`kernel` and `base` always have the same version and are installed together. Start the desktop with `startx`.

`list` has the SHA-256 sums of all packages and is signed (`list.sig`, ECDSA P-256); stopkg refuses anything that does not match.
Packages larger than 9.5 MB are stored in pieces (`.spk.01`, `.spk.02` ...), which stopkg puts together again.
`source/` has the full source code of the GPL programs, and `ports.zip` with the build scripts and the changes made for stor.
htop, nano and vim include ncurses (MIT style licence), all programs musl libc (MIT).

The `.spk` files and `index` at the top level are the old layout. stor 1.1 looks only there; stor 1.2 uses the folders.

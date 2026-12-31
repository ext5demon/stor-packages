# stor-packages: edge

**This is the edge branch, for test versions. Now: stor 2.1 rc2.**

New in it:

- **Sleep**: close the lid, choose Sleep in the start menu, or type `powerd sleep`. Any key, a mouse button, the power button or the lid wakes the computer. It is a light sleep: programs stand still, the screen is black and the processors rest, but it needs more power than the sleep of Windows. With another monitor in use, a closed lid means nothing.
- **Lock screen**: Windows key + L, or by itself after some minutes (Settings, Look).
- **Crash reports**: when a program crashes or stor stops, the desktop says so, and a report is in `/stor/log/crash`. Nothing is sent anywhere.
- **Calls** in Chromium and Discord (WebRTC). There is no driver for cameras yet.
- **Pictures without detours**: with `advancedstor`, what a game or Chromium draws goes from the graphics chip straight to the monitor, changed between two pictures, with a pointer that the chip draws. The driver first proves on your monitor that this works, and leaves it off otherwise.
- **More hardware, not tried by anybody yet**: AMD graphics of Cezanne, Barcelo, Raven and Picasso, and Wi-Fi sticks with RTL8188CU and RTL8192CU. They need program files from AMD and Realtek that are not in this version.

From 2.0.1: Chromium draws on the graphics chip (package `chromium-gpu`), a new scheduler with exact timers, a file window in Chromium and Discord to upload and save, and one clipboard for all programs.


Packages for **stor**, a small OS written from scratch. Its package manager `stopkg` downloads them from here:

```
stopkg -get                show what is available
stopkg -get xorg stord     download packages (stopkg -get editors/ takes a whole folder)
stopkg -ins                install what was downloaded
stopkg -up                 download newer versions of what is installed, the system included
stopkg -up -ins            the same, and install them right away (stor 1.5 and later)
```

There are two branches:

- **main**: finished versions. Now: **stor 2.0**.
- **edge**: test versions of the next stor. Now: **stor 2.1 rc2**.

`stopkg -branch edge` and `stopkg -branch main` choose one.

### From stor 1.9.4 to 2.0

```
stopkg -up -ins
reboot
```

After the restart run `stopkg -up -ins` once more: the stopkg of 1.9.4 does not see that 2.0 is newer than 2.0rc5, so a desktop from a test version is updated only then.

File sharing is a package of its own from 2.0 on. If you use it: `stopkg -get sharing`, `stopkg -ins`. `stopkg -undo` goes back to the kernel and base from before the update.

### Dependencies

If a package needs others, stopkg tells you which. If it needs more than 10, stopkg gets and installs them by itself; the Store of the desktop always does. Libraries are packages of their own, in `libs/`: unchanged files of Debian 13, and of Alpine Linux for Chromium (`-musl`).

| folder | package | what it is | licence | original source |
|---|---|---|---|---|
| base | base | init, shell, installer, stopkg. File sharing is a package of its own now: `sharing` | see `boot/LICENSES` in the package | |
| base | kernel | the stor kernel | see `boot/LICENSES` in the package | |
| base | limine | the boot loader | BSD-2-Clause | https://github.com/limine-bootloader/limine |
| desktop | stord | the desktop: glass look, login screen, store, files, terminal, editor, settings, system sounds; needs xorg. For the glass look also glibc, opengl and mesa | MIT; Inter and JetBrains Mono: OFL | `source/ports.zip` |
| desktop | xorg | X server (TinyX), fonts, startx | MIT / X11 | https://github.com/tinycorelinux/tinyx |
| dev | entr | runs a command whenever a file changes | ISC | https://eradman.com/entrproject/ |
| dev | git | keeps every version of your files and works with GitHub and others; needs curl | GPL 2 | `source/git-2.49.0.tar.xz`, https://git-scm.com |
| dev | jq | picks apart and changes JSON data | MIT | https://jqlang.org |
| dev | lua | a small, fast programming language | MIT | https://www.lua.org |
| dev | make | builds programs from a Makefile | GPL 3 | `source/make-4.4.1.tar.gz`, https://www.gnu.org/software/make/ |
| dev | python | the programming language, with its whole library, 10 MB to download. No `ssl` and `ctypes` modules yet | PSF licence | https://www.python.org |
| dev | sqlite | a complete database in one small program and one file | public domain | https://sqlite.org |
| dev | tcc | a tiny, very fast C compiler, with a C library | LGPL 2.1 | `source/tcc-0.9.27.tar.bz2`, https://bellard.org/tcc/ |
| drivers | advancedstor | stor's own graphics driver for AMD Renoir and Lucienne (Ryzen 4000/5000 laptops): OpenGL on the graphics chip, with the `mesa` package. 3D starts by itself when the computer starts; `advancedstor off` stops it and keeps it off, `advancedstor on` turns it on again, `advancedstor` describes the chip. Needs stor 1.9, opengl 1.7.0-2 and mesa | register names: AMD, MIT; `renoir_*.bin`: AMD's firmware, unchanged, see `LICENSE.amdgpu` | `source/ports.zip`, https://gitlab.com/kernel-firmware/linux-firmware |
| drivers | mesa | Mesa 25.0: OpenGL 4.6, drawn by the graphics chip where `advancedstor` runs, otherwise by the processor (llvmpipe), 66 MB to download; needs glibc and opengl | MIT; LLVM: Apache-2.0 with exception; all texts in `share/licenses/mesa` | Debian 13, https://sources.debian.org/src/mesa/ |
| drivers | mesa-musl | Mesa for Chromium: draws on the graphics chip; needs a driver, see chromium-gpu, 15 MB to download; needs chromium, libelf-musl, libxshmfence-musl, spirv-tools-musl. Alpine Linux v3.25; what is changed is in `ports/mesa-musl` | MIT | https://mesa3d.org |
| editors | hexedit | looks at and changes the bytes of a file | GPL 2 | `source/hexedit-1.6.tar.gz`, https://rigaux.org/hexedit.html |
| editors | joe | a text editor that knows the keys of WordStar and others | GPL 2 | `source/joe-4.6.tar.gz`, https://joe-editor.sourceforge.io |
| editors | mg | Emacs, but tiny | public domain | https://github.com/troglobit/mg |
| editors | nano | text editor | GPL-3.0-or-later | https://www.nano-editor.org |
| editors | vim | text editor | Vim licence | https://github.com/vim/vim |
| games | 2048 | slide the numbers together until they make 2048 | MIT | https://github.com/mevdschee/2048.c |
| games | cmatrix | green letters rain down the screen | GPL 3 | `source/cmatrix-v2.0-Butterscotch.tar`, https://github.com/abishekvashok/cmatrix |
| games | doom | Doom, with two whole games full of free levels: Freedoom, 22 MB to download; needs xorg | GPL 2, BSD | `source/doomgeneric.tar.gz`, https://freedoom.github.io |
| games | dosbox | runs programs and games from the time of DOS; needs xorg | GPL 2 | `source/dosbox-0.74-3.tar.gz`, https://www.dosbox.com |
| games | frotz | plays text adventures, the classic ones and new ones | GPL 2 | `source/frotz-2.55.tar.gz`, https://davidgriffith.gitlab.io/frotz/ |
| games | mgba | plays Game Boy and Game Boy Advance games you own; needs xorg | MPL 2.0 | `source/mgba-0.10.5.tar.gz`, https://mgba.io |
| games | nethack | the deep dungeon crawl everyone dies in, since 1987 | NetHack General Public License | `source/nethack-367-src.tgz`, https://www.nethack.org |
| games | prismlauncher | Prism Launcher 12.0.0, a launcher for Minecraft, compiled from its unchanged source for stor (`ports/prism`), 50 MB to download; needs xorg, glibc, opengl, mesa and stor 1.8. You need your own Minecraft account; the game and its Java are downloaded from Mojang by the launcher and are not part of this package. Not made or endorsed by the Prism Launcher project, Mojang or Microsoft | GPL-3.0-only; Qt: LGPL-3.0; all texts in `share/licenses/prismlauncher` | `source/PrismLauncher-12.0.0.tar.gz`, https://github.com/PrismLauncher/PrismLauncher; libraries: Debian 13, https://sources.debian.org |
| games | sl | a steam train, for everyone who types sl instead of ls | free (Toyoda Masashi) | https://github.com/mtoyoda/sl |
| games | stockfish | one of the strongest chess players there is; type: go movetime 1000 | GPL 3 | `source/sf_11.tar.gz`, https://stockfishchess.org |
| games | vitetris | falling blocks in the terminal, alone or for two | BSD | https://github.com/vicgeralds/vitetris |
| libs | alsa-lib | sound for programs; needs glibc | in the package | https://sources.debian.org |
| libs | at-spi2 | lets screen readers look into windows; needs dbus-libs, glib2, xlibs | in the package | https://sources.debian.org |
| libs | avahi-libs | finds devices in the local network; needs dbus-libs | in the package | https://sources.debian.org |
| libs | brotli | unpacks what web servers send; needs glibc | in the package | https://sources.debian.org |
| libs | bzip2-libs | packs and unpacks .bz2; needs glibc | in the package | https://sources.debian.org |
| libs | cairo | draws lines, shapes and text; needs fontconfig, glib2, pixman, xlibs | in the package | https://sources.debian.org |
| libs | cups-libs | talks to printers; needs avahi-libs, gnutls, krb5-libs | in the package | https://sources.debian.org |
| libs | dbus-libs | lets programs talk to each other; needs systemd-libs | in the package | https://sources.debian.org |
| libs | e2fsprogs-libs | error texts other libraries use; needs glibc | in the package | https://sources.debian.org |
| libs | fontconfig | finds the right font; needs fonts-dejavu, freetype | in the package | https://sources.debian.org |
| libs | fonts-dejavu | the DejaVu fonts | in the package | https://sources.debian.org |
| libs | freetype | draws letters from font files; needs brotli, bzip2-libs, libpng | in the package | https://sources.debian.org |
| libs | fribidi | text that runs from right to left; needs glibc | in the package | https://sources.debian.org |
| libs | gdk-pixbuf | loads pictures; needs glib2, libjpeg-turbo, libpng, shared-mime-info | in the package | https://sources.debian.org |
| libs | glib2 | the base of GTK programs; needs util-linux-libs | in the package | https://sources.debian.org |
| libs | gmp | calculates with very large numbers; needs glibc | in the package | https://sources.debian.org |
| libs | gnutls | encrypted connections; needs libidn2, libtasn1, nettle, p11-kit | in the package | https://sources.debian.org |
| libs | graphite2 | fonts for complicated scripts; needs glibc | in the package | https://sources.debian.org |
| libs | gtk3 | windows, buttons and dialogs; needs at-spi2, gdk-pixbuf, libcloudproviders, libepoxy, libxkbcommon, pango, wayland-libs | in the package | https://sources.debian.org |
| libs | harfbuzz | puts letters together to words; needs freetype, glib2, graphite2 | in the package | https://sources.debian.org |
| libs | keyutils-libs | keeps keys in the kernel; needs glibc | in the package | https://sources.debian.org |
| libs | krb5-libs | sign-in in company networks; needs e2fsprogs-libs, keyutils-libs | in the package | https://sources.debian.org |
| libs | libcap | rights of programs; needs glibc | in the package | https://sources.debian.org |
| libs | libcloudproviders | cloud folders in file dialogs; needs glib2 | in the package | https://sources.debian.org |
| libs | libdatrie | word lists, for libthai; needs glibc | in the package | https://sources.debian.org |
| libs | libelf-musl | reads program files, for Mesa (musl); needs chromium | in the package | Alpine Linux v3.25, https://gitlab.alpinelinux.org/alpine/aports |
| libs | libepoxy | finds the functions of OpenGL; needs glibc | in the package | https://sources.debian.org |
| libs | libidn2 | web addresses with special letters; needs libunistring | in the package | https://sources.debian.org |
| libs | libjpeg-turbo | loads and saves JPEG pictures; needs glibc | in the package | https://sources.debian.org |
| libs | libnotify | sends notifications; needs gdk-pixbuf | in the package | https://sources.debian.org |
| libs | libpng | loads and saves PNG pictures; needs glibc | in the package | https://sources.debian.org |
| libs | libpulse | PulseAudio programs play and record through stor; needs alsa-lib | in the package | `source/ports.zip` |
| libs | libselinux | asks for security labels; needs pcre2 | in the package | https://sources.debian.org |
| libs | libtasn1 | reads certificates; needs glibc | in the package | https://sources.debian.org |
| libs | libthai | Thai text; needs libdatrie | in the package | https://sources.debian.org |
| libs | libunistring | works with Unicode text; needs glibc | in the package | https://sources.debian.org |
| libs | libxkbcommon | keyboard layouts; needs glibc, xkb-data | in the package | https://sources.debian.org |
| libs | libxshmfence-musl | tells programs when a picture is ready (musl); needs chromium | in the package | Alpine Linux v3.25, https://gitlab.alpinelinux.org/alpine/aports |
| libs | nettle | encryption, for GnuTLS; needs gmp | in the package | https://sources.debian.org |
| libs | nspr | the base of NSS; needs glibc | in the package | https://sources.debian.org |
| libs | nss | certificates and encryption, from Mozilla; needs nspr, sqlite-libs | in the package | https://sources.debian.org |
| libs | p11-kit | access to certificates and keys; needs glibc | in the package | https://sources.debian.org |
| libs | pango | lays out text; needs cairo, fribidi, harfbuzz, libthai | in the package | https://sources.debian.org |
| libs | pcre2 | searches text by patterns; needs glibc | in the package | https://sources.debian.org |
| libs | pixman | mixes pictures, for cairo; needs glibc | in the package | https://sources.debian.org |
| libs | shared-mime-info | tells what kind of file something is | in the package | https://sources.debian.org |
| libs | spirv-tools-musl | reads programs for graphics chips (musl); needs chromium | in the package | Alpine Linux v3.25, https://gitlab.alpinelinux.org/alpine/aports |
| libs | sqlite-libs | small databases inside programs; needs glibc | in the package | https://sources.debian.org |
| libs | systemd-libs | asks for devices and services; needs libcap | in the package | https://sources.debian.org |
| libs | util-linux-libs | knows disks and what is mounted; needs libselinux | in the package | https://sources.debian.org |
| libs | wayland-libs | cursors and windows of Wayland; needs mesa | in the package | https://sources.debian.org |
| libs | xkb-data | keyboard layouts of the world | in the package | https://sources.debian.org |
| libs | xlibs | the small libraries of the X window system; needs glibc | in the package | https://sources.debian.org |
| media | ffmpeg | plays, converts and records films and music (ffplay, ffmpeg), 21 MB to download; needs xorg | GPL 3 | `source/ffmpeg-7.1.1.tar.xz`, https://ffmpeg.org |
| media | mpg123 | plays MP3 music, files and internet radio, in the terminal | LGPL 2.1 | `source/mpg123-1.32.10.tar.bz2`, https://www.mpg123.de |
| media | mupdf | shows PDF files, e-books and comics; needs xorg | AGPL 3 | `source/mupdf-1.25.6-source.tar.gz`, https://mupdf.com |
| media | obs | OBS Studio: records the screen and streams it, with sound, 60 MB to download; needs xorg, glibc, opengl, mesa. Records the whole screen (single windows not yet), encodes on the processor. Needs stor 2.0 | GPL 2 or later | `source/obs-studio-31.0.3.tar.gz`, the changes in `ports/obs/patch.py`, https://obsproject.com; libraries: Debian 13, https://sources.debian.org |
| media | sox | cuts, mixes and converts sound files | GPL 2, LGPL 2.1 | `source/sox-14.4.2.tar.gz`, https://sox.sourceforge.net |
| misc | chromium | the Chromium web browser, 217 MB to download and 480 MB installed; needs xorg and stor 1.7; plays sound. The ready-made build of Alpine Linux v3.25; the only change is in the C library beside it (`ports/chromium/muslfix.py`). Not made or endorsed by Google or Alpine. It runs as an ordinary user and inside Chromium's own sandbox. Everything is drawn by the processor | BSD-3-Clause; its libraries: see `share/licenses/chromium/README` in the package | https://www.chromium.org, https://gitlab.alpinelinux.org/alpine/aports |
| misc | chromium-gpu | draws Chromium on the graphics chip instead of the processor; needs stor 2.0.1; needs chromium, advancedstor, mesa-musl. Without a chip that `advancedstor` knows, Chromium draws as before | MIT |  |
| misc | fastfetch | system information | MIT | https://github.com/fastfetch-cli/fastfetch |
| misc | storcord | an unofficial Discord client for the desktop (text chat, pictures, files; no voice); needs xorg. Not made or endorsed by Discord, whose rules do not allow unofficial clients | emoji: Twemoji, CC-BY 4.0; Noto Sans: OFL; BearSSL: MIT | `source/ports.zip`, https://bearssl.org |
| misc | xcalc | a pocket calculator with scientific keys; needs xorg | X11 licence | https://www.x.org |
| misc | xclock | a clock with hands for the desktop; needs xorg | X11 licence | https://www.x.org |
| misc | xeyes | a pair of eyes that follows the pointer; needs xorg | X11 licence | https://www.x.org |
| net | curl | fetches anything from the internet, by address | curl licence (MIT-like) | https://curl.se |
| net | dillo | a tiny, very fast web browser for simple pages; needs xorg | GPL 3 | `source/dillo-3.2.0.tar.gz`, https://dillo-browser.org, `source/fltk-1.3.10-source.tar.gz` |
| net | discord | Discord: the real app, fetched from Discord on the first start; needs cups-libs, gtk3, libnotify, libpulse, nss, xorg. Needs stor 2.0; uploads need the desktop of 2.0.1. Discord itself is not in this package | Discord's own terms | https://discord.com |
| net | iperf3 | measures how fast the network is | BSD | https://software.es.net/iperf/ |
| net | links | browses the web in the terminal, with menus and tables | GPL 2 | `source/links-2.30.tar.bz2`, http://links.twibright.com |
| net | lynx | the oldest web browser still in use, in the terminal | GPL 2 | `source/lynx2.9.2.tar.bz2`, https://lynx.invisible-island.net |
| net | rsync | file copying | GPL-3.0-or-later | https://rsync.samba.org |
| net | sharing | Share files with other computers: web page and network drive (WebDAV) | MIT |  |
| net | socat | connects any two things that carry data: network, files, programs | GPL 2 | `source/socat-1.8.0.3.tar.gz`, http://www.dest-unreach.org/socat/ |
| net | ssh | SSH server and client (Dropbear 2026.95, unchanged source) with stor's own login adapter and SFTP server (`ports/ssh`). `sshd` turns the server on, `sshd key <file.pub>` lets a key log in, `sshd off` turns it off. Starts by itself after a restart from stor 1.8.1 on | MIT style | https://matt.ucc.asn.au/dropbear/dropbear.html |
| net | whois | tells whom an internet address belongs to | GPL 2 | `source/whois-5.5.23.tar.gz`, https://github.com/rfc1036/whois |
| system | 7zip | opens and makes 7z, zip, tar, iso, rar and many other archives | LGPL 2.1, BSD, unRAR | `source/7zip-7z2409-src.tar.xz`, https://www.7-zip.org |
| system | bash | the shell most scripts are written for | GPL 3 | `source/bash-5.2.37.tar.gz`, https://www.gnu.org/software/bash/ |
| system | bc | a calculator with as many digits as you like | GPL 3 | `source/bc-1.08.1.tar.gz`, https://www.gnu.org/software/bc/ |
| system | btop | resource monitor | Apache-2.0 | https://github.com/aristocratos/btop |
| system | dos2unix | turns the line ends of Windows texts into Unix ones and back | BSD | https://dos2unix.sourceforge.io |
| system | glibc | the GNU C library 2.41 and common libraries, for programs made for Linux; needs stor 1.8 | LGPL-2.1-or-later; the others in `share/licenses/glibc` | Debian 13, https://sources.debian.org/src/glibc/ |
| system | htop | process viewer | GPL-2.0-or-later | https://github.com/htop-dev/htop |
| system | hwlist | lists the hardware of the computer with the graphics and sound chips in detail, and saves it, the logs and the BIOS of an AMD graphics chip to the shared files (`hwlist -save`); works on stor 1.2 and later | names: PCI and USB ID lists, BSD-3-Clause | `source/ports.zip` |
| system | less | shows long texts page by page | GPL 3 or less licence | https://www.greenwoodsoftware.com/less/ |
| system | lz4 | packs and unpacks faster than anything else | BSD, GPL 2 | `source/lz4-1.10.0.tar.gz`, https://lz4.org |
| system | ncdu | shows what takes up the space on the disk | MIT | https://dev.yorhel.nl/ncdu |
| system | nnn | a tiny, very fast file manager for the terminal | BSD | https://github.com/jarun/nnn |
| system | opengl | the front of OpenGL: libGL, libEGL (libglvnd) and stor's own GLX (`ports/opengl/glx.c`), for the X server has none; needs glibc | MIT style | Debian 13, https://sources.debian.org/src/libglvnd/ |
| system | pv | shows how fast data runs through a pipe | GPL 3 | `source/pv-1.9.31.tar.gz`, https://www.ivarch.com/programs/pv.shtml |
| system | tmux | several terminals in one, and they go on running when you leave | ISC | https://github.com/tmux/tmux |
| system | tree | draws folders and what is in them as a tree | GPL 2 | `source/tree-2.2.1.tar.gz`, https://oldmanprogrammer.net/source.php?dir=projects/tree |
| system | tty-clock | a large digital clock in the terminal | BSD | https://github.com/xorg62/tty-clock |
| system | units | converts between thousands of units | GPL 3 | `source/units-2.24.tar.gz`, https://www.gnu.org/software/units/ |
| system | xz | packs very small: .xz files | 0BSD, GPL | `source/xz-5.8.1.tar.gz`, https://tukaani.org/xz/ |
| system | zstd | packs small and unpacks very fast | BSD, GPL 2 | `source/zstd-1.5.7.tar.gz`, https://facebook.github.io/zstd/ |

`kernel` and `base` always have the same version and are installed together. Start the desktop with `startx`.

`list` has the SHA-256 sums of all packages and is signed (`list.sig`, ECDSA P-256); stopkg refuses anything that does not match.
`about` has the text and the icon of every package, for the store of the desktop; its SHA-256 sum is in `list`.
Packages larger than 9.5 MB are stored in pieces (`.spk.01`, `.spk.02` ...), which stopkg puts together again.
`source/` has the full source code of the GPL programs, and `ports.zip` with the build scripts and the changes made for stor.
htop, nano and vim include ncurses (MIT style licence), all programs musl libc (MIT).

The `.spk` files and `index` at the top level are the old layout. stor 1.1 looks only there; stor 1.2 uses the folders.

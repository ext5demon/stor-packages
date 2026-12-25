# stor-packages

Programs for **stor**, a small storage server OS. Its package manager `stopkg` downloads them from here:

```
stopkg -get            show what is available
stopkg -get btop vim   download packages
stopkg -ins            install what was downloaded
```

| package | version | licence | original source |
|---|---|---|---|
| btop | 1.4.4 | Apache-2.0 | https://github.com/aristocratos/btop |
| fastfetch | 2.47.0 | MIT | https://github.com/fastfetch-cli/fastfetch |
| htop | 3.4.1 | GPL-2.0-or-later | https://github.com/htop-dev/htop |
| nano | 8.4 | GPL-3.0-or-later | https://www.nano-editor.org |
| rsync | 3.4.1 | GPL-3.0-or-later | https://rsync.samba.org |
| vim | 9.1.1400 | Vim licence | https://github.com/vim/vim |

`index` lists the packages with their SHA-256 sums and is signed (`index.sig`, ECDSA P-256); stopkg refuses anything that does not match.
The full source code of the GPL programs is in the `source-*` files. `ports.zip` has the build scripts and the changes made for stor
(fastfetch: the stor logo and the stopkg package count; the others are built from unchanged sources). htop, nano and vim include ncurses (MIT style licence), all of them musl libc (MIT).

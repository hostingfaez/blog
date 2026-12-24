1. Install

```bash
sudo apt-get install emacs
```

2. Config (dotfiles)

```bash
ln -s ~/cod/mydotfiles/emacs ~/.config/emacs
```

The keybind is evil mode so it feels the same as nvim (I even swap `a` and `i` like my init.vim). Theme is doom-one with the wallpaper behind the text, same look as my kitty.

3. Emacs as terminal (vterm)

```bash
sudo apt install cmake libvterm-dev
```

- `SPC '` to open / hide the terminal
- `ESC ESC` to switch from insert to normal mode

The scenario is the same as you open nvim inside kitty — the wallpaper image stays behind the text.

4. Jump to the error line

Run the build with `SPC c c`, then press `RET` on any error line and it opens the exact line in the code. Or put the cursor at `main.c:42:8: error:` inside the terminal and press `gf`.

5. Edit files from ls -la (dired)

- `SPC d d` to open dired (the listing is the same as `ls -la`)
- `C-x C-q` to edit the listing like text (rename, chmod)
- `C-c C-c` to apply, `C-c C-k` to cancel

The scenario is the same as you rename files in a text editor instead of a file manager.

6. Slash command like Obsidian

In any `.md` file type `/` then pick the command, press `RET` and it applies instantly:

- **Heading:** `/h1` `/h2` `/h3`
- **Date & time:** `/date` `/time`
- **Checkbox:** `/todo`
- **Wikilink:** `/link` (or just type `[[` to link another note)

7. Shortcut

- `SPC` — show all shortcut
- `SPC f f` — find file
- `SPC d d` — file manager
- `SPC '` — terminal
- `SPC c c` — compile
- `gt` / `gT` — next / previous tab

8. Fast startup (daemon)

```bash
em     # open emacs in kitty (instant)
emq    # kill the daemon
```

The first open starts the daemon, after that it opens instantly like you switch to a vim tab. The work stays in memory even after you close the window.

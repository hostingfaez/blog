1. Install

```bash
sudo apt-get install emacs
```

2. Config (dotfiles)

```bash
ln -s ~/cod/mydotfiles/emacs ~/.config/emacs
```

The keybind is evil mode so it feels the same as nvim (I even swap `a` and `i` like my init.vim). Theme is doom-one with the wallpaper behind the text, same look as my kitty.

3. Full guide & shortcut (GitHub)

Everything else (terminal, jump to error line, dired, slash command, all shortcut, fast startup) lives in the repo so I update it in one place only:

- Config: https://github.com/FaezBun/mydotfiles/tree/main/emacs
- Cheat sheet: https://github.com/FaezBun/mydotfiles/blob/main/emacs/CHEATSHEET.md
- Shortcut file: https://github.com/FaezBun/mydotfiles/blob/main/emacs/lisp/my-keys.el

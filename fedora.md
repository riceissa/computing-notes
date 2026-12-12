# dnf packages I've installed on Fedora

See the [RPM Fusion page](rpmfusion.md) for media codecs, and see
the [MOC page](moc.md) for MOC and its dependencies.

Everything else I've installed is below:

```bash
# General tools; some of these (tmux and ripgrep?) might already be in the base
# Fedora Workstation install or pulled in by Neovim or something
sudo dnf install vim-X11 neovim fzf htop tmux newsboat kitty emacs cloc ctags ripgrep

# I uninstall gnome-tweaks once I make the changes I want to make
sudo dnf install gnome-tweaks

# For a particular project
sudo dnf install ruff ty python3-dateutil python3-icalendar python3-selenium python3-typer chromium chromedriver
```

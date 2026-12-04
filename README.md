# regolith3
My personal regolith3 config.

## Quick start

```bash
cd ~/.config
git clone https://github.com/qwasium/regolith3.git
# git clone git@github.com:qwasium/regolith3.git

nvim ~/.profile
# add environment variables for ibus
# install swaylock for wayland
# remove config packages
# See below

regolith-look refresh
#i3-msg reload
```

## Configuring Regolith Desktop

See [Regolith official webpage](https://regolith-desktop.com/docs/using-regolith/install/).

Regolith integrates the GNOME features by exposing Xresources values to i3 variables.

1. Xresources variable
2. Regolith preprocessing
3. real i3 variable/config
4. your i3 config uses standard i3 syntax

- To edit Xresources such as mod key -> `~/.config/regolith3/Xresources`
- To edit i3 config -> see [docs](https://regolith-desktop.com/docs/howtos/customize-i3-configuration/)

Default config in `/usr/share/regolith/` and user config in `~/.config/regolith3/` cannot co-exist.

NOTE: See `/etc/regolith/i3/config`

If you create a user config file, you must remove the default config via `apt remove`.

```bash
cp /usr/share/regolith/common/config.d/<config file> ~/.config/regolith3/common-wm/config.d/<config file>
# OR
cp /usr/share/regolith/i3/config.d/<config file> ~/.config/regolith3/i3/config.d/<config file>
# OR
cp /usr/share/regolith/sway/config.d/<config file> ~/.config/regolith3/sway/config.d/<config file>

nvim ~/.config/regolith3/<i3 or common-wm>/config.d/<conifg file>
sudo apt remove <package of config file> # see docs
i3-msg reload
```

#### common pkgs

`/usr/share/regolith/common/config.d/` -> `~/.config/regolith3/common-wm/config.d/`

- `15_base_launchers`: regolith-wm-base-launchers
- `30_navigation`: regolith-wm-navigation
- `40_workspace-config`: regolith-wm-workspace-config
- `40_i3-swap-focus`: regolith-wm-swap-focus
- `50_resize-mode`: regolith-wm-resize
- `82_rofication-ilia`: regolith-wm-rofication-ilia
- `84_ftue`: regolith-wm-ftue

```bash
sudo apt remove regolith-wm-base-launchers regolith-wm-navigation regolith-wm-workspace-config regolith-wm-swap-focus regolith-wm-resize regolith-wm-rofication-ilia regolith-wm-ftue
```

#### i3 pkgs

`/usr/share/regolith/i3/config.d/` -> `~/.config/regolith3/i3/config.d/`

- `20_ilia`: regolith-i3-ilia
- `55_session_keybindings`: reglith-i3-session
- `60_config_keybindings`: regolith-i3-control-center-regolith

```bash
sudo apt remove regolith-i3-ilia regolith-i3-session regolith-i3-control-center-regolith 
```

#### sway pkgs

`/usr/share/regolith/sway/config.d/` -> `~/.config/regolith3/sway/config.d/`

- `20_ilia`: regolith-sway-ilia
- `60_config_keybindings`: regolith-sway-control-center-regolith

```bash
sudo apt remove regolith-sway-ilia regolith-sway-control-center-regolith
```

### ibus-mozc on regolith

Read [this](https://askubuntu.com/questions/561486/how-do-i-switch-input-modes-in-mozc-without-going-to-the-ibus-menu).

```bash
# ~/.config/regolith3/i3/config.d/90_user

# start ibus
# sleep needed for reliability
# run ibus-config and manually select ibus
exec --no-startup-id sh -c "sleep 2 && ibus-daemon -drx"
# NOTE: do NOT bind Mod4+space
```

Don't forget to set environment variables.
[Arch wiki](https://wiki.archlinux.org/title/IBus)

```bash
# ~/.profile

GTK_IM_MODULE=wayland
XMODIFIERS=@im=ibus
QT_IM_MODULES=wayland;ibus # wayland only
QT_IM_MODULE=ibus
```

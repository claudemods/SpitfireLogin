# SpitFire login screens

Two packages, each in its own folder.

![SpitFire SDDM login screen](screenshots/sddm-login.png)

*The SDDM theme, rendered off screen by `sddm-greeter-qt6` in test mode.*

## sddm/ : SDDM theme

SpitFireLogin updated for Plasma 6.8: the removed `VirtualKeyboardLoader` is
replaced by the current Breeze virtual keyboard component, so the theme loads
instead of falling back to SDDM's built-in one.

    cd sddm
    makepkg -f
    sudo pacman -U --overwrite 'usr/share/sddm/themes/SpitFireLogin/*' spitfire-sddm-theme-*.pkg.tar.zst

Loads in `sddm-greeter-qt6 --test-mode` (off screen); not yet checked on screen.

## plasma-login/ : Plasma Login Manager background

![Background used by the Plasma Login package](screenshots/plasma-login-background.jpg)

*The background image this package sets (not a screenshot of the login screen).*

Sets the SpitFire background through
`/etc/plasmalogin.conf.d/10-spitfire.conf`. Does not switch display manager.

    cd plasma-login
    makepkg -f
    sudo pacman -U spitfire-plasma-login-*.pkg.tar.zst

Package builds; not yet checked on screen.

## Credits and licences

- Original "SpitFireLogin" theme and background (c) 2022-2026 claudemods, CC-BY-SA,
  https://github.com/claudemods/CCM
- `VirtualKeyboard.qml` and `QtVirtualKeyboard.qml` come from KDE Breeze; their
  licence is stated in each file. Other KDE-derived files keep their headers.

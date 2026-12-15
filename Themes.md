# Themes

Nectar uses NetNewsWire's `.nnwtheme` bundle format, extended with AO3-aware preface and metadata styling.

## Theme Gallery

Browse and install 20+ themes designed specifically for Nectar at the **[Nectar Theme Gallery](https://kyrielie.github.io/nectar/themes/)**.

## App Chrome vs. Reader Theme

- **Reader Theme (`.nnwtheme`):** Controls typography, margins, and colors inside the article reader.
- **Accent Color & Surface Palette:** Controls the app's navigation bars, sidebars, and timeline chrome independently of the reader theme.
- **Badge Colors:** Controls timeline rating, category, and warning pill colors.

## NetNewsWire Theme Compatibility

Nectar is compatible with standard NetNewsWire themes, though third-party NetNewsWire themes won't style AO3-specific preface blocks unless updated for Nectar's CSS hooks.

Community NetNewsWire theme collections:
- [PaiJi/NetNewsWire-themes-collection](https://github.com/PaiJi/NetNewsWire-themes-collection)
- [shannonkay.com/themes](https://www.shannonkay.com/themes/)
- [rexarski/netnewswire-themes](https://github.com/rexarski/netnewswire-themes/)
- [MiaoYan-NetNewsWire-Theme](https://github.com/tw93/MiaoYan-NetNewsWire-Theme)

## AO3 Site Skins vs. Nectar Themes

AO3 site skins are **not** directly compatible with Nectar — they target AO3's web DOM and must be adapted to `.nnwtheme` (`template.html` + `stylesheet.css` + `Info.plist`).

## Creating a Theme

For bundle structure, required keys, CSS tokens (`--nnw-*`), and AO3 preface variables, see `docs/creating-a-theme.md` and `docs/nnwtheme-format.md` in the main repository.

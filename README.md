# wup-homebrew-apps

The catalogue of [wup-homebrew](https://github.com/ravensclawx/wup-homebrew)'s App Store and Software Update on the
Wii U GamePad, served by GitHub Pages at `https://ravensclawx.github.io/wup-homebrew-apps`.

In the format of the Homebrew App Store's [libget](https://github.com/fortheusers/libget): `repo.json` lists the
packages, `zips/<name>.zip` holds each one's files (MD5 in `repo.json`), `packages/<name>/icon.png` its icon.

Generated, not edited: in wup-homebrew, `python3 wup-menu/tools/mkrepo.py`, then copy `wup-menu/build/repo/` here.

The apps' sources: the Homebrew Menu, App Store and Software Update in [wup-homebrew](https://github.com/ravensclawx/wup-homebrew);
[RetroArch](https://github.com/ravensclawx/wup-retroarch), [melonDS](https://github.com/ravensclawx/wup-melonds), [Azahar](https://github.com/ravensclawx/wup-azahar), [Cemu](https://github.com/ravensclawx/wup-cemu), [DOOM](https://github.com/ravensclawx/wup-doom) and [Amiibo Manager](https://github.com/ravensclawx/wup-amiibo-manager) in their own repositories (each package's `url` in `repo.json`).

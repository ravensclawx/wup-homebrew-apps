# wup-homebrew-apps

The catalogue of [wup-homebrew](https://github.com/ravensclawx/wup-homebrew)'s App Store on the Wii U GamePad, served by GitHub Pages at `https://ravensclawx.github.io/wup-homebrew-apps`.

In the format of the Homebrew App Store's [libget](https://github.com/fortheusers/libget): `repo.json` lists the
packages, `zips/<name>.zip` holds each one's files (MD5 in `repo.json`), `packages/<name>/icon.png` its icon.

Generated, not edited: in wup-homebrew, `python3 menu/tools/mkrepo.py`, then copy `menu/build/repo/` here.

The apps' sources: [RetroArch](https://github.com/ravensclawx/wup-retroarch), [DOOM](https://github.com/ravensclawx/wup-doom) and [Moonlight](https://github.com/ravensclawx/wup-moonlight), in their own
repositories (each package's `url` in `repo.json`).

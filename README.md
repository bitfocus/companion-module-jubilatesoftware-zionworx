# companion-module-jubilatesoftware-zionworx

A [Bitfocus Companion](https://bitfocus.io/companion) module for ZionWorx 5, the church presentation software from
Jubilate Software. It controls slides, playlist items, the output mode (Logo, Blank, Hide Text, Go Live), Live
Camera, media and volume, and lights buttons from what ZionWorx is showing.

It talks to ZionWorx over its HTTP control API (v1) on the local network, with an API client token made in
ZionWorx's Web Remote window. Setup, presets, actions, feedbacks and variables are described in
[HELP.md](./companion/HELP.md).

## Requirements

- ZionWorx 5 Beta 7 (5.0.0.7) or later
- Companion 5.0 or later

## Developing

Running `yarn` installs everything needed. Then:

- `yarn build` builds the module once, enough for Companion to load it from its developer modules folder.
- `yarn dev` rebuilds on every change.
- `yarn lint` checks the code.
- `yarn package` builds the `.tgz` that Companion installs with Modules → Import module package.

## Issues

Report problems and requests in this repository's
[issues](https://github.com/bitfocus/companion-module-jubilatesoftware-zionworx/issues).

## Licence

MIT, see [LICENSE](./LICENSE).

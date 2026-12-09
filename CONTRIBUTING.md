# Contributing to saule-wm

Bug reports, ideas and pull requests are welcome. For anything large,
open an issue first, so nobody spends time on a change that does not fit.

saule-wm is one of the three repositories Saule Linux is built from. The
whole guide, for all three (reporting a bug, building and testing, what a
pull request shows), is saule-linux's
[CONTRIBUTING.md](https://github.com/lauriszz123/saule-linux/blob/main/CONTRIBUTING.md).
What it comes to here:

- `saule check` is clean, here and in `api/` when it changed.
- It was tried: nested on a desktop (`saule run .`, the apps from
  `make apps` in saule-linux), and in QEMU for anything about the
  system, a tablet or a touchscreen (`scripts/qemu-netbook.sh --tablet`
  in saule-linux). The pull request says what was done and what was
  seen.
- A change to `api/` is one the apps see: the pull request says so, and
  the apps' side goes to saule-linux-apps as a pull request of its own.
- Pull requests go against `main`.

## Signing off

Every commit is signed off under the
[Developer Certificate of Origin](https://developercertificate.org/): a
`Signed-off-by:` line with the author's name and email, which
`git commit -s` adds. It says the author wrote the change, or has the
right to hand it in, and that it goes in under this project's license.
A pull request with a commit that is not signed off is not merged.

## License

A contribution is licensed under the
[GNU General Public License, version 3](LICENSE), as the rest of the
project is. Everyone taking part is expected to follow the
[Code of Conduct](https://github.com/lauriszz123/saule/blob/main/CODE_OF_CONDUCT.md)
of the Saule project.

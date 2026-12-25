# Kiely OS packages

The online repository for **Kiely OS**, a lightweight Linux distro with OpenRC. Its package manager is called `chef`: you *cook* a package to install it and *eat* it to remove it.

More than 3,200 packages, among them KDE Plasma, GNOME, XFCE, Cinnamon, MATE, LXQt, i3, Sway, Steam, Flatpak, MuseScore and the NVIDIA driver.

## Using it

Put this line in `/etc/chef/repos` (one line):

```
kiely = https://raw.githubusercontent.com/marcusxryanxtylerxjohn/kiely-repo/main 9a35a7835ca6be111c57e8d41ba2da58d338b028d552ead6473e19675493369d
```

Then:

```
chef sync          # fetch the list of packages
chef up            # update everything
chef cook btop     # install something
chef eat btop      # remove it again
```

## How it works

- `MENU` lists every package with its checksum. It is signed, and `chef` refuses a list or a package that doesn't match the key above.
- The packages themselves are in the [releases](../../releases), split into groups because GitHub allows 1000 files in each.
- They are built for x86_64 and need the Kiely OS base system.

## Sources and licences

Every package keeps its own licence. The package `chef-recipes` holds the recipes, which name the exact source, its checksum and the build steps. Most of them were converted from [Void Linux's recipes](https://github.com/void-linux/void-packages) (BSD 2-clause, see `COPYING.void`).

Firefox is only here as a recipe: `chef cook firefox` gets it from Mozilla and installs it unchanged.

A few packages are not free software, such as `nvidia`, `steam`, `intel-ucode` and `unrar`. They come with their makers' own terms.

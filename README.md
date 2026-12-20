# operator-iso

The live ISO of the GSM bench (amd64, Ubuntu noble), from **one command** and the packages of the PPA:
nothing is compiled.

The packages are in the apt repository of c54x.org (Ubuntu 24.04; « the PPA » below: it replaces the
Launchpad PPA `ppa:pl4ystore/ppa`, see [osmo-ppa](https://github.com/bbaranoff/osmo-ppa)).

```sh
sudo curl -fsSL https://c54x.org/git/api/packages/c54x/debian/repository.key -o /etc/apt/keyrings/c54x.asc
echo "deb [signed-by=/etc/apt/keyrings/c54x.asc] https://c54x.org/git/api/packages/c54x/debian noble main" | sudo tee /etc/apt/sources.list.d/c54x.list
sudo apt update && sudo apt install operator-iso
operator-iso check                       # the machine: tools, disk (25 GB), root
sudo operator-iso full                   # dsp | grgsm | full (default) -> ./iso/images/*.iso
sudo operator-iso dsp --sortie /srv/iso --parts   # + parts of 1900 MiB for a GitHub release
sudo operator-iso grgsm --sans-bureau      # a console only, no GNOME, no osmo-gtk
operator-iso --dry-run                   # the steps, nothing is done
osmo-build-iso ...                       # the same command (exec operator-iso), under the name of osmo-operator's build-iso.sh
```

By default the ISO has a desktop: GNOME (`ubuntu-desktop-minimal`, without firefox and snapd), the live user
logged in, the bench's window **osmo-gtk** in the menu with every tool it runs (`operator-tools`: the
commands `osmo-<name>`). `--sans-bureau`: a console only. `ISO_PAQUETS`, `MODULES`: other packages, other
modules of the build module.

| profile | metapackage in the ISO |
|---|---|
| `dsp` | `operator-dsp`: the bench with the emulated C54x DSP |
| `grgsm` | `operator-grgsm`: the gr-gsm layer 1, no DSP |
| `full` | `operator-full`: both, and every module of the PPA |

## How

`operator-iso` checks the machine, then calls **`operator-full iso PROFILE`**
([operator-full](https://github.com/bbaranoff/operator-full)), which runs the build module's
`compile.sh CIBLE=iso` ([build](https://github.com/bbaranoff/build): debootstrap, the profile's metapackage
from the PPA in the chroot, casper, GRUB, Plymouth's « operator » theme). Then it writes `SHA256SUMS`.

The `operator-full` command: the one in the `PATH` (package `operator-dsp`), else `$OPERATOR_FULL`, else a
clone of operator-full in `~/.cache/operator-iso`. The build machine does not need the bench: the package
`operator-iso` only brings the tools (debootstrap, squashfs-tools, xorriso, GRUB, mtools, Pillow).

Try it: `qemu-system-x86_64 -cdrom iso/images/<iso> -m 8G -enable-kvm -cpu host -smp 4`.

## CI

`.github/workflows/operator-iso.yml`: at each push the command checked (shellcheck, dry runs) and the package
built; by hand (`gh workflow run operator-iso -f profil=dsp`) the ISO itself, kept as an artifact.

`.github/workflows/release.yml`: a tag `v*` builds the three ISOs (dsp, grgsm, full) and attaches them to the
release of that tag, in parts of 1900 MiB with `SHA256SUMS-<profile>` (`v0.*`: a prerelease).
`cat operator-full-*.iso.part-* > operator-full.iso && sha256sum -c SHA256SUMS-full`.

The arm64 SD images: [operator-arm](https://github.com/bbaranoff/operator-arm).

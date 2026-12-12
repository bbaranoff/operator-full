# operator-full

The GSM bench, from one command: **install** it (the metapackages `operator-dsp`,
`operator-grgsm`, `operator-full`), **choose its tools one by one**, **run it**.

```sh
sudo add-apt-repository -y ppa:pl4ystore/ppa && sudo apt install operator-full
sudo apt install operator-ppa                # or: every package of the PPA
operator-full status                         # each module of the core: installed, version, PPA or built here

operator-full tools                          # every tool: selected, installed, which module holds it
sudo operator-full tools select osmo-panel osmo-reglages
sudo operator-full tools deselect osmo-panel
sudo operator-full tools apply               # the selection of /etc/operator-full/tools, on a new machine
sudo operator-full tools all                 # every tool (the metapackage operator-tools)

operator-full start [ti|free|grgsm]          # interface, osmocom, pbx, then the phone (osmo-all)
operator-full ps | attach | stop | restart

sudo operator-iso [dsp|grgsm|full]           # the live ISO        (operator-iso: operator-full iso)
sudo operator-arm [dsp|grgsm|full] --board B # an arm64 SD image   (operator-arm: operator-full arm)
operator-docker [dsp|grgsm|full]             # a Docker image      (operator-docker: operator-full docker)
```

## What is where

| | |
|---|---|
| `operator-full` | the command (also `operator-dsp`, `operator-grgsm`: the name says which metapackage) |
| `CORE` | the modules of the core, one per line; the same list as the Depends of `operator-dsp` (`assemble.sh` checks it) |
| `debian/` | the metapackages. `operator-dsp`: exactly what `interface`, `osmocom`, `pbx`, `dspcon`, `qosmocon`, `mobile` need, plus `osmo-all` (the orchestration). `operator-grgsm`: without the DSP, with gr-gsm. `operator-full`: both. `operator-ppa`: every package of the PPA (operator-full, osmo-gtk, operator-tools, the osmo-banc-* modules, the earlier metapackages, demo) |
| `assemble.sh DEST` | the source tree for the PPA; the Build-Depends are the union of the core's (`OSMO_PPA`: osmo-ppa's tree, else a clone) |
| `MIGRATION.md` | where each part of osmo-operator went |
| [operator-iso](https://github.com/bbaranoff/operator-iso), [operator-arm](https://github.com/bbaranoff/operator-arm), [operator-docker](https://github.com/bbaranoff/operator-docker) | the images: each checks the build machine, calls `operator-full iso` / `arm` / `docker` (the build module's `CIBLE=iso` / `arm` / `docker`); their workflows build the images. Also under the old names: `osmo-build-iso`, `osmo-build-arm`, `osmo-build-docker` |

## The tools

Each tool of osmo-operator is a package, `operator-tool-<name>`
([operator-tools](https://github.com/bbaranoff/operator-tools)): a tool held by a module depends on
that module's package; the others are in operator-tools itself. The selection is a dependency
choice: `operator-full` (the metapackage) depends on `operator-tools`, so the full bench, and the ISO of
profile `full`, have every tool, each a command `osmo-<name>` in `/usr/bin`, and everything the osmo-gtk
window runs. `operator-full tools select` writes `/etc/operator-full/tools` and installs those packages,
nothing else. Copy that file to another machine and `operator-full tools apply` gives it the same tools.

Taken out of [osmo-ppa](https://github.com/bbaranoff/osmo-ppa) (`operator-full/`, history kept) on 2026-12-11.

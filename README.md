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
```

## What is where

| | |
|---|---|
| `operator-full` | the command (also `operator-dsp`, `operator-grgsm`: the name says which metapackage) |
| `CORE` | the modules of the core, one per line; the same list as the Depends of `operator-dsp` (`assemble.sh` checks it) |
| `debian/` | the metapackages. `operator-dsp`: exactly what `interface`, `osmocom`, `pbx`, `dspcon`, `qosmocon`, `mobile` need, plus `osmo-all` (the orchestration). `operator-grgsm`: without the DSP, with gr-gsm. `operator-full`: both. `operator-ppa`: every package of the PPA (operator-full, osmo-gtk, operator-tools, the osmo-banc-* modules, the earlier metapackages, demo) |
| `assemble.sh DEST` | the source tree for the PPA; the Build-Depends are the union of the core's (`OSMO_PPA`: osmo-ppa's tree, else a clone) |
| `MIGRATION.md` | where each part of osmo-operator went |

## The tools

Each tool of osmo-operator is a package, `operator-tool-<name>`
([operator-tools](https://github.com/bbaranoff/operator-tools)): a tool held by a module depends on
that module's package; the others are in operator-tools itself. The selection is a dependency
choice: `operator-full tools select` writes `/etc/operator-full/tools` and installs those packages,
nothing else. Copy that file to another machine and `operator-full tools apply` gives it the same tools.

Taken out of [osmo-ppa](https://github.com/bbaranoff/osmo-ppa) (`operator-full/`, history kept) on 2026-12-11.

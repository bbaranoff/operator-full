# Migration d'osmo-operator vers des paquets indépendants

Les méta-paquets de cette migration (source `operator-full`, 2026-12-07) :

| paquet | ce qu'il installe |
|---|---|
| `operator-dsp` | exactement ce qu'il faut pour `interface`, `osmocom`, `pbx`, `dspcon`, `qosmocon`, `mobile` (BTS et SIP), tout en `Depends` |
| `operator-grgsm` | la même chose sans `c54x-exe`, plus gr-gsm, grgsm-exe, GNU Radio, gr-osmosdr |
| `operator-full` | `operator-dsp` + `operator-grgsm`, rien d'autre |
| `osmo-operator-full` | l'ancien nom, supprimé : `operator-dsp` le retire (Conflicts/Replaces) |

Un module migré, c'est une ligne de plus dans `CORE` et dans les `Depends` d'`operator-dsp`
(`assemble.sh` vérifie que les deux disent la même chose).

**État** : *migré* = paquet indépendant du PPA **et** dépendance d'`operator-dsp` ;
*à migrer* = pas encore dedans.

## Le cœur (les modules d'operator-dsp)

| module | dépôt | paquet | état |
|---|---|---|---|
| operator | [github.com/bbaranoff/operator](https://github.com/bbaranoff/operator) | osmo-banc-operator | migré |
| pbx | [github.com/bbaranoff/pbx](https://github.com/bbaranoff/pbx) | osmo-banc-pbx | migré |
| interface | [github.com/bbaranoff/interface](https://github.com/bbaranoff/interface) | osmo-banc-interface | migré |
| osmocom-bb | `osmo-ppa/osmocom-bb` (OsmocomBB à un commit épinglé) | osmocom-bb-host | migré |
| qosmo | `osmo-ppa/qosmo` ([qosmo](https://github.com/bbaranoff/qosmo) à un commit épinglé) | qosmo | migré |
| c54x | `osmo-ppa/c54x` ([c54x_exe](https://github.com/bbaranoff/c54x_exe) à un commit épinglé) | c54x-exe | migré |

Sont aussi dans les `Depends` d'`operator-dsp`, sans être des modules du banc : `osmo-banc-repo` (le
dépôt d'Osmocom et sa clé), les services d'Osmocom `osmo-stp`, `osmo-hlr`, `osmo-mgw`, `osmo-msc`,
`osmo-bsc`, `osmo-bts-trx`, `osmo-sip-connector`, et d'Ubuntu `asterisk`, `pulseaudio-utils` (le son
d'un appel), `telnet` ou `socat` (les abonnés s'écrivent dans le HLR par son VTY). Pas dedans, parce
que ces six commandes s'en passent : le GPRS (`osmo-ggsn`, `osmo-sgsn`, `osmo-pcu`), `tmux`.

## Les modules logiques sortis d'osmo-operator (2026-12-07)

26 dépôts `github.com/bbaranoff/<module>`, paquet `osmo-banc-<module>`, installé dans
`/opt/GSM/<module>`, envoyés au PPA par `ppa.sh --modules` : `4g`, `build`, `capture`, `ciphering`, `desktop`, `doc`, `dongle`, `fft`, `fleet`, `gapk`, `gprs`, `ism`, `lora-link`, `magnetite`, `node`, `ofono`, `perf`, `rescue`, `scheduler`, `security`, `sim`, `sms`, `ss7`, `transceiver`, `wan`, `wireguard`.

**État : sortis, pas recâblés.** Leurs fichiers sont ceux d'osmo-operator (`ac030f6`), aux mêmes
chemins : les scripts attendent encore l'arbre d'osmo-operator. Aucun n'est une dépendance
d'`operator-dsp` ; tous sont dans les `Depends` d'`operator-full`. `build/modules-install deb|source` les installe.

**Leurs outils sont des commandes** (2026-12-12) : chaque outil d'osmo-operator, et tout ce que lance la fenêtre
osmo-gtk (les vérifications de `ss7/checks`, `start.sh`, `launch.sh` de scheduler…), est un paquet
`operator-tool-<nom>` d'[operator-tools](https://github.com/bbaranoff/operator-tools) qui met `osmo-<nom>` dans
`/usr/bin`. `operator-full` dépend d'`operator-tools` et d'`osmo-gtk` : l'ISO du profil `full` les a.

## Le reste d'osmo-operator

Seulement les modules que ce dépôt nomme déjà (README, commentaires de `ppa.sh`).

| module | dépôt | paquet | état |
|---|---|---|---|
| gr-gsm | `osmo-ppa/gr-gsm` (bkerler/gr-gsm à un commit épinglé) | gr-gsm | migré (`operator-grgsm`) |
| grgsm_exe | `osmo-ppa/c54x` ([grgsm_exe](https://github.com/bbaranoff/grgsm_exe) à un commit épinglé) | grgsm-exe | migré (`operator-grgsm`) |
| la commande osmo-all | `osmo-ppa/osmo-all` | osmo-all, osmo-dsp, osmo-grgsm | migré (`operator-dsp`, `operator-full`) |
| osmo-gtk | [github.com/bbaranoff/osmo-gtk](https://github.com/bbaranoff/osmo-gtk) | osmo-gtk | migré (`operator-full`) ; ses outils : operator-tools |
| pmos | [github.com/bbaranoff/pmos](https://github.com/bbaranoff/pmos) (son `debian/`, non envoyé au PPA) | - | à migrer |
| calamares | [github.com/bbaranoff/calamares](https://github.com/bbaranoff/calamares) (son `debian/`, non envoyé au PPA) | - | à migrer |
| addition | [github.com/bbaranoff/addition](https://github.com/bbaranoff/addition) (son `debian/`, non envoyé au PPA) | - | à migrer |
| firmware | [github.com/bbaranoff/firmware](https://github.com/bbaranoff/firmware) (dans aucun paquet : `qosmocon --dl-l1-web`) | - | à migrer |
| build-iso.sh, iso_modules/ | [github.com/bbaranoff/operator-iso](https://github.com/bbaranoff/operator-iso) (`operator-full iso`, le `CIBLE=iso` de build) | operator-iso | à envoyer au PPA |
| armbian/ | [github.com/bbaranoff/operator-arm](https://github.com/bbaranoff/operator-arm) (`operator-full arm`, le `CIBLE=arm` de build) | operator-arm | à envoyer au PPA |
| Dockerfile, build.sh, make-docker-image.sh | [github.com/bbaranoff/operator-docker](https://github.com/bbaranoff/operator-docker) (`operator-full docker`, le `CIBLE=docker` de build) | operator-docker | à envoyer au PPA |

Les anciens dépôts `no_rf` et `scripts` ne sont plus des modules : le README les dit repris
par interface (la commande `no_rf` y est) et répartis dans les autres.

## Critère de fin

« apt install operator-full sur une Ubuntu 24.04 vierge donne le même banc que
l'installation actuelle d'osmo-operator, vérifié par le workflow install ».

Le workflow : `gh workflow run install -R bbaranoff/osmo-ppa -f package=operator-full`.

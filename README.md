# SWOS United V4

SWOS United for the Vampire V4 (Apollo 68080, SAGA) – updates for the game's own updater.

**Current version: see `update/amiga-v4-index.json`.** The first release is 1.0 (28 December 2026); each update
counts on from there: 1.01, 1.02, ...

This repository holds no code of its own:

- `update/amiga-v4-index.json` – every V4 build, with the SWOS United online version (NETPLAY_COMPAT) it plays
- `update/amiga-v4-<serial>.json` – one build's file list
- `update/<sha256>.gz` – the files themselves, packed, named by their content
- `source/SWOSUnited_V4_source.bundle` – the V4 port's source (GPL-3.0): a git bundle on top of
  [SWOS United](https://github.com/SWOS-United/SWOS-United)

SWOS United V4 asks for it at start: it reads which online version SWOS United's PC players have and
offers the V4 build that plays with them (UPDATE NOW / LATER on the main menu).

Only files from SWOS United's own repository and the V4 build are here – never the data made from
the original Sensible World of Soccer, which every player makes from his own copy.

## Source

    git clone https://github.com/SWOS-United/SWOS-United.git suv4
    cd suv4
    git fetch <path>/source/SWOSUnited_V4_source.bundle refs/heads/v4:v4
    git checkout v4
    # build: v4/tools/v4_autobuild.sh (Bartman's m68k-amiga-elf gcc, make -f Makefile.v4)

---

**Deutsch:** SWOS United für die Vampire V4. Hier liegen nur die fertigen Update-Pakete, die SWOS United V4
beim Start selbst lädt (passend zur Online-Version der PC-Spieler), und der Quellcode der V4-Fassung
(GPL-3.0) als git-Bundle.

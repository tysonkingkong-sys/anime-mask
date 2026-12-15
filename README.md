# Anime Mask

By yuhframer.

AI background removal and a Roto Brush-style brush for anime clips in Adobe After Effects: a dockable panel
(`Anime Mask.jsx`) with a Python engine (`anime_mask_engine.py`).

This repository holds the published versions as **releases**. Each release has:

- `anime_mask_panel.jsx`: the panel (installed as `Anime Mask.jsx`)
- `anime_mask_engine.py`: the engine
- `anime_mask_update.py`: the updater the panel uses
- `manifest.json`: versions, notes, and the size and SHA-256 of each file

## First install

Copy the three files from the latest release into
`<After Effects>\Support Files\Scripts\ScriptUI Panels`, renaming `anime_mask_panel.jsx` to `Anime Mask.jsx`,
then restart After Effects and open **Window > Anime Mask.jsx**. The engine needs Python with its packages
installed (see the panel's Help).

## Updates

After that, **Settings > Updates** in the panel checks this repository, and **Install Update** downloads the
newest release, checks every file against the manifest, and installs it into `%APPDATA%\AnimeMask\app`
(the panel After Effects loads runs the newer copy from there). Close and reopen the panel to use it.

## Update log

What changed in each version is in [CHANGELOG.md](CHANGELOG.md), newest first. From panel 2.20 the panel also
shows the new entries the first time it opens after an update, and the whole log under
**Settings > Updates > Update Log**.

## Licence

Anime Mask is free software under the [GNU General Public License version 3](LICENSE), with two additional
terms under its section 7, written at the top of each file: keep the credit "Anime Mask by yuhframer" with a
link to this page in every copy and in every work based on the code (and wherever such a work lists its credits),
and don't present the code, or a work based on it, as your own.

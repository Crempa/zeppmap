# zeppmap

[Česky](README.md) · **English**

Hiking marks, cycle routes and cable cars in the offline map of Amazfit watches with Zepp OS.

> [!WARNING]
> **Unofficial tool, use it at your own risk.** zeppmap is not affiliated with Zepp Health or the Amazfit brand in any way. It writes files on the watch; it backs up every file it overwrites and verifies every tile it uploads, but the author accepts no liability for any damage to the watch, your data or anything else. The software is provided as is, without any warranty (see the [license](LICENSE)).

<p align="center">
  <img src="docs/img/hodinky.webp" width="420" alt="Amazfit Balance 3 Ti showing a map of the Krkonoše mountains near Černý Důl: hiking marks, cycle routes and contour lines at the 500 m scale">
</p>
<p align="center"><sub>Amazfit Balance 3 Ti, Černý Důl in the Krkonoše mountains, 500 m scale</sub></p>

## What it does

- **Adds marked routes to the watch map:** hiking trails in the colours of their marks, educational trails, cycle routes with their numbers, alpine trails with their numbers, and cable cars.
- **The marks show during any activity**, at scales from 8 m to 1.5 km. They are switched on and off with the watch's contour lines toggle.
- **The official map stays.** Zepp's base map and contour lines remain visible; the tool keeps the original tiles and can put them back at any time.
- **The data comes from [OpenStreetMap](https://www.openstreetmap.org)**, free and without registration. It is refreshed with a single command.
- **No phone and no Gadgetbridge needed:** everything runs from a computer, over Bluetooth and the watch's own Wi‑Fi hotspot.

## How it works

The Zepp app downloads the official map to the watch. zeppmap connects to the watch, finds out which area it covers and downloads the marked routes for that area from OpenStreetMap. It draws them into map tiles, merges those with Zepp's original contour lines and uploads them back to the watch. The watch then draws the marks as part of the contour layer.

The `sync` command does all of this. Run it after downloading a new area in the Zepp app, or now and then to pick up route changes.

### Which marks are drawn

The tool was built for the Czech marking system of the Czech Tourist Club (KČT): a coloured stripe between two white ones, in red, blue, green or yellow. Polish trails use the same system plus black, and are drawn too. In Austria, Bavaria and Italy, where nearly every trail has the same red-white-red mark (red-white for the Italian CAI), the trails are drawn red with their number in the label. Hiking routes with other symbols, such as pilgrim ways or local loops, are not drawn. Cycle routes are drawn everywhere OpenStreetMap has them.

## What it has been tested on

| | |
|---|---|
| **Watch** | Amazfit Balance 3 Ti |
| **Computer** | MacBook with Apple M4, macOS 26.7 |
| **Software** | Python 3.9, Java (OpenJDK from Homebrew), mkgmap r4924 |
| **Area** | the whole Czech Republic and surroundings (2,048 tiles), checked on the watch around Pardubice and in the Krkonoše mountains |
| **Tested** | KČT marks, Polish marks, educational trails, cycle routes, contour lines, display during an ordinary activity |

It will probably work on other Amazfit watches with Zepp OS and offline maps (for example Balance 2 or T‑Rex 3), but nobody has tried yet. If you do, please let us know in the [issues](https://github.com/Crempa/zeppmap/issues).

## What you need

- **An Amazfit watch with offline maps**, paired with the Zepp app. In the app, download the map of the area where you want the marks, including the contour lines.
- **A computer with Bluetooth and Wi‑Fi.** It has been tested on a Mac, and the guide below is for a Mac. Windows and Linux are supported, but nobody has tried them with a real watch yet (see the [FAQ](#faq)).
- **The watch's auth key.** You get it once; see below.
- **Disk space:** about 1.7 GB for the whole Czech Republic (downloaded routes, backups of the contour tiles and the built tiles), proportionally less for a smaller area.

## Step-by-step setup

If you leave the installation to an AI assistant (Claude Code, Codex and the like), give it the link to this repository. The instructions for assistants are in [AGENTS.md](AGENTS.md). Do not paste the auth key into the chat, though; save it to the file yourself (step 3).

Type the commands in the Terminal app.

**1. Download the project.**

```bash
git clone https://github.com/Crempa/zeppmap.git && cd zeppmap
```

If your Mac does not know the `git` command, it offers to install the developer tools; confirm and run the command again.

**2. Install what the tool needs.** Python with its libraries:

```bash
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
```

Java (via [Homebrew](https://brew.sh)):

```bash
brew install openjdk
```

And [mkgmap](https://www.mkgmap.org.uk), which draws the map tiles:

```bash
mkdir -p tools && curl -fL -o tools/mkgmap.zip https://www.mkgmap.org.uk/download/mkgmap-r4924.zip && unzip -q tools/mkgmap.zip -d tools && rm tools/mkgmap.zip
```

**3. Get the auth key.** The watch only accepts commands signed with its secret key, which the Zepp app knows. The [huami-token](https://codeberg.org/argrento/huami-token) script retrieves it from your Zepp account; follow its instructions. In its output, find the *auth key* entry for your watch (32 characters). Copy it and save it:

```bash
pbpaste > ~/.zeppmap-key && chmod 600 ~/.zeppmap-key
```

The key gives access to your watch, so do not share it with anyone. Keep the watch paired in the Zepp app; after unpairing and pairing again, the key stops working and you have to get a new one.

**4. Check that everything is ready.**

```bash
.venv/bin/python -m zeppmap check
```

On the first run, macOS asks whether Terminal may use Bluetooth; allow it.

**5. Try the connection to the watch.** Turn Bluetooth off on your phone (the watch keeps only one connection), wake up the watch display and run:

```bash
.venv/bin/python -m zeppmap services
```

If it prints "Authenticated" and "yes" for Wi‑Fi hotspot, FTP server and maps, the connection works.

**6. Upload the marks.** First as a dry run: it reads the original contour tiles from the watch, downloads the routes, builds the tiles and lists what it would upload, but writes nothing to the watch. For a large area this step already takes most of the time of the first run (about an hour for the whole Czech Republic); the real `sync` afterwards only uploads the finished tiles.

```bash
caffeinate -i .venv/bin/python -m zeppmap sync --dry-run
```

And then for real:

```bash
caffeinate -i .venv/bin/python -m zeppmap sync
```

While it runs, the Mac leaves your usual Wi‑Fi for a while to join the watch hotspot, then returns by itself. `caffeinate` only keeps the Mac from going to sleep.

**7. Turn the marks on in the watch.** Close and reopen the map, turn on contour lines in its settings and leave the ski layer off.

**8. Give the watch back to your phone.** macOS keeps the watch connected after use. Turn Bluetooth off on the Mac, turn it on on the phone, and once the watch has connected, turn it on again on the Mac.

## Usage

**When to run `sync`:** after downloading a new area in the Zepp app, after a map update (which may overwrite the marks) and now and then to pick up route changes. It uploads only the tiles that changed.

**How long it takes:** the first run for the whole Czech Republic took over an hour: about half an hour to download the routes, 9 minutes to read the original contour tiles from the watch, 20 minutes to build the tiles and 14 minutes to upload and verify 396 MB. Later runs are much shorter. An interrupted run can simply be started again; it continues where it stopped.

**How to turn the marks off:** with the contour lines toggle in the map settings on the watch.

**How to restore the original state:** Zepp's original contour tiles are kept in the `zepp-contours` folder. Do not delete this folder. This puts them back into the watch:

```bash
.venv/bin/python -m zeppmap push zepp-contours --layer ctl
```

## What the lines mean

| On the watch | Meaning |
|---|---|
| solid red, blue, green | hiking mark of that colour; red is also the alpine red-white-red mark, with the trail number |
| orange with a yellow edge | yellow hiking mark (the watch cannot draw a pure yellow line) |
| black with a yellow edge | black mark (Polish trails) |
| green with white dashes | educational trail |
| red with white dashes | cycle route, with the route number in the label |
| thin ochre with purple ticks | cable car, with its name in the label |

Where several marks run along one path, they are drawn side by side. At scales of 2 km and more, the watch does not draw the marks; this is decided by the firmware.

If a mark is missing somewhere or runs differently, that is in the OpenStreetMap data. It can be fixed there, and after the next `sync --refresh` the fix shows on the watch too.

## Good to know

- **Your own risk.** The tool is unofficial and the author accepts no liability (see the warning at the top). Before overwriting anything on the watch it makes a backup, and it verifies every tile it uploads.
- **One connection.** The watch cannot talk to the phone and the computer at the same time. Bluetooth on the phone must be off while the tool works.
- **Map updates** in the Zepp app may overwrite the tiles with marks. Just run `sync` again.
- **The ski layer** is not related to the marks. If you used `sync --layer ski` before, keep the ski layer off, otherwise the marks are drawn twice.
- **Public servers.** Routes are downloaded from the public Overpass service. The whole Czech Republic is about 0.9 GB of data; please do not run `sync --refresh` more often than needed.

## FAQ

**Does it work on Windows or Linux?** It should, but nobody has tried it on a real Windows or Linux computer with a watch yet; it is only verified by automated tests. With a watch, it has only been tried on a Mac. Bluetooth (the bleak library), FTP and tile drawing work the same on all three systems. Only joining the watch's Wi‑Fi hotspot differs: on Linux it is done by NetworkManager (`nmcli`), on Windows by `netsh` with a temporary network profile that the tool removes after the transfer. If the computer does not join the hotspot by itself, add `--manual-wifi` to the command (for example `sync --manual-wifi`). The tool then prints the name and password of the watch network, you join it yourself, and it continues as soon as it sees the watch. Installation differs from the Mac guide: install Java from your system's packages (on Windows, for example, from [adoptium.net](https://adoptium.net)), on Windows type `.venv\Scripts\python` instead of `.venv/bin/python`, and the `caffeinate` command exists only on a Mac. The `check` command lists what is missing. If you try it, please let us know in the [issues](https://github.com/Crempa/zeppmap/issues), whether it worked or not.

**Does it work on my watch?** It has been tested on a Balance 3 Ti. The watch needs offline maps and Zepp OS. The `services` command from step 5 checks the connection without writing anything to the watch.

**Will I lose the official map?** No. The base map does not change, and the contour lines stay as they were, just with the marks added. The original contour tiles can be put back at any time (see [Usage](#usage)).

**Do I need an account or to pay for anything?** No. Apart from the Zepp account you already have for the watch, you need nothing else.

**Why are the marks not shown when zoomed out to 2 km and more?** The watch does not draw this layer from 2 km on. The tool cannot work around that.

## More documentation

The detailed documentation is in Czech for now:

- [Technical details](docs/technicke-detaily.md): how `sync` works, all commands and options, troubleshooting, project structure.
- [What we know about the watch](docs/poznatky-o-hodinkach.md): how the watch stores and draws maps, results of the swatch tests.
- [AGENTS.md](AGENTS.md): instructions for AI assistants (in English).

## License and credits

zeppmap is free software under the [GNU AGPL v3 or later](LICENSE).

- The communication with the watch is ported from [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) (AGPL v3 or later).
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL license.
- Tiles are drawn by [mkgmap](https://www.mkgmap.org.uk) (GPL), which is downloaded separately.
- The auth key is obtained with [huami-token](https://codeberg.org/argrento/huami-token).

Amazfit and Zepp are trademarks of Zepp Health. This project is not affiliated with it.

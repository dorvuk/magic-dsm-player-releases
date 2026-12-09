# Install Magic DSM Player on Ubuntu

## Supported systems

Starting with **0.2.5**, one managed installer supports **Ubuntu Desktop 22.04
through 26.04, Intel/AMD 64-bit (`amd64`)**. Release checks exercise that same
package on Ubuntu 22.04, 24.04 and 26.04 LTS. These are the tested support
targets; interim releases are not separately validated. A graphical desktop session and working
Ubuntu graphics drivers are required. ARM and Ubuntu versions newer than the
declared range need a separately tested release.

The player bundles its application and media libraries. Ubuntu supplies GTK,
GLib, core libraries, graphics/display drivers and audio interfaces. You do not need Flutter,
a source checkout, a separate Java installation or an Adoptium repository.

**Use the `.deb` for permanent kiosks.** It installs desktop-login autostart,
the managed launcher, signed automatic updates and rollback. Installing it in
Terminal provides the same managed setup as a successful graphical installation.
The manually extracted `.tar.gz` runs the application but does not install those
managed features.

## 1. Download and verify

Open [the latest release](https://github.com/dorvuk/magic-dsm-player-releases/releases/latest).
For version `0.2.7`, download:

- **Installer:** `dsm-player-0.2.7-ubuntu-amd64.deb`.
- **Checksums:** `SHA256SUMS` from the same release.
- **Optional manual bundle:** `dsm-player-linux-0.2.7-ubuntu-amd64.tar.gz`.

Substitute the release version when downloading a newer release. The installer
is the same for 22.04, 24.04 and 26.04. Archives with `ubuntu22.04` or `ubuntu24.04`
in their names are compatibility downloads for existing automatic updaters;
new installations should use the files above. GitHub's automatic **Source code
(tar.gz)** download is not an application bundle.

Open Terminal with **Ctrl+Alt+T** and check the machine:

```bash
cat /etc/os-release
dpkg --print-architecture
```

Expect Ubuntu within the supported range and architecture `amd64`. Enter your
download folder (adjust the folder if you saved elsewhere) and check the file:

```bash
cd "$HOME/Downloads"
sha256sum --check --ignore-missing SHA256SUMS
```

The exact file you will use must show **OK**. Stop and download it again if it
shows **FAILED**, or if no downloaded file is checked.

## 2. Install the `.deb` (recommended)

Close the Apps/App Center installation window if it keeps loading, then run:

```bash
cd "$HOME/Downloads"
sudo apt update
sudo apt install ./dsm-player-0.2.7-ubuntu-amd64.deb
```

Use your exact downloaded filename and keep `./` before it. Enter your Ubuntu
password when prompted; characters are not displayed. Review the package list
and confirm. APT installs the player, its host graphics and audio libraries, and
the Intel and Mesa hardware video drivers from Ubuntu. Keep the standard Ubuntu
repositories, including Universe, enabled so APT can resolve these dependencies.

Verify the installation:

```bash
dpkg-query -W -f='${Status}\n${Version}\n' dsm-player
dsm-player-autostart status
```

Expect `install ok installed` and autostart `enabled`. Start **DSM Player** from
the application menu or run, **without sudo**, in the kiosk user's desktop:

```bash
dsm-player
```

Only run one copy at a time. Autostart happens after desktop login, not at the
login screen. For an unattended kiosk, enable automatic login for its user in
Ubuntu's Users settings and test a reboot.

### Automatic updates

Keep using `dsm-player` or its application-menu/autostart entry. It checks signed
releases roughly every six hours. New Ubuntu installations apply each verified
update immediately by default, with a brief player restart. Pairing and cached
content are preserved, and a failed startup rolls back. The device must be
running for this background process to operate.

On an existing kiosk, `install_hour` in `/etc/dsm-player/update.json` controls
installation. Use `-1` for immediate installation or `0`–`23` for a local
maintenance hour. Restart the launcher after changing this setting.

Existing managed 22.04 and 24.04 installations retain compatible signed update
feeds. Switching Linux users or clearing application data changes the device
profile; keep the same kiosk user when upgrading. An administrator can adjust
`/etc/dsm-player/update.json` and restart the launcher to change update settings.
The updater does not perform an Ubuntu OS upgrade.

## 3. Run the `.tar.gz` manually

Choose `dsm-player-linux-0.2.7-ubuntu-amd64.tar.gz` and verify its checksum first.
It contains `player`, `player.bin`, `lib/`, `data/`, `runtime.json` and
`version.json`. Keep these together. Apps/App Center cannot install this archive.

```bash
cd "$HOME/Downloads"
PLAYER_ARCHIVE='dsm-player-linux-0.2.7-ubuntu-amd64.tar.gz'
PLAYER_INSTALL_DIR="$HOME/Applications/${PLAYER_ARCHIVE%.tar.gz}"
mkdir -p "$PLAYER_INSTALL_DIR"
tar -xzf "$PLAYER_ARCHIVE" -C "$PLAYER_INSTALL_DIR"
cd "$PLAYER_INSTALL_DIR"
```

On a minimal desktop, install the host dependencies recorded in the verified
bundle (Python 3 is included with normal Ubuntu Desktop installations):

```bash
sudo apt update
PLAYER_DEPENDENCIES="$(python3 -c 'import json; print(", ".join(json.load(open("runtime.json"))["host_dependencies"]))')"
sudo apt satisfy "$PLAYER_DEPENDENCIES"
```

Launch **without sudo**, as the normal desktop user:

```bash
./player
```

The bundled launcher chooses the correct library paths. Do not start `player.bin`
directly. Reopen this folder and run `./player` for later manual starts. Extract
new versions into new version-specific folders. For automatic updates and
autostart, install the `.deb` instead.

## 4. Connect the player

1. Enter the HTTPS server address supplied by your DSM administrator.
2. The player displays a pairing code.
3. An Owner/Admin opens **Devices → Pair player** in that server's control panel
   and enters the code shown on the player.
4. Assign content to the device in the control panel.

The pairing code comes from the player screen; it is separate from the email
code used to sign into the control panel.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Apps/App Center keeps loading | Close its window and use the exact `sudo apt install ./FILENAME.deb` command in Terminal to see the installation error. |
| `Could not get lock` / `Waiting for cache lock` | Let Software Updater, Apps or another APT process finish, then retry. Do not delete APT/DPKG lock files. |
| `libavcodec60`, old codec packages or `temurin-…-jdk` are not installable | Check the downloaded version. Release 0.2.3 used OS-specific dependencies; use the portable managed installer from 0.2.5 or newer. |
| `No such file` / `Unsupported file` | Check `pwd` and `ls`; use the exact downloaded filename, including `./` for a local `.deb`. |
| `wrong architecture` / `Exec format error` | These Linux assets require `amd64` (Intel/AMD x86_64), not ARM. |
| A host library is missing | Use APT to install the `.deb`, or follow the archive's `apt satisfy` step. Ensure Ubuntu package repositories are enabled and `sudo apt update` succeeds. |
| `GLIBC_… not found` | Check that Ubuntu is within the declared supported range. Do not manually replace the operating system's C library. |
| `cannot open display` | Launch from the logged-in graphical desktop as its normal user, rather than a plain SSH session or with `sudo`. |

If APT specifically reports an **interrupted DPKG operation**, wait for any active
package operation to finish, then run:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
```

Review proposed removals before accepting. A repair can remove an incomplete
player installation if its dependencies remain unavailable; resolve that error
before retrying the installer.

To capture startup output, first exit the running player with **Ctrl+Shift+Q**:

```bash
dsm-player 2>&1 | tee "$HOME/dsm-player-startup.log"
```

For an archive, run `./player 2>&1 | tee "$HOME/dsm-player-startup.log"` from its
folder. **Shift+F9** toggles fullscreen/windowed mode. When asking for help,
include the Ubuntu version, architecture, exact asset filename and terminal
error. Remove pairing credentials or other private information from logs.

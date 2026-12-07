# Install Magic DSM Player on Ubuntu

Use the **`.deb` installer** for a managed kiosk: it adds the application menu
entry, desktop-login autostart, supervised startup and signed automatic updates.
The **`.tar.gz` archive** is an extracted application bundle for manual use; it
does not set up those managed features.

If the Apps/App Center installer keeps loading, close its window and use the
terminal steps below. The spinner alone does not identify the cause; APT shows
the actual installation error. Release `0.2.3` has a Java package requirement
that may need an additional repository; see [Java dependencies](#java-dependencies-in-release-023).

## 1. Choose the correct download

The player needs **Ubuntu Desktop 22.04 or 24.04, Intel/AMD 64-bit (`amd64`)**,
a logged-in graphical session, and internet access to install dependencies.
Ubuntu Server without a desktop, ARM devices and other Ubuntu versions are not
covered by these releases. You do not need the Flutter SDK or a source checkout.

Open Terminal with **Ctrl+Alt+T** and check:

```bash
grep '^VERSION_ID=' /etc/os-release
dpkg --print-architecture
```

Download one matching package and **`SHA256SUMS` from the same release** from
[the releases page](https://github.com/dorvuk/magic-dsm-player-releases/releases/latest).
The examples below use `0.2.3`; substitute the version you downloaded.

| Your Ubuntu version | Installer | Manual application bundle |
| --- | --- | --- |
| 22.04, amd64 | `dsm-player-0.2.3-ubuntu22.04-amd64.deb` | `dsm-player-linux-0.2.3-ubuntu22.04-amd64.tar.gz` |
| 24.04, amd64 | `dsm-player-0.2.3-ubuntu24.04-amd64.deb` | `dsm-player-linux-0.2.3-ubuntu24.04-amd64.tar.gz` |

Choose a file under **Assets**, not GitHub's automatically generated **Source
code (tar.gz)** download. Do not mix the 22.04 and 24.04 builds.

In Terminal, enter the download folder (change this if you saved elsewhere):

```bash
cd "$HOME/Downloads"
sha256sum --check --ignore-missing SHA256SUMS
```

The exact package/archive you will use must show **OK**. Stop and download it
again if it shows **FAILED**, or if no downloaded file is checked.

## 2. Install the `.deb` (recommended)

Use the **exact filename** for your Ubuntu version. For example, on **24.04**:

```bash
sudo apt update
sudo apt install ./dsm-player-0.2.3-ubuntu24.04-amd64.deb
```

On 22.04, replace `ubuntu24.04` with `ubuntu22.04`. Keep the `./` before the
filename so APT treats it as a local file. Enter your Ubuntu password when
prompted; characters are not displayed. Review the package list and confirm.
APT installs the dependencies as well as the player.

If APT reports a missing Temurin package, follow the next section, then retry
the same install command. Do not force installation with missing dependencies.

After installation succeeds, check:

```bash
dpkg-query -W -f='${Status}\n${Version}\n' dsm-player
dsm-player-autostart status
```

Expect `install ok installed` and autostart `enabled`. Start **DSM Player** from
the application menu, or run this **without sudo** in the kiosk user's desktop:

```bash
dsm-player
```

Autostart happens after desktop login, not at the login screen. For an unattended
kiosk, enable automatic login for its user in Ubuntu's Users settings and test a
reboot. Only run one copy of the player at a time.

### Java dependencies in release `0.2.3`

The published `0.2.3` installers declare these dependencies:

| Ubuntu build | Required package in the `.deb` |
| --- | --- |
| 22.04 | `temurin-11-jdk` |
| 24.04 | `temurin-17-jdk` |

These are Eclipse Adoptium packages, outside the standard Ubuntu repositories.
If APT reports `not installable`, `Unable to locate package`, or unmet dependencies
for one of them, follow the **Deb installation on Debian or Ubuntu** section of
[Adoptium's official instructions](https://adoptium.net/installation/linux) to
enable its APT repository. Then repeat the player install command; APT can
resolve the required Temurin package. Installing Ubuntu's OpenJDK alone does
not satisfy a `.deb` dependency named `temurin-…-jdk`.

If you prefer to use only Ubuntu repositories, use the manual archive method
below. It installs OpenJDK and supplies its library path to this release's JNI
library. This guide does not modify or replace the published release binaries.

## 3. Run the `.tar.gz` manually

The archive contains `player`, `lib/`, `data/` and `version.json` at its root.
Keep them together. It is not a package that Apps/App Center can install.

First install the runtime dependencies. The following chooses the GTK, media
and Java packages for your Ubuntu version:

```bash
sudo apt update
sudo apt install ca-certificates libegl1 libgles2 libgl1 libepoxy0 liblzma5 libx11-xcb1

PLAYER_UBUNTU="$(. /etc/os-release; printf '%s' "$VERSION_ID")"
case "$PLAYER_UBUNTU" in
  22.04) sudo apt install libgtk-3-0 libmpv1 openjdk-11-jre-headless ;;
  24.04) sudo apt install libgtk-3-0t64 libmpv2 openjdk-17-jre-headless ;;
  *) printf 'Use an Ubuntu 22.04 or 24.04 player device.\n' ;;
esac
```

From your download folder, extract into a version-specific folder. This example
is for **24.04**; use the **22.04 archive filename** on 22.04:

```bash
cd "$HOME/Downloads"
PLAYER_ARCHIVE='dsm-player-linux-0.2.3-ubuntu24.04-amd64.tar.gz'
PLAYER_INSTALL_DIR="$HOME/Applications/${PLAYER_ARCHIVE%.tar.gz}"
mkdir -p "$PLAYER_INSTALL_DIR"
tar -xzf "$PLAYER_ARCHIVE" -C "$PLAYER_INSTALL_DIR"
```

Create a launcher that keeps the bundled libraries and Java runtime available.
This avoids `libjvm.so: cannot open shared object file` with the `0.2.3` archive:

```bash
cat > "$PLAYER_INSTALL_DIR/start-player.sh" <<'EOF'
#!/bin/sh
set -eu
player_dir=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)
. /etc/os-release
case "$VERSION_ID" in
  22.04) jvm_dir=/usr/lib/jvm/java-11-openjdk-amd64/lib/server ;;
  24.04) jvm_dir=/usr/lib/jvm/java-17-openjdk-amd64/lib/server ;;
  *) echo 'This launcher supports Ubuntu 22.04 and 24.04.' >&2; exit 1 ;;
esac
if [ ! -r "$jvm_dir/libjvm.so" ]; then
  echo 'Install the matching OpenJDK runtime from the steps above.' >&2
  exit 1
fi
export LD_LIBRARY_PATH="$player_dir/lib:$jvm_dir${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec "$player_dir/player" "$@"
EOF
chmod +x "$PLAYER_INSTALL_DIR/start-player.sh" "$PLAYER_INSTALL_DIR/player"
"$PLAYER_INSTALL_DIR/start-player.sh"
```

Run the launcher as your normal desktop user, **without sudo**. To start it again,
open the extraction folder and run `./start-player.sh` in Terminal. Extracting a
new version should use a new version-specific folder. For autostart and automatic
updates, use the `.deb` installation instead.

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
| Apps/App Center keeps loading | Close its window and use `sudo apt install ./EXACT-FILENAME.deb` in Terminal. Read the resulting error rather than repeatedly reopening the GUI installer. |
| `Could not get lock` / `Waiting for cache lock` | Let Software Updater, Apps or another APT process finish, then retry. Do not delete APT/DPKG lock files. |
| Missing `temurin-11-jdk` / `temurin-17-jdk` | Follow [the Java section](#java-dependencies-in-release-023), or use the archive instructions with OpenJDK. |
| Other packages are unavailable | Check that the download matches your exact Ubuntu version, run `sudo apt update`, and ensure Ubuntu's Universe repository is enabled in Software & Updates. Do not add repositories for a different Ubuntu version. |
| `No such file` / `Unsupported file` | Check `pwd` and `ls`; use the exact downloaded filename, including `./` for a local `.deb`. |
| `wrong architecture` / `Exec format error` | These Linux assets need `amd64` (Intel/AMD x86_64), not ARM. |
| `libjvm.so` missing after archive extraction | Use `start-player.sh` from the archive instructions, with its matching OpenJDK installed. |
| Another `.so` is missing | Install the runtime dependencies above. Run `ldd ./player` in the archive folder and include its output when reporting the error. |
| `GLIBC_… not found` / missing `libmpv.so.1` or `.2` | Check the Ubuntu version/build match. Use the matching archive or installer rather than manually symlinking incompatible libraries. |
| `cannot open display` | Launch from the logged-in graphical desktop, as its normal user, rather than a plain SSH session or with `sudo`. |

If APT specifically reports an **interrupted DPKG operation**, wait for any active
package operation to finish, then run:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
```

Review any proposed removals before accepting. A repair can remove an incomplete
player installation if its dependencies remain unavailable; resolve that error
before retrying the installer.

To capture a managed player's startup output, first exit its running copy with
**Ctrl+Shift+Q**, then run:

```bash
dsm-player 2>&1 | tee "$HOME/dsm-player-startup.log"
```

For an archive, run `./start-player.sh 2>&1 | tee "$HOME/dsm-player-startup.log"`
from its folder. **Shift+F9** toggles fullscreen/windowed mode. When asking for
help, include the Ubuntu version, architecture, exact asset filename and terminal
error. Remove pairing credentials or other private information from logs.

For background on local package installation, see
[Ubuntu's package installation guide](https://ubuntu.com/project/docs/contributors/bug-fix/install-built-packages/).

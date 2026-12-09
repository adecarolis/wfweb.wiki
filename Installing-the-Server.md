# Installing the Server

The Server build is a native binary that talks to the rig (USB or LAN) and serves the web UI on **https://\<host\>:8080**. Pre-built packages are on [GitHub Releases](https://github.com/adecarolis/wfweb/releases).

## Downloads

| Platform | Package | Distro |
|---|---|---|
| Linux x86_64 | `.deb` (ubuntu2404) | Ubuntu 24.04 Noble |
| Linux x86_64 | `.deb` (debian12) | Debian 12 Bookworm |
| Linux x86_64 | `.deb` (debian13) | Debian 13 Trixie |
| Linux ARM64 / Raspberry Pi | `.deb` (ubuntu2404) | Ubuntu 24.04 Noble |
| Linux ARM64 / Raspberry Pi | `.deb` (debian12) | Raspberry Pi OS Bookworm / Debian 12 |
| Linux ARM64 / Raspberry Pi | `.deb` (debian13) | Raspberry Pi OS Trixie / Debian 13 |
| Linux x86_64 | `.AppImage` | Any distro with glibc 2.36 or newer |
| Linux ARM64 / Raspberry Pi | `.AppImage` | Any 64-bit distro with glibc 2.36 or newer |
| macOS | zip | Apple Silicon |
| Windows | zip | x86_64 |

**Which `.deb`?** The tag in the filename says: `ubuntu2404` for Ubuntu 24.04, `debian12` for Debian 12 and Raspberry Pi OS Bookworm, `debian13` for Debian 13 and Raspberry Pi OS Trixie. Each is built natively on its distro so the library dependencies match.

## Linux: .deb

```bash
sudo apt install ./wfweb_<version>-<distro>_<arch>.deb
```

On a Raspberry Pi OS Lite or another desktop-less system the package pulls in Qt's GUI libraries as recommends (wfweb itself never opens a window). To keep the install small:

```bash
sudo apt install --no-install-recommends ./wfweb_<version>-<distro>_<arch>.deb
```

or use the AppImage, which bundles everything.

## Linux: AppImage

```bash
chmod +x wfweb_*.AppImage
./wfweb_*.AppImage
```

It bundles Qt, RADE, codec2 and everything else above glibc. The host needs glibc 2.36 or newer, the ALSA library (`libasound2`) and OpenSSL 3 (library plus the `openssl` command, used to create the certificate on first start). If it complains about FUSE, run it with `--appimage-extract-and-run`.

## macOS

Unzip and run `./wfweb` from the unzipped folder in Terminal. Apple Silicon only. It needs no Homebrew: Qt, OpenSSL and the other libraries ship in its `lib/` folder. The build is not signed with an Apple Developer ID, so macOS blocks a downloaded copy ("cannot be opened", or `library load disallowed by system policy`); clear the download flag on the folder once before the first start:

```bash
xattr -dr com.apple.quarantine ~/Downloads/wfweb-macos-arm64
```

 The radio's USB serial port is found automatically for the usual Icom models; pass `--serial-port` otherwise.

## Windows

Unzip and run **`wfweb-launcher.exe`**. It is a small window that picks the serial port or the LAN rig, the audio device and the web port, starts `wfweb.exe` with the matching flags, shows its log, and opens the browser once the server answers. `wfweb.exe` itself is unchanged: run it from a console with the flags on [Command-Line Options](Command-Line-Options) whenever you prefer. Details in [`launcher/README.md`](https://github.com/adecarolis/wfweb/blob/master/launcher/README.md).

## First run

### USB radio

Plug the radio in and run:

```bash
./wfweb
```

Any supported Icom is auto-detected over USB at its default CI-V address. If you changed the radio's CI-V address, pass it:

```bash
./wfweb --civ 0x94   # hex as shown on the radio, or decimal (148)
```

Then set the radio's CI-V USB menu as in [Icom Menu Settings](Icom-Menu-Settings), or you get control but no scope.

### LAN radio

For Icoms with Ethernet or Wi-Fi (IC-7610, IC-9700, IC-7300 Mk2, IC-705…) give the address and the credentials you set in the radio's network menu:

```bash
./wfweb --lan 192.168.1.100 --lan-user admin --lan-pass secret
```

Add `--civ 0x<addr>` for a non-default CI-V address. To start with the LAN session closed, so a restart never grabs a radio another client is using, add `--no-autoconnect` (or `WFWEB_NO_AUTOCONNECT=1`) and connect from the web UI's **Reconnect** button.

### Open the page

Open `https://<host>:8080` and accept the self-signed certificate warning. The certificate is generated on first start and kept in wfweb's data directory; to use your own, start with `--cert <file> --key <file>` (or put `wfweb-web.crt` and `wfweb-web.key` in that directory). Port 8081 is the plain-HTTP REST API for scripts; do not open the UI there.

The page comes up behind a start screen: the radio is already live underneath, and a click or a key anywhere starts the audio, which a browser plays only after a gesture.

### Who else can open it

Out of the box there is no login: anyone who can reach port 8080 can tune the radio and key the transmitter. That is right for a home LAN and nowhere else. For a club station, a remote you share, or anything reachable from outside, start the server with `--shared`: see [Shared Station](Shared-Station).

### The terminal status page

Started from an interactive terminal, wfweb shows a status page instead of the scrolling log: the URL to open for each network address, the rig and its connection, frequency and mode, connected browsers, the access mode (open, or Shared Station, with the setup code while no admin exists), the REST and rigctld ports, the log file and the last warning. `l` switches to the live log and back, `q` or Ctrl-C quits. Under systemd, with `-b`, in Docker, or piped, you get the plain log. `--no-tui` forces the plain log on a terminal too.

## Starting at boot (systemd)

`make install` and the `.deb` install two units. Enable one of them, not both: they would fight over the web port and the rig's serial port.

**The user unit** runs inside your session, next to PipeWire, so wfweb and other programs (WSJT-X, fldigi, a recorder) can use the rig's USB audio at the same time:

```bash
systemctl --user enable --now wfweb
sudo loginctl enable-linger $USER
```

Without linger the unit lives only while you are logged in, on the desktop or over SSH; with it, wfweb starts at boot and stays up.

**The system unit** is for a machine where wfweb is the only program using the rig. It has no session, so wfweb opens the rig's audio device directly and nothing else can use it. The instance name is the account to run as (not root):

```bash
sudo systemctl enable --now wfweb@$USER
```

For the AppImage, point a unit's `ExecStart` at the file; `systemd/wfweb.service` and `systemd/wfweb@.service` in the repository are the templates to copy.

## Where things live

| | Linux | Docker |
|---|---|---|
| Settings | `~/.config/wfweb/wfweb.conf` | `/data/wfweb/wfweb.conf` |
| Certificate, logbook (`logbook.adi`), contests and their logs (`contests/`), SSTV gallery (`sstv/`), Shared Station accounts and audit log (`shared/`) | `~/.local/share/wfweb/wfweb/` | `/data/wfweb/wfweb/` |
| Log file | `/tmp/wfweb-*.log` (or `-l <file>`) | container stdout |
| Rig files | `/usr/local/share/wfview/rigs` (or next to the binary) | in the image |

Windows and macOS use the platform's equivalents under the user profile. `--settings <file>` moves the settings file, `--logbook <file>` the log, `--contest-dir <dir>` the contests, `--sstv-dir <dir>` the gallery, `--shared-dir <dir>` the accounts.

# Working with other programs

The Server build can be the hub of a station rather than the whole of it.

## Hamlib rigctld: WSJT-X, fldigi, gpredict, Pat, POTACAT…

wfweb can expose a Hamlib `rigctld` TCP interface so anything that speaks the Hamlib net protocol drives the rig through it. Off by default; enable it on the conventional port:

```bash
wfweb --rigctld-port 4532
```

Point the client at **Hamlib NET rigctl** (`rigctl -m 2 -r 127.0.0.1:4532`). PTT requests go through the same path as the web UI, so RADE EOO synthesis and packet TX coordination stay intact; frequency and mode changes show in every browser at once. Pat (Winlink) works through it as well.

`set_powerstat` switches the radio on and off as the page's power button does, and `set_clock` / `get_clock` set and read the radio's clock (Icom, and the Yaesu FT-710 / FTX-1), which a logger can use to keep it on time. While the radio is off, a command that would set it (frequency, mode, PTT, a level) is answered `RPRT -20`, Hamlib's "rig not powered on", instead of being kept for when the radio comes back; reads and `set_powerstat` still work.

The listener binds to `127.0.0.1` only, because the Hamlib protocol has no authentication. `--rigctld-bind-all` opens it to the LAN, PTT included: do that only on a network you trust. Standalone has no rigctld (a browser cannot open a TCP listener).

On a [Shared Station](Shared-Station) rigctld counts as the station's own software: it needs no account and is not held to the seat, so it tunes and keys whoever has the seat. That is one more reason to leave it on localhost; started with `--rigctld-bind-all` under `--shared`, the server warns in its log. TX inhibit holds for its key and for CW it sends (`send_morse`), the TX time-out for its key, and both are named in the audit log as `rigctld`.

The audio for those programs is a separate matter: WSJT-X on the same machine as the server uses the radio's USB codec directly, as it would without wfweb. Whether two programs can hold the codec at once depends on the OS's audio server (PipeWire and PulseAudio mix, bare ALSA does not); do not run the page's FT8 panel and WSJT-X on the same radio at the same time in any case.

## Remote logging: GridTracker, JTAlert, Log4OM, N1MM…

```bash
wfweb --remote-log 192.168.1.50          # port 2237 if omitted
wfweb --remote-log 192.168.1.50:2237 --remote-log-decodes
```

Every QSO logged in wfweb (FT8/FT4, JS8, CW, RTTY, SSTV, by hand) is sent as a WSJT-X "QSO logged" UDP message, which those programs already understand. `--remote-log-decodes` forwards FT8/FT4 decodes too, which is what GridTracker needs to draw the map. The setting lives on the server only (flags, or `[RemoteLog]` in the settings file), never in a browser. See [Logbook](Logbook).

## Jump-to-spot links

The page takes a frequency and mode in the URL, so a hyperlink can tune the radio:

```
https://your-server:8080/?f=14250&m=USB
https://your-server:8080/?f=7024.5&m=CW
https://wfweb.k1fm.us/?f=14236&m=RADE
```

- `f` in **kHz**, decimals allowed (the DX-cluster convention).
- `m` is a rig mode (`USB`, `LSB`, `CW`, `CW-R`, `AM`, `FM`, `RTTY`…, case-insensitive, matched against the modes the rig has) or an app mode: `FT8`, `FT4`, `JS8`, `RADE`, `PKT`, or `CONTEST` (the [contest](Contesting) entry line, when a contest is selected), which opens that panel and switches the rig to what the panel needs.

Both are optional and work in both builds (Standalone tunes once the rig is connected). The jump happens once per page load; a reconnect does not re-tune. App panels open after the first click on the page (browsers want a gesture before audio).

## REST API

Port 8081 (one above the web port) is a plain-HTTP JSON API for scripts and microcontrollers: frequency, mode, VFO, PTT, meters, gains, RX and TX settings, the station identity, CW macros, the contest keyer and the contests with their logs, and the logbook (paged listing, ADIF import and export). It is documented in [`REST_API.md`](https://github.com/adecarolis/wfweb/blob/master/REST_API.md). Without `--shared` it has no authentication; keep 8081 on the LAN in any case, since it is plain HTTP.

With `--shared` every route needs an account: a script sends an API token (`Authorization: Bearer <token>`), made once from a logged-in browser session as shown in [SHARED_STATION.md](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md#rest). On a shared station a script reads the radio (frequency, mode, meters) and may log a QSO; it never sets the radio. Tuning and transmitting are done from the page, by whoever has the seat, and every write under `/api/v1/radio/` is refused. An admin's token can also set the rules (TX inhibit, for one); accounts and passwords are managed from a logged-in browser, never with a token. A local program that must set the radio uses rigctld.

```bash
curl http://your-server:8081/api/v1/radio/frequency
# setting the radio: without --shared only
curl -X PUT -H 'Content-Type: application/json' -d '{"hz": 14074000}' http://your-server:8081/api/v1/radio/frequency
```

## wfview and other CI-V clients

With `-S` (`--no-web`) wfweb runs as a wfview-style rig server with no web UI, for wfview clients on the LAN. With the web on, the radio is wfweb's alone over USB; over LAN, Icom radios take several clients, and `--no-autoconnect` keeps a restarted wfweb from grabbing the radio while another client has it.

## Reaching the station from outside

Out of the box the web UI has no login, and neither do REST or rigctld: whoever reaches the port can transmit. Do not forward 8080, 8081 or 4532 to the Internet like that.

- **Just you:** put the server behind a VPN (WireGuard, Tailscale, ZeroTier) and open the page through it; the self-signed certificate is accepted once per browser as on the LAN.
- **You and others:** start the server with `--shared`, which adds accounts, access levels, a single operator's seat and an audit log ([Shared Station](Shared-Station)). A VPN or an identity-aware proxy (Cloudflare Tunnel + Access) in front of it is still the better door than a forwarded port; the deployment options are in [SHARED_STATION.md](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md#deployment). Ports 8081 and 4532 stay on the LAN either way.

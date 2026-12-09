# Logbook

Every QSO logged from FT8/FT4, JS8, CW, RTTY, SSTV or by hand goes into one ADIF logbook, the station log. The LOG button in the top bar opens it: the list, the Add QSO form (pre-filled with the rig's frequency and mode), and the **Log management** menu.

<img src="images/logbook/window.png" width="700" alt="The QSO log window">

## Contest logs

A contest worked with the [contest keyer](Contesting) has a log of its own. The selector at the top of the LOG window switches between the station log and your contests, and **New contest…** there is how a contest starts. Contest contacts stay out of the station log until you press **COPY TO STATION LOG** in the contest's view; the contest's own view exports Cabrillo and ADIF.

## Where the log lives

- **Server build:** a file on the server, `logbook.adi` in wfweb's data directory (`~/.local/share/wfweb/wfweb/` on Linux, `/data/wfweb/wfweb/` in Docker); `--logbook <file>` puts it elsewhere. It is shared by every browser and sized for a lifetime log. Each QSO carries your station callsign as `STATION_CALLSIGN`.
- **Standalone:** the log is kept in the browser's storage. Export it before clearing site data or changing browser.

Every browser hands its log to the server on first connect, so a log kept in a browser before the server had one is not lost.

## On a Shared Station

With `--shared` the log knows who made each QSO. The server stamps every entry with the call that was on the air (`STATION_CALLSIGN`) and the operator's own callsign (`OPERATOR`), whatever the browser sent.

- **A club call, many operators:** every QSO is under the club call, and the log says which member made it.
- **A member on their own call:** an account the admin has set to **OWN** identifies with its own callsign while it holds the seat, and those QSOs are that member's, not the club's.

Every account sees the club log and what it logged itself; a member's QSOs under their own call are seen by that member and the admins only. A member edits and deletes the QSOs they logged, admins any. **Download new QSOs** is per callsign, as an upload to LoTW is: an admin gets the club's, a member those made under their own call. Clearing the log and importing ADIF are for admins, and the hand-over of a browser's old local log does not happen. The remote logger receives the QSOs made under the station call. The whole of it is in [SHARED_STATION.md](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md#callsigns-and-the-log).

## Log management

- Download the QSOs not yet exported as plain ADIF, ready for LoTW, QRZ, Club Log, eQSL.
- Download the full logbook.
- Import an ADIF file, skipping duplicates.

## Remote logging (Server build)

```bash
wfweb --remote-log 192.168.1.50           # GridTracker, JTAlert, Log4OM… ; port 2237 if omitted
wfweb --remote-log 192.168.1.50 --remote-log-decodes
```

Every logged QSO is sent as a WSJT-X "QSO logged" UDP message, which those programs already accept; `--remote-log-decodes` forwards FT8/FT4 decodes too (GridTracker's map wants them). It is set on the server only, by flag or `[RemoteLog]` in the [settings file](Configuration-File), never from a browser; the FT8 panel shows whether it is on.

## Worked-before hints

FT8/FT4 decodes show the sender's DXCC entity, a gold star for an entity never worked, a silver star for one not yet worked on this band, and dim stations already worked on this band. Both hints can be switched off in the station settings. The entity table is built into the page.

## REST

The logbook is reachable over the REST API: paged listing, ADIF import and export, and the station callsign. See [`REST_API.md`](https://github.com/adecarolis/wfweb/blob/master/REST_API.md).

## Things to know

- The QSO time is the **browser's clock**, in UTC. A device with the wrong time zone logs the wrong date.
- One station callsign, set in the gear dialog, is used by every mode and the log.
- FT8 and FT4 log by themselves when the QSO completes; see [Operating FT8 and FT4](Operating-FT8-FT4).

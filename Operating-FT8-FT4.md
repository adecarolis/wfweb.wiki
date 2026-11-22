# Operating FT8 and FT4

The DIGI panel decodes and transmits FT8 and FT4 in the browser (the [ft8ts](https://github.com/e04/ft8ts) decoder), in both builds. Nothing else is needed on the client, and nothing is needed on the server beyond the audio path.

## Opening the panel

Press **FT8** (or **FT4**) among the mode keys. The panel takes the place of the scope: an audio waterfall of the 3 kHz passband with the callsign of every decode drawn where it was heard, the band activity list on the left, and your QSO (messages to you, your transmissions, logged contacts) on the right. The band dropdown retunes the rig to the standard FT8 or FT4 frequency for the band, 60 m included on rigs that have it. Opening the panel puts the rig in USB and retunes to the dial frequency; closing it puts the frequency, mode and filter back where they were unless you changed band inside.

<img src="images/ft8/panel.png" width="800" alt="The FT8 panel with a QSO just logged: band activity on the left, the QSO on the right, the audio waterfall below">

Set the **station callsign and grid** in the gear dialog first; the panel refuses to transmit without them. One callsign feeds every mode. (On a [Shared Station](Shared-Station) the callsign is the one the server puts on the air for whoever has the seat, and only an admin edits it.)

## Markers

The **RX** and **TX** markers on the waterfall are the audio frequencies you listen on and transmit on. Drag them, or click the waterfall: a plain click moves both, **Shift+click** moves TX only, **Ctrl+click** (Cmd on a Mac) moves RX only, as in WSJT-X. **Hold TX** keeps your TX frequency where it is on a plain click, so answering someone does not move you onto their frequency; Shift+click and dragging the TX tab still move it.

## Making a QSO

- **CALL CQ** starts calling on your parity. The slot parity button picks even or odd.
- **CQ: NONE / FIRST / MAX DIST**, next to it, says who answers a station that calls you while you call CQ. **NONE** (the default) waits for your click; **FIRST** answers the first caller decoded; **MAX DIST** the most distant one, by its grid. They are WSJT-X's settings of the same names. CQ is not called again by itself once the QSO is over: an aid to the operator, not a replacement.
- **Double-click a decode** (or tap it on a phone) to answer it. The panel runs the standard sequence (report, R-report, RR73, 73) with **AUTO** on, including when the QSO starts from a non-CQ message such as a station calling someone else who did not answer.
- **ENABLE TX** arms transmission; the next slot of your parity goes out. **HALT** stops the current transmission at once, audio included.
- **TUNE** sends a steady tone at the TX frequency for the antenna tuner or power check.
- **The QSO is logged by itself** and a `LOGGED` line shows in your QSO pane: when you answered someone, as their RR73 (or RRR) is decoded; when you called CQ, as your own RR73 has gone out, as in WSJT-X, without waiting for a 73 that many stations never send. An RR73 you had to repeat is still one entry. **LOG QSO** logs the contact in hand at any moment. Each logged QSO goes to the shared [Logbook](Logbook) and, on the Server build, to the remote logger if one is set.

**Answering while your own CQ is going out.** The decode of a station answering your CQ arrives just as your next CQ starts. Click it within the first 4 seconds of the slot (1 second in FT4) and the transmission switches to the report at once; the rest of the slot is enough for the other station to decode it, so no cycle is lost. Later than that a click queues the answer for your next slot, and a double-click cuts the transmission on the air and waits for it.

**CQ ONLY** filters the activity list to CQs. The **DXCC entity** of each decode is shown next to it: a gold star marks an entity never worked, a silver star one not worked on this band, and stations already worked on this band are dimmed; the worked-before hints can be switched off in the station settings.

**Special-event and portable callsigns** that do not fit FT8's standard message (`AO40EUDXF`, `VE3/W9XYZ`) are sent and read in the protocol's hashed forms, as WSJT-X does: `<AO40EUDXF> K1FM FN30`, `AO40EUDXF <K1FM> RR73`, and a CQ from such a call carries no grid. A call shown as `<...>` has not been heard in full yet and cannot be clicked.

**Free text** messages (a custom CQ such as `CQ JA K1FM FN30`, or any 13-character message) can be typed and sent in place of the standard ones.

## Field Day and contests

The **FD** switch puts the exchange in ARRL Field Day format (class and section) and the decoder recognises the Field Day message types.

## Spotting (Server build)

The panel's settings can report decodes to **PSK Reporter**, which needs the server (a browser cannot open the connection). Standalone shows the control disabled.

## Phone layout

On a phone the panel's panes stack and the activity list takes the full width; the markers are dragged with a finger. The key lock (padlock) stays available. See [Phones and Tablets](Phones-and-Tablets).

## Things to know

- The speech compressor is switched off for the transmission and the radio's SSB transmit filter (TBW) held at WIDE, both restored after; see [Troubleshooting](Troubleshooting-and-FAQ).
- The clock must be right to within a second: the panel shows the UTC time and the slot progress bar; a laptop that drifted will decode nothing.
- The panel is an overlay peer of the JS8 panel; opening one closes the other.

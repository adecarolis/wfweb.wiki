# Contesting

A contest keyer modelled on N1MM Logger+'s Entry window: the same keys, the same message files, Enter Sends Message. It works in both builds and runs in the browser. It follows the rig's mode: the radio's CW keyer in CW, a voice in SSB / AM / FM, AFSK through the [RTTY](Operating-RTTY) bar in RTTY. Scores and multipliers are not counted: wfweb keys, checks the exchange, flags dupes and keeps the log, and the Cabrillo file goes to the sponsor's robot for the rest.

<img src="images/contest/entry.png" width="800" alt="CQ WW CW being worked: the contest entry line inside the CW bar, with the decoder above it">

## Starting a contest

There is no contest button to find until you have a contest. Open **LOG** in the top bar: the selector at the top of the window lists **Station log**, your contests, and **New contest…**

The form asks for:

- **The contest**, from a searchable list (type `160`, `wpx`, `sweep`…). About forty are there by name: CQ WW (CW, SSB, RTTY), CQ WPX (CW, SSB, RTTY), CQ 160, CQ WW VHF, ARRL DX, Sweepstakes, 160, 10, RTTY Roundup, Field Day, Winter Field Day, the ARRL VHF contests, IARU HF, NAQP, NA Sprint, CWT, SST, Stew Perry, WAE, Russian DX, SAC, ARI, All Asian, JIDX, Oceania DX. For anything else, pick a **generic** template by its exchange (serial number, CQ zone, state, section, grid, a state QSO party, or free text) and type the contest's Cabrillo name yourself.
- **A name** for this entry (`CQ WW CW 2026`) and **the callsign** you work it under. That callsign is the contest's alone: MY CALL and the rest of the page keep the station's.
- **What you send**: one field per part of the contest's exchange (zone, section, state, name, class…); the serial number is counted for you, starting where **NEXT SERIAL** says.
- **The Cabrillo header**: category, power, name, address, club, e-mail. It can wait until the contest is over.

**SAVE** makes the contest the one being worked. Choosing it in the selector later does the same; choosing **Station log** ends it. One contest is worked at a time.

While a contest is selected, a **CONTEST · name** tag sits over the spectrum, and it opens the entry line.

## A log per contest

A contest keeps **a log of its own**. Contacts made from the entry line go there and nowhere else: the station log is not touched, and FT8, the CW bar's own LOG QSO and the top bar's Add QSO keep going to the station log as always.

<img src="images/contest/log.png" width="700" alt="The LOG window showing a contest's own log">

With a contest selected, the LOG window shows its contacts with the exchange sent and received; a row is edited in place and deleted with two presses. Under the list:

- **CABRILLO** writes the Cabrillo 3.0 file for the sponsor. Read its header before you send it: the `CONTEST:` name of a few contests (Field Day, WAE, Oceania DX, SAC, Stew Perry, CWT, SST) was entered from memory and should be checked against the sponsor's instructions.
- **ADIF** writes the contest's contacts with `CONTEST_ID` and the serials and exchanges (`STX` / `SRX`, `STX_STRING` / `SRX_STRING`).
- **COPY TO STATION LOG** (two presses) copies the contacts into the station log, skipping the ones already there. That is the only way they get there: do it when the contest is over.
- **EDIT CONTEST** reopens the form. The contest itself cannot be changed once the log has contacts.
- **ENTRY WINDOW** opens the entry line.

On the Server build the contests and their logs live on the server (`contests/` in the data directory, or `--contest-dir`), so every browser sees the same contest and a contact logged on one device shows on the others. A removed contest's files are kept on the server as `.bak`. Standalone keeps them in the browser, and its station log holds only its newest 500 contacts: export a big contest as ADIF rather than copying it.

## The entry line

In **CW** and **RTTY** the entry line is not a window of its own: it sits inside the CW or RTTY bar, in place of the macro keys and the CALL / QSO row. The decoder, the tuning strip, the speed, BK-IN, TONE and the transcript stay where they are. In phone modes, and on a phone, it stands alone at the bottom of the scope. Change mode in mid-contest and it moves with you.

- **CALL**, **SNT**, **RCVD** and one **EXCH** box, as in N1MM. Type the exchange as you hear it, parts separated by spaces (`123 A 72 CT`); it is checked against what the contest expects, and the box's hint says what that is. The line under the boxes says what Enter will send next. Contests with no signal report have no SNT / RCVD.
- **DUPE** lights when the call is already in the log by the contest's own rule (once per band, per band and mode, or once in all).
- **NR** shows the next serial number, in contests that send one.
- **A callsign in the decoder's text can be pressed** to put it in CALL, in CW and in RTTY.
- **LOG** logs the contact (Alt+Enter logs without sending anything); **WIPE** (Alt+W) clears the line, and again brings it back.

### Messages and keys

Two sets of twelve messages, **Run** and **Search & Pounce**, on F1 to F12, in N1MM's layout: F1 CQ, F2 exchange, F3 TU, F4 your call, F5 their call, and so on. **RUN** (Alt+U) switches between them; holding Shift shows and sends the other set. There is one pair of sets for each keyer: CW, voice and RTTY.

| Key | Does |
|---|---|
| F1-F12 | Send that message (Shift: from the other set) |
| Enter | With **ESM** on (Ctrl+M): sends what comes next, see below |
| `;` | Their call and the exchange (F5 + F2) |
| `'` | TU and log (F3 + log) |
| `=` | The last message again |
| Alt+R | Repeat CQ on and off; Ctrl+R sets the pause after it. It waits while you type a call |
| Ctrl+K | **KBD**: type straight to the air; Enter ends |
| PgUp / PgDn | Speed: the radio's keyer in CW, the voice's rate in phone |
| Ctrl+G | Cut numbers (CW): none, T, TN, ATN |
| Alt+U | Run / Search & Pounce |
| Alt+W | Wipe; again to undo |
| Alt+K | **SETUP** |
| Esc | **STOP**, at once |

**Enter Sends Message** works as in N1MM. Running: Enter on an empty line calls CQ; with a call typed it sends their call and the exchange; with a valid exchange it sends TU and logs; with the exchange missing or wrong it asks again. If you corrected the call after sending it, the corrected call goes out before the TU. In Search & Pounce: Enter sends your call, then your exchange and logs. A dupe gets the dupe message unless **work dupes** is on in SETUP.

The messages are N1MM `.mc` lines, `Label,text`, with its macros: `*` or `{MYCALL}`, `!` or `{CALL}`, `#` (the serial), `{EXCH}` (what you send, from the contest form), `{SENTRST}`, `{SENTRSTCUT}`, `{GRID}`, `{TX}` to hold the transmitter. To change one, press **EDIT** and then the key (or right-click it, or hold it on a touch screen): the message opens as one line, **DEFAULT** puts the stock message back, **SAVE** keeps it. **SETUP** has the whole set as text, to paste in an N1MM file, and the options.

On the Server build the messages and options are kept on the server and shared by every browser; Standalone keeps them in the browser.

## CW

Messages are keyed by the radio's own keyer, exactly as the [CW bar](Operating-CW) keys its text, with the same sidetone and transcript. The radio keys itself, so set **BK-IN** to semi or full or nothing goes out. Serial numbers are sent with three digits, with cut numbers if you chose them, and `{SENTRSTCUT}` is `5NN`. KBD keys each character as you type it.

## Phone: the voice

The voice keyer speaks the messages into the transmitter: it switches the rig's modulation input, keys, speaks, and unkeys, and the microphone stays muted meanwhile. **TX LEVEL** in SETUP sets how hard it drives the rig; watch ALC as you would for your own voice. The speech compressor and the transmit filter stay as you set them, since this is speech.

**One voice.** By default every message is spoken from recorded clips, all in the same voice, so the other station never hears two operators:

- Callsigns, reports, serials and exchanges are spelled in phonetics from one clip per letter and digit (`K1FM` is "Kilo one, Foxtrot Mike"; a section or a class is spelled the same way). A call said twice in one message uses the contest alternates the second time (Kilowatt, Florida, Mexico…).
- The stock messages are whole recorded phrases, and other text is put together word by word from a contest vocabulary.
- wfweb ships an English set, so it works with nothing recorded.

If you edit a message to say a word the set does not have, the editor refuses it and names the word, and the key would be marked rather than going out in another voice. Your ways out: other wording, recording that word, or switching clips off.

**Your own voice.** **SETUP › CLIPS** is a recorder: it lists the letters, digits and words, you press record, say the word, trim it with two handles (it proposes the cut), and save; "SAVE goes to the next word" walks you through the alphabet. **ADD WORD** records a whole word or callsign as one clip (your own call said naturally, `CQ`, `CONTEST`), which is then used wherever that word appears. **IMPORT** takes a sound file instead. Recorded clips are never replaced by an update. On the Server build they are stored on the server for every browser.

**Clips off** ("Speak from clips" unticked), or a language other than English: a [Piper](https://github.com/rhasspy/piper) text-to-speech voice says everything, calls included. The voice is chosen in SETUP and downloaded on first use (tens of megabytes, then kept by the browser).

The speed control works on both: clips are stretched without changing their pitch.

## RTTY

In RTTY the entry line sits in the [RTTY bar](Operating-RTTY) and sends through its AFSK channel: a message keys up, goes out and ends the over, and several stacked messages are one over. The RTTY message set sends the exchange twice and never `5NN`, and serials have three digits. KBD holds the transmitter while you type. The contests are CQ WW RTTY, CQ WPX RTTY and the ARRL RTTY Roundup (in the Roundup form, type your state, or `#` if you send a serial). RTTY contesting is new and has been proven on the test bench only, not yet in a contest.

## On a Shared Station

On a [shared station](Shared-Station) a contest's callsign is station identity, so making, editing, removing a contest and copying its log into the station log are the admin's. Whoever has the seat with `operate` access chooses which contest is worked, edits the messages and logs; each contact records who made it, and is changed by that person or an admin. Visitors without a login see no contest and none of its contacts.

## Things to know

- The entry line's keys act while it has the keyboard: click in it first. Chromium keeps Ctrl+W and F12 for itself, which is why wipe is Alt+W here.
- A link ending in `?m=CONTEST` opens the entry line when a contest is selected.
- In data modes the keyer has nothing to send with and says so.

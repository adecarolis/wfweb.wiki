# Troubleshooting and FAQ

Problems people have actually hit, with what fixed them. Add yours. For anything not here, run wfweb with `--debug` and attach the log to an [issue](https://github.com/adecarolis/wfweb/issues): see [Reporting Bugs](Reporting-Bugs).

## Connecting

**The browser warns about the certificate.** Expected. The server makes a self-signed certificate on first start because the browser only allows the microphone and audio playback on HTTPS. Accept it once per browser. To use your own, start the server with `--cert <file> --key <file>`, or put `wfweb-web.crt` and `wfweb-web.key` in wfweb's data directory ([where things live](Installing-the-Server#where-things-live)).

**The page loads but the UI is frozen, or there is no audio.** You opened port 8081 (the plain-HTTP REST port) instead of 8080. Use `https://<host>:8080`.

**No serial port found.** Pass it explicitly: `--serial-port /dev/ttyUSB0` (Linux), `--serial-port COM5` (Windows). In Docker also pass `--device /dev/ttyUSB0`. On Linux the user running wfweb must be in the `dialout` group.

**Control works but the radio ignores frequency or mode changes (older Icom).** The radio's CI-V port is slower than the rate in use. Rigs like the IC-7600, IC-7100, IC-9100 and IC-706 cap at 19200; wfweb's rig files know the cap and auto-detect tries the lower rates. If you hard-coded `SerialPortBaud=115200` in the settings file, remove it ([#99](https://github.com/adecarolis/wfweb/issues/99)).

**The radio does not come on after being powered off from wfweb.** Over LAN, make sure **Network Control** is ON in the radio's network menu. Over USB on an IC-7600 it cannot work: that radio only accepts power-on on its [REMOTE] jack ([#104](https://github.com/adecarolis/wfweb/issues/104)).

**After unplugging and replugging the USB cable, CI-V recovers but audio says "No compatible audio device found".** Known and deliberate: audio is set up once at start and is not re-detected on hotplug. Restart wfweb ([#104](https://github.com/adecarolis/wfweb/issues/104)).

## Scope and waterfall

**Black waterfall; the log says `Rig (FA) error, last command sent: "Scope Data Output"`.** The radio refuses to send scope data. On the IC-7300: MENU › SET › Connectors › CI-V, set **CI-V USB Port = Unlink from [REMOTE]**, **CI-V USB Baud Rate = 115200**, **CI-V USB Echo Back = OFF**. Use the USB cable, not the [REMOTE] jack ([#132](https://github.com/adecarolis/wfweb/issues/132)).

**The waterfall marker does not move with the frequency.** The radio is in Fixed scope mode while the page expects Center, or the other way round. Pick the scope mode from the page (CENTER / FIXED / SCROLL) and it stays in step ([#75](https://github.com/adecarolis/wfweb/issues/75)).

## Audio

**No audio in the browser until I click something.** Browsers refuse to start audio before a user gesture. That is what the start screen is for: the radio is live underneath it, and a click or a key anywhere starts the audio. On phones this is every page load.

**RX audio stutters.** Open FUNC › AUDIO and look at the BUFFER tile: it shows the jitter buffer, which sizes itself to the jitter it measures and reports underruns to the browser console as `[Audio]`. Pin it to 200 ms if a Wi-Fi link keeps catching it out. On a Pi, a USB hub shared with the radio's codec is a common cause.

**Distorted or robotic SSB TX audio from the browser mic (Windows server).** Fixed in 0.9.3 (the Windows audio backend wrote 40 ms blocks). If a phone still chops, set the BUFFER tile to 200 ms ([#136](https://github.com/adecarolis/wfweb/issues/136)).

**The squelch slider makes no difference to what I hear.** The radio squelches its speaker but not the USB audio unless **ACC/USB AF SQL** is ON in its Connectors menu. It ships OFF ([#146](https://github.com/adecarolis/wfweb/issues/146)).

**RX audio from a LAN rig drops out regularly after the server has run for hours.** Up to 0.9.6 the server threw away one audio packet in six once the radio's clock had drifted from its own, until a restart. Fixed after 0.9.6 ([#161](https://github.com/adecarolis/wfweb/issues/161)).

**A Wi-Fi rig (IC-705) stops answering after a spell of bad signal: the page still shows the radio, nothing moves.** The radio had dropped its CI-V and audio streams and wfweb did not ask for them again. Versions after 0.9.6 do; on an older one, restart the server.

**No modulation when I transmit from the browser mic (LAN-attached IC-7610).** The radio's **DATA OFF MOD** must be the input the connection uses, LAN in that case. wfweb picks it by name on the rigs it knows; check the radio's menu if the mic is silent ([#72](https://github.com/adecarolis/wfweb/issues/72)).

**COMP goes off while I transmit FT8 (or JS8, RTTY, SSTV, FreeDV…).** On purpose. wfweb's digital modes transmit in plain USB/LSB, where the radio keeps the speech compressor in the path, so wfweb switches COMP off just before it keys and back on after. It never switches COMP on if it was off, and FUNC › COMP during the over takes over.

**FT8 (or another digital mode) makes almost no power near the edge of the passband.** The radio's SSB transmit filter (FUNC › **TBW**: WIDE, MID, NAR) is in the path in plain USB/LSB, and on NAR a tone below 500 Hz or above 2500 Hz is cut off. Versions after 0.9.5 hold the filter at WIDE for the transmissions it modulates itself and puts your setting back after, on the rigs that have the setting (IC-7300, IC-7300 Mk2, IC-705, IC-7610, IC-7760, IC-785x, IC-905, IC-9100, IC-9700). The radio keeps one TBW setting with COMP on and another with COMP off, which is why the tile changes when COMP does.

**FreeDV or RADE keys a LAN-connected rig but no power comes out (IC-705, IC-9700).** Up to 0.9.5 the modem audio reached a LAN rig in bursts the radio did not take, while FT8 and the microphone worked on the same link. Later versions send it in real time; confirmed on an IC-705 over Wi-Fi ([#158](https://github.com/adecarolis/wfweb/issues/158)).

**The MIC slider did nothing on my LAN rig.** Up to 0.9.5 it always set the radio's USB MOD level, which a LAN connection does not use. It now sets the level of the input the audio really goes in by, and is labelled **LAN MIC** or **USB MIC** to say which.

**I hear every CW element twice, or the sidetone is late.** Two sidetones exist: the browser's TONE (CW bar, on by default) and the radio's own, which only reaches you over USB with **ACC/USB AF Beep/Speech… Output** ON. Keep one. TONE through Bluetooth headphones is too late to send a paddle by ear, and turns amber to say so. See [Operating CW](Operating-CW).

## Tuner

**TUNE in the top bar is grey on one band and red on another.** The IC-7300 keeps the antenna tuner on or off per band (SET › Function › Tuner › [TUNER] Switch = Auto, the default), and the tag shows what the radio has for the band you are on: grey off, red on, blinking while it tunes. Tap it to switch the tuner; hold it half a second to tune, from off too, like the radio's TUNER key. FUNC › TUNER does the same ([#156](https://github.com/adecarolis/wfweb/issues/156)).

## Modes

**My contest contacts are not in the log.** They are in the contest's own log: pick the contest in the selector at the top of the LOG window. They reach the station log only with **COPY TO STATION LOG** there. See [Contesting](Contesting).

**The contest voice keyer says NO CLIP and sends nothing.** The message has a word the recorded voice does not have, and wfweb will not say part of a message in a second voice. Reword it, record the word (SETUP › CLIPS › ADD WORD), or untick "Speak from clips" to let the text-to-speech voice say everything.

**The contest keyer does nothing in CW.** The radio keys itself: BK-IN must be on (semi or full). With BK-IN off you only hear the sidetone.

**FT8 logs the wrong RST received.** Fixed in 0.9.3 (an `R` prefix was kept in the report) ([#140](https://github.com/adecarolis/wfweb/issues/140)).

**RTTY comes out as garbage.** Press **REV**: the station may be sending with mark and space the other way round. If the strip shows the signal off the marked pair, click it or press **AUTOTUNE**. The bar's mark tone selector must match the radio's RTTY MARK FREQUENCY (2125 Hz by default). See [Operating RTTY](Operating-RTTY).

**The radio goes to LSB when I open the RTTY bar.** On purpose: the radio's RTTY mode keys FSK from its key jack, which CI-V cannot drive, so wfweb transmits RTTY as AFSK tones on LSB. The **AFSK** button turns it off (receive only, in the radio's RTTY mode), and closing the bar puts the mode back.

**An SSTV picture never started.** The header (VIS) was missed: press **START** and the panel locks on the sync pulses, names the mode and keeps the lines already heard. Pinning the RX mode instead of AUTO also catches pictures without a header. See [Operating SSTV](Operating-SSTV).

**I cannot reach 60 m from the band picker.** The FT8/FT4 and JS8 band dropdowns list 60 m on rigs that have it. The BAND picker follows the radio's band-stacking registers, and no Icom has a 60 m key ([#116](https://github.com/adecarolis/wfweb/issues/116)).

**The filter buttons are dead in memory mode.** Fixed in 0.9.3 ([#138](https://github.com/adecarolis/wfweb/issues/138)).

**"Memories not supported on this radio" (IC-718 and other rigs without CI-V memory commands).** wfweb keeps its own memory list for those rigs since 0.9.1 ([#114](https://github.com/adecarolis/wfweb/issues/114)).

**The date in the log is one day off.** The QSO is stamped with the browser's clock, in UTC. Check the device's clock and time zone ([#127](https://github.com/adecarolis/wfweb/issues/127)).

## Shared Station

**Nothing I press does anything; a note says "Take the seat first" or names somebody.** On a [shared station](Shared-Station) one person drives the radio at a time. Press **TAKE** in the strip under the top bar when the seat is free, **ASK** when somebody has it. If the control is dimmed instead, your access level does not include it.

**"Too many attempts" at the login.** Five wrong passwords from the same address lock that address out for a minute, twice as long on every further miss, 15 minutes at most. Wait it out; an admin who is locked out and in a hurry uses the next entry. A restart of the server clears the counts.

**"The station is full."** The admin set a limit on connections (20 by default; RULES › Connections at once). Close a tab you forgot, or ask the admin to raise it. Admins always get in.

**The admin password is lost.** Stop the server and start it once with `--shared --shared-reset-admin`: it prints a setup code, and entering it in the page with the admin's user name sets a new password (and ends that account's sessions and API tokens).

**Behind a proxy: the page loads but stays disconnected, or every change answers "cross-site request refused".** The proxy rewrites the `Host` header, so the page's own requests look like another site's. Pass it through as the browser sent it (nginx: `proxy_set_header Host $host;`).

**Behind a proxy: "log in over HTTPS" though the address bar says https.** The proxy tells wfweb the browser came in over plain HTTP (`X-Forwarded-Proto: http`), or wfweb was not told to believe the proxy: name it with `--trust-proxy`, and serve the station over HTTPS only.

**A script gets 403 "manage accounts from a logged-in browser".** API tokens read the station and log; accounts, passwords and tokens are managed from the page (or with the session cookie of a login).

**`--shared` refuses to start, asking for HTTPS or `--trust-proxy`.** The login cookie must not travel in clear. Leave wfweb on its own HTTPS port, or, behind a proxy that terminates TLS, name the proxy with `--trust-proxy`.

**Docker: the station asks for a setup code after every restart.** The accounts are in `/data`; mount a volume there ([Docker](Docker)).

## Installing

**macOS: "cannot be opened", or `library load disallowed by system policy`.** The zip is not signed with an Apple Developer ID. Clear the download flag once: `xattr -dr com.apple.quarantine <the unzipped folder>` ([Installing the Server](Installing-the-Server)).

**The `.deb` on Raspberry Pi OS Lite pulls in a desktop's worth of packages.** Qt's GUI libraries come in as recommends. Install with `--no-install-recommends`, or use the AppImage ([#133](https://github.com/adecarolis/wfweb/issues/133)).

**AppImage: FUSE error.** Run it with `--appimage-extract-and-run`.

**Windows: `QSslSocket: cannot resolve EVP_PKEY_base_id` in the console, and the page sits on "Powering on".** Seen on an early release; the Windows zip has shipped its own OpenSSL since, so upgrade first. If it persists on a current release, open an issue with the log ([#56](https://github.com/adecarolis/wfweb/issues/56)).

**Build from source fails with `ft8ts.mjs` missing.** The FT8 decoder is a git submodule: `git submodule update --init` ([#15](https://github.com/adecarolis/wfweb/issues/15)).

## Phones

**The page hangs on a phone when opened by host name, but works by IP.** Seen on iOS with a self-signed certificate and a DNS name; opening the server by its IP address works. Unexplained so far; a report with the browser and iOS version helps.

**I keep touching things while operating.** Lock the page with the padlock in the scope's corner; only PTT stays live. See [Phones and Tablets](Phones-and-Tablets).

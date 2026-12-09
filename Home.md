# wfweb wiki

wfweb turns an Icom transceiver (and a few Kenwood and Yaesu models) into a station you operate from a browser: waterfall, audio both ways, SSB, CW with a decoder and keyer, RTTY with a decoder and AFSK keyboard, SSTV pictures, FT8/FT4, JS8, a contest keyer, FreeDV and RADE digital voice, and AX.25 packet with APRS. The [README](https://github.com/adecarolis/wfweb#readme) is the overview and the pitch; this wiki is the manual.

<img src="images/home/main-screen.png" width="800" alt="The wfweb page on 20 m SSB: meter, frequency, scope and waterfall, the five soft keys">

The wiki is editable by anyone with a GitHub account. The pages that live or die by your contributions are **[Rig Compatibility](Rig-Compatibility)** and **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)**: if you got a rig working, or hit something and solved it, add a line.

## Start here

| I want to… | Page |
|---|---|
| Know which build to run | [Choosing a Build](Choosing-a-Build) |
| Use it with a USB Icom and nothing installed | [Standalone](Standalone) |
| Install the server on Linux, a Pi, macOS or Windows | [Installing the Server](Installing-the-Server) |
| Run it in Docker | [Docker](Docker) |
| Let other people use the station, with logins | [Shared Station](Shared-Station) |
| Check whether my radio works | [Rig Compatibility](Rig-Compatibility) |
| Set the radio's menus so audio and the scope reach wfweb | [Icom Menu Settings](Icom-Menu-Settings) |
| Fix something | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Operating

- [CW](Operating-CW): keyer, macro keys, decoder, paddle, break-in, sidetone
- [RTTY](Operating-RTTY): DeepRTTY decoder, auto-tune, AFSK keyboard, macro keys
- [SSTV](Operating-SSTV): receive and send pictures, text overlay, the shared gallery
- [FT8 and FT4](Operating-FT8-FT4)
- [JS8](Operating-JS8)
- [FreeDV and RADE](Operating-FreeDV-and-RADE)
- [Packet and APRS](Operating-Packet-and-APRS)
- [Contesting](Contesting): the entry line for CW, phone and RTTY, a log per contest, Cabrillo
- [Phones and Tablets](Phones-and-Tablets): key lock, PTT row, latching PTT
- [Shared Station](Shared-Station): accounts, access levels, the operator's seat, the schedule
- [Logbook](Logbook): the shared ADIF log, export, remote logging
- [Recording](Recording): MP3 and video from the REC button

## Reference

- [Command-Line Options](Command-Line-Options)
- [Configuration File](Configuration-File)
- [Working with Other Programs](Working-with-Other-Programs): rigctld, WSJT-X, GridTracker, Pat, URL links, REST
- [Reporting Bugs](Reporting-Bugs)
- [Building and Contributing](Building-and-Contributing)

## Elsewhere

- [Releases](https://github.com/adecarolis/wfweb/releases) and the [changelog](https://github.com/adecarolis/wfweb/blob/master/CHANGELOG)
- [Discussions](https://github.com/adecarolis/wfweb/discussions) for questions, setups and ideas; [Issues](https://github.com/adecarolis/wfweb/issues) for bugs
- [REST API](https://github.com/adecarolis/wfweb/blob/master/REST_API.md), [Shared Station setup](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md), [Docker details](https://github.com/adecarolis/wfweb/blob/master/DOCKER.md), [building from source](https://github.com/adecarolis/wfweb/blob/master/BUILDING.md) in the repository
- Upstream: [wfview](https://wfview.org), whose radio engine wfweb is built on

# Shared Station

Accounts, access levels and a single operator's seat for a wfweb server that more than one person reaches: a club station, a remote shared with friends, a receiver anyone may listen to. Server build only, off unless the server is started with `--shared`.

This page is for the people using such a station and for the admin at the browser. Installing it (TLS, running behind a proxy or a VPN, the settings file, the REST routes, the files it keeps) is in [SHARED_STATION.md](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md) in the repository.

> Without `--shared`, anyone who can reach the web port can key the transmitter. That is fine on a home LAN and nowhere else.

## The station strip

A shared station has one more row under the top bar. The left end says whose **seat** it is, the right end who **you** are.

<img src="images/shared-station/phone-top.png" width="390" alt="The station strip under the top bar, on a phone">

## Logging in

<img src="images/shared-station/login-sheet.png" width="368" alt="The login sheet">

The admin gives you a user name and a password. A login lasts up to 30 days; **LOG OUT** is in the `YOU` menu, and logging out gives up the seat if you have it. Five wrong passwords from the same place lock it out for a minute, longer on every further miss.

**YOU › CHANGE PASSWORD** sets a new one: the current password, then the new one twice, eight characters or more. This browser stays logged in; your other browsers and devices are logged out.

<img src="images/shared-station/password-sheet.png" width="360" alt="Change password: current, new, new again">

Where the admin lets visitors in without a login, the right end of the strip reads <img src="images/shared-station/you-visitor.png" width="110" alt="visitor - LOG IN"> and a press on it opens the login sheet.

## Access levels

Your level is next to your name: <img src="images/shared-station/you-tag.png" width="106" alt="tom - operate">

| Level | You may |
|---|---|
| `listen` | hear the receiver, see the scope and meters, run the decoders (CW, FT8, RTTY, SSTV) on what the radio is hearing |
| `control` | take the seat; tune, change mode, filters, gains, scope, recall memories |
| `operate` | transmit: PTT, CW, FT8, JS8, RTTY, SSTV, packet, the tuner; write the logbook |
| `admin` | everything, plus accounts, the rules and the schedule |

What your level does not allow is dimmed, and pressing it says which level it needs.

## The seat

One person drives the radio at a time: the one who has the seat. Everybody else hears and sees the same radio and may ask for it. The strip shows the state and the one button that applies:

| The strip | What it means | The button |
|---|---|---|
| <img src="images/shared-station/seat-free.png" width="119" alt="SEAT free, TAKE"> | Nobody has the seat. | **TAKE** it |
| <img src="images/shared-station/seat-yours.png" width="149" alt="SEAT yours, OPTIONS"> | You have it. | **OPTIONS**: release it |
| <img src="images/shared-station/seat-held.png" width="122" alt="SEAT maria, ASK"> | maria has it. | **ASK** for it |
| <img src="images/shared-station/seat-asked.png" width="255" alt="you asked, 60 s, WITHDRAW"> | You asked; maria has 60 s to answer. | **WITHDRAW** the request |
| <img src="images/shared-station/seat-in-line.png" width="262" alt="you are number 1 in line, LEAVE LINE"> | maria declined; you are first in line for when it frees. | **LEAVE LINE** |
| <img src="images/shared-station/seat-offer.png" width="190" alt="free for you, 30 s, TAKE"> | It freed and it is your turn: 30 s to take it. | **TAKE** |
| <img src="images/shared-station/seat-grace.png" width="149" alt="kept for maria, 29 s"> | maria's connection dropped; the seat waits 30 s. | |
| <img src="images/shared-station/seat-reserved.png" width="127" alt="reserved for lee"> | A reserved slot is running and its owner is not here yet. | |

Touching the radio without the seat changes nothing. A red note in the middle of the screen says why, and while the seat is free the TAKE button blinks:

<img src="images/shared-station/toast-take-first.png" width="418" alt="Take the seat first"> <img src="images/shared-station/toast-held.png" width="490" alt="maria has the seat, press ASK">

### Asking, and being asked

When somebody asks for your seat, this bar appears:

<img src="images/shared-station/prompt-request.png" width="388" alt="tom asks for the seat: HAND OVER or DECLINE">

**HAND OVER** gives it to them, **DECLINE** keeps it and puts them in line. Left unanswered, the request is granted when the time runs out, but never while you are transmitting. If they ask again right after you declined, the bar comes back, but the countdown after which it would be granted by itself starts only a minute after your decline.

When the seat frees and you are next in line:

<img src="images/shared-station/prompt-offer.png" width="353" alt="The seat is free for you: TAKE IT or PASS">

**PASS**, or 30 s without an answer, sends it to the next in line.

### Giving it back

**OPTIONS** opens the seat menu:

<img src="images/shared-station/seat-menu.png" width="190" alt="The seat menu: RELEASE THE SEAT">

Where the admin allows it, the menu also has **GO PRIVATE**: the others then get neither audio nor scope until you stop or leave the seat, and their page says why:

<img src="images/shared-station/seat-private.png" width="680" alt="maria has started a private session: the strip and the covered scope">

The seat also frees itself after 10 minutes in which you did nothing to the radio (the admin sets the time; a decoder left running does not count as touching it). A reload, or a phone that changes network, does not lose it: it is kept for 30 s and the same browser has it back without asking.

Without the seat you can still open the FT8 panel: it decodes what the radio is hearing and leaves the radio alone.

## The schedule

The admin can reserve the seat for an account: once, every day or every week. **YOU › SCHEDULE** shows the next two weeks, in your own time zone:

<img src="images/shared-station/schedule-window.png" width="520" alt="The seat schedule">

While your slot runs:

- you are given the seat at its start if you are connected, and the holder is warned five minutes before;
- you may **TAKE** the seat whoever has it;
- a free seat is kept for you for the first 15 minutes (nobody else can take it, and it is not offered to those waiting in line);
- nobody's request takes it from you unanswered. Idleness still frees it.

## Callsigns and the log

A shared station is on the air under one of two calls, and the server decides which:

- **The station call**, for a club call shared by its members. This is the default for every account.
- **Your own call**, where the admin has set your account to **OWN** (a licensed guest on a station lent to them). While you have the seat the station identifies as you, and the strip says so:

<img src="images/shared-station/seat-own-call.png" width="195" alt="SEAT yours, K2DEF: on the air under the holder's own call">

Every panel follows the call on the air: the CW and RTTY macros' `[CALL]`, FT8 / FT4, JS8, SSTV, packet, the FreeDV callsign. The MY CALL fields are read-only for everyone but an admin; the callsign on your account is the admin's to set, since it is a statement about a licence.

The [logbook](Logbook) records both: each QSO carries the call it was made under (`STATION_CALLSIGN`) and the operator who made it (`OPERATOR`), stamped by the server.

- You see the club log (the QSOs under the station call) and every QSO you logged yourself.
- QSOs you make under your own call are yours: only you and the admins see them.
- You edit and delete the QSOs you logged, with or without the seat. Admins change any.
- A [contest](Contesting) is set up by an admin (its callsign is the station's identity) and has its own log. With the seat and `operate` access you choose it in the LOG window, work it and log in it; visitors without a login see none of it.
- **Download new QSOs** gives you the new QSOs made under your own call, ready for your own LoTW; an admin gets the club's.
- Visitors without an account see no log.

## For the admin

### First run

Start the server with `--shared`. Its console and its log show a setup code; the first browser to enter it creates the admin account. There is no default password.

<img src="images/shared-station/setup-sheet.png" width="368" alt="First run: create the admin account">

Locked out later? `wfweb --shared --shared-reset-admin` prints a new code.

### Station settings

**YOU › STATION SETTINGS** (admins only) opens the Shared station window.

<img src="images/shared-station/you-menu.png" width="420" alt="The YOU menu: SCHEDULE, CHANGE PASSWORD, STATION SETTINGS, LOG OUT">

**NOW**: who has the seat, whether transmitting is allowed, and who is connected. **TAKE IT** and **CLEAR** act on a seat somebody else holds. **KICK** ends a connection and frees the seat if that browser had it; the account stays, so disable it in ACCOUNTS to keep someone out.

<img src="images/shared-station/settings-now.png" width="680" alt="The NOW tab">

**INHIBIT TX** stops every transmission (a browser's, rigctld's, the packet modem's own replies, the APRS beacon) and releases a key that is down; logging a QSO still works. Everyone then sees it in the strip:

<img src="images/shared-station/tx-inhibit.png" width="680" alt="TX INHIBIT in the station strip">

To close only some bands to transmitting, for everyone, admins included, press them under *Bands nobody transmits on* in the RULES tab. Tuning and listening there are not affected, and the strip names the band while the radio would transmit on one (in split, that is the band of the transmit VFO):

<img src="images/shared-station/tx-inhibit-band.png" width="680" alt="TX INHIBIT 20m in the station strip">

**ACCOUNTS**: add an account, set its callsign and level, set a new password (which ends that account's sessions and its API tokens), disable or delete. A changed level applies at once, to the pages that account has open too: lowered below `operate`, a key it holds is released; below `control`, it leaves the seat. **STATION / OWN** says what the station identifies as while the account has the seat: the station call, or the account's own callsign (which it then needs). **NOTES** is a line about the account that only admins see: a name, a membership number. Under each account a line says when it was last here (**connected now**, or *seen 2 h ago*: its browser, not a script with an API token) and when it last transmitted and where (*last TX 3 days ago, 14.074.000 USB*); only admins see it. A user name is 2 to 32 letters, digits, `.`, `_` or `-`; `anonymous` and `rigctld` are refused, being the audit log's names for a visitor and a local program. At the bottom, **EXPORT** saves every account to a file, password hashes included, so keep it private; **IMPORT** adds the accounts of such a file to this station and never changes one that exists.

<img src="images/shared-station/settings-accounts.png" width="680" alt="The ACCOUNTS tab">

**SCHEDULE**: reserve the seat. Start times are entered in your browser's time zone. Two slots may not overlap; one that would is refused and the window names the slot in the way. Deleting an account deletes its slots.

<img src="images/shared-station/settings-schedule.png" width="680" alt="The SCHEDULE tab">

**RULES**: every setting, each with a line saying what it does: whether visitors without a login are refused or may listen or tune (never transmit), how many connections at once, the TX time-out, TX inhibit and the bands nobody transmits on, and the seat's rules. A change applies at once, to those already connected too.

<img src="images/shared-station/settings-rules.png" width="680" alt="The RULES tab">

**AUDIT**: the audit log, newest first, in UTC. Narrow it to **TX**, **SEAT**, **LOGINS**, **ADMIN** or **LOG**, or to one account, visitors, local programs (rigctld) or the server itself; **OLDER** reads further back, as far as the log goes. A transmission is one line: who, frequency, mode and how long. The tab only reads: nothing in the page changes or shortens the log.

<img src="images/shared-station/settings-audit.png" width="680" alt="The AUDIT tab">

### Who did what

The server keeps an audit log: every login, connection, seat change, change of the call on the air, and every key-down with the account, address, frequency, mode and duration; CW sent through the radio's keyer, packet, APRS and a tune are named too. Admins read it in the AUDIT tab, from a browser they logged in with; an API token does not get it. The file itself, and the rest of the installation, is in [SHARED_STATION.md](https://github.com/adecarolis/wfweb/blob/master/SHARED_STATION.md).

### What it does not cover

- **rigctld**, if you switch it on for WSJT-X or a logger, takes no login and is not held to the seat: it tunes and keys whoever is sitting there. Leave it on localhost (the default). TX inhibit does hold for it.
- **A private session** keeps the audio and the scope from the others, not the frequency, the meters or decoded packet text.
- **API tokens** are for scripts that read the station and log. They never tune or key, and accounts are managed from a logged-in browser only. See [Working with Other Programs](Working-with-Other-Programs).
- **Voice and the audio modes**: the page uses the call on the air and does not let a member type another, but what is said into a microphone is the operator's own.

The station licensee remains responsible for what the station transmits. Give `operate` to licensed people you know.

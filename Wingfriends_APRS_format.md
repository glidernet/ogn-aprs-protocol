# OGNWFR APRS message specification

Wingfriends (https://wingfriends.com) is a logbook, sites and community app for paragliding and hang
gliding pilots, run by Trollstack AS in Norway. This describes the positions the Wingfriends server
sends to OGN for pilots who turned it on.

## 1 Identifiers and transport

* APRS-IS login: `WINGFRNDS`
* TOCALL: `OGNWFR`
* APRS source callsign: `WFR` followed by the six hex digits of the pilot's ID; `FLR` or `ICA`
  followed by the ID of the pilot's own instrument (section 3)
* software in the login line: `wingfriends-live 1.0`

```
user WINGFRNDS pass <passcode> vers wingfriends-live 1.0
```

Phones send to the Wingfriends server. The server holds one APRS-IS connection for all pilots, and
each sentence ends its path at `qOR` with no callsign after it. Phones never connect to OGN.

## 2 Position message

```
<prefix><address>>OGNWFR,qOR:/<time>h<latitude>/<longitude>'<course>/<speed>/A=<altitude> !W<precision>! id<identifier> <climb>fpm
```

* **prefix**, **address**: section 3.
* **time**: UTC, when the phone measured the position, never when it was sent.
* **latitude**, **longitude**: degrees and minutes to two decimals, the third in `!W..!`.
* **course**, **speed**: over the ground, in degrees and knots. North is `360`. `000/000`: not known.
* **altitude**: by GPS, in feet above the EGM96 geoid. A phone that gives height above the WGS84
  ellipsoid (Android) has it converted on the server. Never a pressure height. Without a GPS height,
  or below the sea, nothing is sent.
* **climb**: feet a minute, over about 8 seconds; left out when not known.

No turn rate, signal values, names, or fields of our own.

## 3 Identity and aircraft type

**A pilot with an instrument of their own** enters its ID in the app, and is sent under it, so that the
positions we send and those OGN hears by radio are one aircraft:

| The pilot's ID is | Callsign | Address type |
|---|---|---|
| a FLARM ID, or that of a FANET instrument | `FLR` + ID | `2` (FLARM) |
| the aircraft's ICAO address | `ICA` + ID | `1` (ICAO) |

OGN has no type for FANET. The ID of a FANET instrument (manufacturer and device, six hex digits) is sent
as a FLARM ID, the address type OGN receivers give it.

**Any other pilot** is given one ID and keeps it, with the callsign `WFR` + ID. It is drawn at random
from `F10000` to `F9FFFF`, outside the ICAO and FLARM ranges, and never one that is in the OGN Device
Database (DDB) at that time.

* Until the pilot registers it in the DDB, it is sent as a random ID, address type `0`.
* Once the DDB lists it as an OGN device, it is sent with address type `3`.

An ID of either kind that the DDB says is not to be tracked or identified is not sent, under that ID or
any other. The server downloads the DDB once a day.

| Activity | OGN aircraft type | detail byte, type 0 | type 1 | type 2 | type 3 |
|---|---|---|---|---|---|
| paragliding, speed flying, speed riding, soaring | `7` paraglider | `1C` | `1D` | `1E` | `1F` |
| hang gliding | `6` hang glider | `18` | `19` | `1A` | `1B` |
| paramotor, paramotor trike, powered hang glider | `8` powered aircraft | `20` | `21` | `22` | `23` |

Ground handling and kiting are not sent.

## 4 Consent

Off until the pilot turns OGN on, by name, after being told that the data is public. Only flights the
app records are sent, between its own detection of take-off and landing. Nothing received from others
is relayed.

## 5 Rate

* one position every 20 seconds while flying;
* sooner, never under 10 seconds apart, when the last position carried forward is more than 200 m or
  50 m in height off;
* nothing older than 30 seconds, and nothing queued: what cannot be sent at once is dropped;
* nothing on the ground.

The connection sends a keepalive every 10 minutes and reconnects after 5 seconds, doubling to 120.

## 6 Examples

As the server SENDS them: a paraglider with a random ID, a hang glider with a random ID whose course and
speed are not known, a paramotor whose ID is registered in the DDB, a paraglider with a FLARM, and a
paraglider with a FANET instrument, sent as FLARM. Clients receive them with `qAS,WINGFRNDS`.

```
WFRF3B12C>OGNWFR,qOR:/120000h6037.70N/00625.10E'090/017/A=004757 !W01! id1CF3B12C +098fpm
WFRF4D07E>OGNWFR,qOR:/120412h6038.11N/00624.37E'000/000/A=003940 !W52! id18F4D07E -256fpm
WFRF90A3F>OGNWFR,qOR:/121530h6036.92N/00627.48E'215/024/A=002310 !W38! id23F90A3F +059fpm
FLRDD5A01>OGNWFR,qOR:/130210h6037.12N/00626.40E'180/019/A=003620 !W74! id1EDD5A01 +217fpm
FLR112A3B>OGNWFR,qOR:/131045h6038.55N/00623.18E'042/021/A=004105 !W29! id1E112A3B -138fpm
```

# Nmea Mixer APRS format

Nmea Mixer (https://nmeamixer.dev4c.fr/) is an Android app that forwards
FLARM, OGN and other traffic to flight apps such as XCSoar, SeeYou Navigator
and SkyDemon. Its "Push to OGN" output also sends the position of the
aircraft the phone is in, so that the aircraft is visible on OGN maps and
apps where no ground station hears it. Push to OGN is off by default, and
nothing is sent until the pilot has entered the aircraft's device ID.

Positions are sent over the internet from the phone itself. There is no radio
and no ground station involved, so this is a non-receiving source and the
fields that only a receiver can know are omitted. Only the phone's own
aircraft is sent, never the traffic the app receives.

This document describes what the app sends. The feed starts on the test
network (port 15580).

## 1 Source and identifiers

* APRS-IS login: the source callsign of the aircraft (section 4), one login
  per aircraft
* TOCALL: `OGNMIX`
* APRS source callsign: `OGN`, `FLR` or `ICA` followed by the six hex digit
  address of the aircraft, depending on its address type (section 4)
* software identifier in the APRS-IS login: `NmeaMixer <version>`

```
user OGNA1B2C3 pass <APRS passcode> vers NmeaMixer <version>
```

The passcode is the APRS passcode of that callsign. Each phone logs in with
the callsign of its own aircraft and sends only that aircraft's sentences.

The app can either open its own APRS-IS connection for Push to OGN or reuse
the connection of its OGN input. When the input connection is reused, the
input logs in with the aircraft callsign and passcode instead of its
read-only login, and the login line also carries the input's range filter:

```
user OGNA1B2C3 pass <APRS passcode> vers NmeaMixer <version> filter r/<lat>/<lon>/<radius km>
```

Each sentence ends its path at `qOR`, with no callsign after it. The server
rewrites `qOR` and appends the login, which is the aircraft callsign, so
consumers see `...,qAR,OGNA1B2C3:` or `...,qAS,OGNA1B2C3:`.

The examples in section 7 and in `valid_messages/OGNMIX_NmeaMixer.txt` are
what the app SENDS. `aprsmsgs.txt` carries them in the form clients receive
them.

`OGNMIX` identifies version 1 of this format.

## 2 Which positions

Only the aircraft the phone is in, and only when all of these hold:

* Push to OGN is enabled in the app;
* a six hex digit device ID is set in the app's "My aircraft" settings.
  The app does not invent an ID; until one is set it sends nothing;
* the position is a current fix, not a last known position, and is at most
  30 seconds old when it is sent. Nothing is queued or replayed.

On the ground the aircraft is still sent, once a minute, so that a stopped
aircraft can be located.

## 3 Rate

The send interval is adaptive:

* in steady flight, one position every 20 seconds;
* sooner when the track changes by 15 degrees or more, the ground speed by
  5 m/s or more, the position lies 80 m or more from the last sent position
  carried forward, the aircraft sinks at 5 m/s or more
  (`<= -5.0 m/s`), or the vertical speed differs by 3 m/s or more from the
  vertical speed of the last sent fix
  (`|climb_rate - last_sent_climb_rate| >= 3.0 m/s`). At the threshold the
  interval is 10 seconds, and it halves again each time the deviation
  doubles, down to one position per second;
* while stationary (ground speed below 1.5 m/s, or no speed reported, and
  less than 80 m from the last sent position), one position every 60
  seconds.

The first valid fix after connecting is sent at once.

## 4 Identity and aircraft type

**Address.** The pilot enters the six hex digit device ID and its address
type in "My aircraft". The address type sets the callsign prefix and the
two low bits of the `id` detail byte:

| address type | bits | callsign |
| --- | --- | --- |
| OGN | 3 | `OGN` + address |
| FLARM | 2 | `FLR` + address |
| ICAO | 1 | `ICA` + address |
| Random | 0 | `OGN` + address |

An aircraft that already carries a FLARM or an ICAO address can therefore
send that address, and its track merges with the track the ground stations
hear from the same aircraft.

An `OGN` address (`address_type = 3`) must be allocated outside the ICAO
and FLARM address ranges and registered on `ddb.glidernet.org` for that
aircraft.

`Random` (`address_type = 0`) is for when the pilot does not know the
aircraft's real ID or does not have one. Some OGN clients ignore random
IDs.

**Aircraft type**, from "My aircraft", is written in bits 2-5 of the `id`
detail byte, with the OGN aircraft type codes (1 glider, 2 tow plane, 3
helicopter, 4 parachute, 5 drop plane, 6 hang glider, 7 paraglider, 8
powered aircraft, 9 jet, 10 UFO, 11 balloon, 12 airship, 13 UAV, 15 static
object; 0 unknown). The default is glider.

**Stealth and no-track** are always 0.

A glider with an OGN address has detail byte `07`, a glider with a FLARM
address `06`, a powered aircraft with an ICAO address `21`, a glider with
a Random address `04`, and a paraglider with a Random address `1C`.

## 5 Timestamp

In a position sentence, `HHMMSS` is the UTC instant at which the position
was measured. The app copies the time of the fix unchanged; the time the
sentence is sent never appears.

## 6 Altitude

`A=` is the altitude above the geoid in feet, which approximates altitude
above mean sea level. An NMEA GGA altitude is already above mean sea level
and is copied as is. A phone GNSS altitude is above the WGS84 ellipsoid, and
the geoid separation is subtracted when it is known.

## 7 Position message

```
<callsign>>OGNMIX,qOR:/<HHMMSS>h<lat><sym_table><lon><sym_code><course>/<speed>/A=<altitude> !W<xy>! id<detail><address>[ <climb>fpm][ <turn>rot][ FL<flight level>][ reg<registration>][ cn<contest number>][ type<model>]
```

* **lat**, **lon**: uncompressed APRS position, `DDMM.mmN` and `DDDMM.mmE`,
  with the third decimal of the minutes in the DAO `!W<xy>!`.
* **symbol**: `<sym_table>` is the APRS symbol table and `<sym_code>` the
  symbol code. The app always uses the primary table, so `<sym_table>` is
  always `/` and the position reads `<lat>/<lon><sym_code>`. The symbol
  code follows the aircraft type set in "My aircraft":

  | aircraft type | symbol |
  | --- | --- |
  | Unknown (0), Glider (1), Tow plane (2), Drop plane (5), Powered aircraft (8) | `/'` |
  | Helicopter (3) | `/X` |
  | Parachute (4), Hang glider (6), Paraglider (7) | `/g` |
  | Jet (9), UAV (13) | `/^` |
  | Balloon (11), Airship (12) | `/O` |
  | UFO (10) | `/z` |
  | Static object (15) | `/n` |
* **course**: ground track in degrees true, three digits. `000` when the fix
  has no track.
* **speed**: ground speed in knots, three digits. `000` when the fix has no
  speed.
* **altitude**: section 6, six digits. Omitted when the fix has no altitude.
* **detail**, **address**: section 4.
* **climb**: vertical speed in feet per minute, sign and three digits, from
  a straight-line fit of the altitude over the last 5 seconds. Omitted until
  at least 2 seconds of altitude samples are available.
* **turn**: rate of turn in half turns per minute, from the track change
  between the previous and the current fix. Omitted below 1.5 m/s (about 3
  kt) ground speed, where the track is noise, so it is absent while
  stationary.
* **FL**: pressure altitude from the phone barometer, in hundreds of feet,
  with two decimals. Present only when a barometer sample less than 5
  seconds old exists.
* **reg**, **cn**, **type**: optional registration, contest number and
  aircraft model, appended periodically at the end of the comment
  (section 8).

Deliberately not sent: signal strength, frequency offset and error count
(`dB`, `kHz`, `e`), because no radio reception took place.

What the app sends to the APRS server (addresses and positions are
invented; a glider with an OGN address: the first position after connecting,
stationary on the ground, carrying the registration, contest number and
model; just after release, then thermalling four seconds apart because the
track keeps changing):

```
OGNA1B2C3>OGNMIX,qOR:/100502h4542.07N/01131.80E'000/000/A=001180 !W26! id07A1B2C3 regF-CHOT cnAB typeLS8
OGNA1B2C3>OGNMIX,qOR:/100742h4542.24N/01131.96E'312/041/A=001460 !W68! id07A1B2C3 +118fpm
OGNA1B2C3>OGNMIX,qOR:/100802h4542.31N/01131.91E'358/039/A=001505 !W57! id07A1B2C3 +354fpm +4.8rot
OGNA1B2C3>OGNMIX,qOR:/100806h4542.31N/01131.88E'052/038/A=001528 !W94! id07A1B2C3 +413fpm +5.1rot
OGNA1B2C3>OGNMIX,qOR:/100826h4542.35N/01131.81E'190/040/A=001660 !W42! id07A1B2C3 +394fpm +4.9rot
```

On a glide, with the barometer flight level, and after landing on the
one-a-minute stationary rate:

```
OGNA1B2C3>OGNMIX,qOR:/102215h4543.92N/01129.34E'095/058/A=005240 !W60! id07A1B2C3 -276fpm -0.2rot FL52.40
OGNA1B2C3>OGNMIX,qOR:/104910h4542.05N/01131.82E'000/000/A=001175 !W71! id07A1B2C3 +000fpm regF-CHOT cnAB typeLS8
```

A glider with a FLARM address, and a powered aircraft with an ICAO address:

```
FLRDD89C9>OGNMIX,qOR:/111530h4607.21N/00612.06E'205/044/A=006120 !W89! id06DD89C9 -315fpm -0.1rot regHB-3157 typeDiscus_2c
ICAA8CBA8>OGNMIX,qOR:/113045h4614.13N/00606.55E'070/092/A=003480 !W02! id21A8CBA8 -059fpm +0.3rot regF-GABC
```

A paraglider with a Random address (detail byte `1C`, symbol `/g`):

```
OGN5D3E91>OGNMIX,qOR:/114520h4548.62N/00605.41Eg214/018/A=004860 !W35! id1C5D3E91 -142fpm +0.4rot regF-PARA
```

What an APRS client receives for the first sentence and for the paraglider
sentence:

```
OGNA1B2C3>OGNMIX,qAS,OGNA1B2C3:/100502h4542.07N/01131.80E'000/000/A=001180 !W26! id07A1B2C3 regF-CHOT cnAB typeLS8
OGN5D3E91>OGNMIX,qAS,OGN5D3E91:/114520h4548.62N/00605.41Eg214/018/A=004860 !W35! id1C5D3E91 -142fpm +0.4rot regF-PARA
```

## 8 Registration, contest number and model

The app sends no separate status sentence. Instead, some position sentences
carry the registration, contest number and aircraft model as optional
tokens at the end of the trailing comment.

The app never broadcasts data pulled from the OGN Device Database (DDB).
These tokens come only from the optional fields the pilot entered in
"My aircraft", which are all empty by default:

* **reg**: the aircraft registration, from the "Callsign / Registration"
  field.
* **cn**: the contest number, from the "Contest number" field.
* **type**: the aircraft model, from the "Aircraft model" field.

Each user-entered token is sent only when the OGN DDB entry for the current
device ID does not already contain a value for that field, or when the
device ID is not in the DDB, which includes Random addresses. A blank user
field is never sent and never falls back to a DDB value.

These tokens are appended to the first position sent after connecting, to
the first position sent after the device ID, registration, contest number or
model changes, and then to the next position sent once about 5 minutes have
passed since the last position that carried them. All other position
sentences are sent without them. A token whose value is empty, or whose
field the DDB entry already holds, is left out, and no token is appended
when none of the three is sent. Spaces inside a value are replaced by
underscores.

Because these tokens travel inside a position sentence, they carry
coordinates and pass APRS-IS range filters together with the position.

Examples are in section 7: the first position after connecting (`100502h`),
the position after landing (`104910h`, more than 5 minutes after the first
one), the FLARM glider with no contest number, the powered aircraft with
the registration only, and the paraglider with a Random address and the
registration only.

## 9 Connection

The app keeps one APRS-IS connection open and resolves `aprs.glidernet.org`
on every connect. While the connection is up it sends a keepalive every 4
minutes:

```
# NmeaMixer <version>
```

The default server is `aprs.glidernet.org`, port 14580. The feed goes to the
test port 15580 first. Only after OGN has validated it does the app use
port 14580.

## Contact

Sébastien Chaumontet, nmeamixer@dev4c.fr, https://nmeamixer.dev4c.fr/

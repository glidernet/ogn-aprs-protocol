# Aeromigo APRS format

Aeromigo (https://aeromigo.com) is a flight instrument app for paraglider and
hang glider pilots on the iPhone. A pilot can turn on the Open Glider Network
in the app; the Aeromigo server then forwards the pilot's position from
takeoff to landing.

This document describes what the Aeromigo server sends. The feed is not in
service yet. It starts on the test network (port 15580).

## 1 Source and identifiers

* APRS-IS login: `AEROMIGO`
* TOCALL: `OGNAMG`
* APRS source callsign: `AMG` followed by the six hex digits of the address
  (section 4), for example `AMGB1A2B3`
* software identifier in the APRS-IS login: `Aeromigo-Live 1.0`

```
user AEROMIGO pass <password> vers Aeromigo-Live 1.0
```

The phones never connect to OGN. They send their GNSS positions to the
Aeromigo server, and that server holds one long-lived APRS-IS connection and
sends for all pilots. Each packet ends its path at `qOR`, with no callsign
after it; the APRS server rewrites it and appends the login.

The examples in section 6 and in `valid_messages/OGNAMG_Aeromigo.txt` are what
the Aeromigo server SENDS. `aprsmsgs.txt` carries them in the form clients
receive them.

## 2 Which positions

* Only pilots who turned the Open Glider Network on in the app. It is off by
  default, and the app says that anyone sees the position and may keep it.
* Only the user of the app. Other aircraft that the pilot's instrument hears
  by radio are never forwarded.
* Only paragliders and hang gliders.
* Only while the pilot is flying, plus one last position at the landing. The
  first position goes about a minute after takeoff.
* Never under an address that is set to "not tracked" in the OGN Device
  Database (section 4).
* A pilot whose own FLARM or FANET instrument has just been heard by an OGN
  receiver beside them is not sent, if the app knows the radio ID of that
  instrument.
* Only positions with a GNSS altitude from 0 to 12000 m and a ground speed up
  to 45 m/s. A position too far from the one before is not sent.

## 3 Rate

* in flight: at most one sentence every 20 seconds per pilot;
* in the air but standing still: one sentence a minute;
* at the landing: one last sentence;
* on the ground: nothing.

The time in the sentence is always the time of the GNSS fix. The server compares
the clock of every phone with its own and corrects it if it is wrong. A fix older
than 5 minutes is dropped. The server queues nothing: a position that cannot be
sent at once is dropped too.

The server sends the keepalive `# Aeromigo-Live 1.0` every 10 minutes. After a
disconnection it resolves `aprs.glidernet.org` again.

## 4 Identity and aircraft type

**A pilot with a FLARM or FANET instrument** is sent under the address of that
instrument, so that OGN sees one aircraft and not two. The app reads the address
from the connected instrument, or the pilot types it in. The address type is `2`
(FLARM), or the type that the address has in the OGN Device Database: `1`
(ICAO), `2` (FLARM) or `3` (OGN). A pilot who has registered an OGN address of
their own can type it in the same way.

The address of an instrument is not used if

* it is set to "not tracked" in the OGN Device Database;
* OGN has just heard it where this pilot cannot be, so it was typed in wrong;
* another Aeromigo pilot in the air is already sent under it.

**Everybody else** gets a random address with address type `0`. It is drawn from
`B00000`-`BFFFFF`, outside the ranges assigned to ICAO and to FLARM addresses,
and only if the OGN Device Database has no entry for it. It stays the same for
the whole flight, the next flight has a new one, and it is not registered.

The address is chosen once, at the first sentence of a flight.

**Aircraft type:** `7` for a paraglider, `6` for a hang glider. Both use the
symbol `/g`.

**Stealth and no-track** are always 0. A pilot who does not want to be seen is
not sent.

## 5 Privacy

The sentence carries no name, wing model, phone identifier or Aeromigo account.
The pilot's choice goes with every position from the phone to the server, so
nothing more is sent once it is turned off.

## 6 Sentence format

```
AMG<address>>OGNAMG,qOR:/<HHMMSS>h<lat>/<lon>g<course>/<speed>/A=<altitude> !W<a><b>! id<detail><address> <climb>fpm
```

* `<HHMMSS>h`: time of the GNSS fix in UTC, not the time of sending
* `<lat>/<lon>`: WGS84, degrees and minutes; `!W<a><b>!` carries the third
  decimal of the minutes of latitude and longitude
* `<course>/<speed>`: track over the ground in degrees, `001`-`360`, and ground
  speed in knots. A pilot standing still is sent as `360/000`
* `/A=<altitude>`: GNSS altitude above mean sea level in feet
* `id<detail><address>`: the aircraft type and the address type, then the
  address:

| Address type | Paraglider | Hang glider |
| --- | --- | --- |
| 0, random | `1C` | `18` |
| 1, ICAO | `1D` | `19` |
| 2, FLARM | `1E` | `1A` |
| 3, OGN | `1F` | `1B` |

* `<climb>fpm`: climb rate in feet per minute

There are no fields specific to Aeromigo. Turn rate and GNSS accuracy are not
sent. Signal strength, frequency offset and error count are absent, because
nothing was received by radio.

What the Aeromigo server SENDS: a paraglider climbing, the same paraglider 20
seconds later, a hang glider on glide, a paraglider with a FLARM instrument, and
the first paraglider's last position at the landing.

```
AMGB1A2B3>OGNAMG,qOR:/093008h3631.81N/02908.40Eg271/018/A=004921 !W17! id1CB1A2B3 +236fpm
AMGB1A2B3>OGNAMG,qOR:/093028h3631.81N/02908.28Eg272/018/A=005000 !W34! id1CB1A2B3 +236fpm
AMGB90C4E>OGNAMG,qOR:/093102h3632.64N/02910.09Eg204/030/A=006266 !W63! id18B90C4E -276fpm
AMG20FFF1>OGNAMG,qOR:/093115h3633.10N/02909.42Eg118/021/A=005840 !W08! id1E20FFF1 -178fpm
AMGB1A2B3>OGNAMG,qOR:/101240h3632.98N/02906.91Eg360/000/A=000013 !W58! id1CB1A2B3 +000fpm
```

What an APRS client RECEIVES for the first of them:

```
AMGB1A2B3>OGNAMG,qAS,AEROMIGO:/093008h3631.81N/02908.40Eg271/018/A=004921 !W17! id1CB1A2B3 +236fpm
```

Addresses and positions in the examples are invented.

# AeroNav APRS format

AeroNav VFR (https://aeronav-vfr.com) is a moving-map app for VFR pilots, for iPhone, iPad and Android. It shows the
aircraft on the aeronautical chart with airspace, weather and NOTAM, and the live OGN traffic around it. A pilot who
turns on "Show me on OGN" also shares the position of their own aircraft, so that other users of OGN can see it.

This document describes what the AeroNav server sends. Nothing has been sent yet. The first packets go to the test
network (port 15580).

## 1 Source and identifiers

* APRS-IS login: `AERONAV`
* TOCALL: `OGNANV`
* APRS source callsign: `ICA` followed by the ICAO 24-bit address when the pilot entered it, otherwise `ANV` followed by
  six hex digits (section 4)
* software name and version on the login line: `AeroNav-Server 1.0`

```
user AERONAV pass <password> vers AeroNav-Server 1.0
```

The phones send their fixes to the AeroNav server, never to the OGN APRS servers. The server holds one APRS connection
and sends for all pilots. The path of each sentence ends at `qOR`, with no name after it.

## 2 Which positions

Only the aircraft the phone is in, and only when all of these hold:

* the pilot turned sharing on in the settings. It is off by default, and the app says that the position becomes public
  before it is turned on;
* the app is in flight mode, which the pilot starts with the FLY button;
* the aircraft has taken off: the phone has been at least 100 ft above the terrain for 3 seconds since flight mode was
  started. The initial climb and circuits are included, cars and phones left in flight mode on the ground are kept out;
* the fix comes from the phone's GNSS receiver. Positions simulated by software are not sent, on either platform;
* the horizontal accuracy is 100 m or better, and the altitude is known;
* the fix is at most 15 seconds old when the server receives it. The phone keeps nothing for later while it has no
  coverage.

After landing the aircraft is still sent, once a minute, for at most two hours or until the pilot ends flight mode, with
its flying type and symbol.

The server checks each fix again: time, value ranges, a jump that no aircraft could have flown, and the same ICAO address
reported from two distant places. A fix that fails is not sent.

## 3 Rate

* in flight at most one sentence every 20 seconds per aircraft;
* sooner, but never less than 5 seconds after the last one, when the fix lies more than 300 m from the last sent position
  carried forward, when the track changed by more than 30°, or when the climb rate changed by more than 500 ft/min;
* on the ground one sentence a minute.

Both the phone and the server apply these limits.

## 4 Identity

An aircraft whose pilot entered its ICAO 24-bit address is sent with that address and address type 1 (ICAO).

Otherwise the server draws a random ID for the installation and sends it with address type 0 (random). The ID is drawn from
space that ICAO has not allocated to any State and where no FLARM addresses are found, so it cannot equal the address of
another aircraft, and an ID that is already in the OGN Device Database is never drawn. No range is reserved for AeroNav.

The app shows the ID to the pilot and invites them to register it for their aircraft at https://ddb.glidernet.org/ as an
OGN device. Only once the Device Database lists it as an OGN device is it sent with address type 3 (OGN). The server reads
the Device Database once a day.

A device that the Device Database marks as not tracked is not sent. The stealth and no-tracking bits are always 0: a pilot
who does not want to be seen leaves sharing off, and nothing is sent.

The pilot chooses the aircraft type in the app:

| choice in the app | OGN aircraft type | symbol |
| --- | --- | --- |
| aeroplane, ultralight (default) | 8 | `/'` |
| glider, motor glider | 1 | `/g` |
| tow plane | 2 | `/'` |
| helicopter, gyrocopter | 3 | `/X` |
| hang glider, trike | 6 | `/g` |
| paraglider, paramotor | 7 | `/g` |
| balloon | 11 | `/O` |

## 5 Position message

```
<callsign>>OGNANV,qOR:/<HHMMSS>h<lat><table><lon><symbol><course>/<speed>/A=<altitude> !W<xy>! id<detail><address> <climb>fpm[ gps<h>x<v>]
```

* **HHMMSS**: the UTC instant at which the phone measured this fix. The server copies it unchanged. The time at which the
  server received or sent the fix never appears.
* **lat**, **lon**: `DDMM.mmN` and `DDDMM.mmE`, with the third decimal of the minutes in `!W<xy>!`.
* **course**: ground track in degrees true. North is `360`; `000` means that the track is not known.
* **speed**: ground speed in knots.
* **altitude**: height above the geoid in feet. A fix below 0 ft is not sent, because the field has no sign.
* **detail**, **address**: the `id` field, detail byte `STttttaa` and the address of section 4.
* **climb**: vertical speed in feet per minute, from the GNSS altitude of the last 10 seconds.
* **gps**: horizontal and vertical accuracy in metres as the phone reports them. Left out when the phone gives no vertical
  accuracy.

Not sent: turn rate, signal strength, frequency offset and error count, names, registrations, and anything that identifies
the phone. No new field is added.

What the server sends to the APRS server:

```
ANVB284D1>OGNANV,qOR:/104212h4507.40N/02539.25E'198/097/A=003500 !W79! id23B284D1 -064fpm gps4x7
ICA4A1234>OGNANV,qOR:/104240h4631.10N/02448.55Eg305/058/A=003215 !W27! id054A1234 +236fpm gps5x9
```

The first is a powered aircraft with an ID registered in the Device Database, the second a glider with an ICAO address.
Without the registration the first one would carry `id20B284D1`. What an APRS client receives:

```
ANVB284D1>OGNANV,qAS,AERONAV:/104212h4507.40N/02539.25E'198/097/A=003500 !W79! id23B284D1 -064fpm gps4x7
ICA4A1234>OGNANV,qAS,AERONAV:/104240h4631.10N/02448.55Eg305/058/A=003215 !W27! id054A1234 +236fpm gps5x9
```

## 6 Connection

The server resolves `aprs.glidernet.org` on every connection and does not keep the address. While the connection is up it
sends this keepalive every 10 minutes:

```
# AeroNav-Server 1.0
```

The connection is closed after 15 minutes in which no aircraft is shared, and opened again for the next flight.

The feed goes to the test port 15580 first. It moves to port 14580 only after OGN has validated it.

## 7 Privacy

The server stores no positions. For each installation it keeps a random identifier and the ID drawn for it.

## Contact

contact@aeronav-vfr.com, https://aeronav-vfr.com

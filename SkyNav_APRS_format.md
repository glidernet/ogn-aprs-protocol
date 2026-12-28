# SkyNav APRS format

SkyNav (https://skynav.co.in) is a free, non-commercial flight computer for
paragliding and hang gliding, for Android and iPhone (Kotlin Multiplatform).
Pilots can share their position while flying with other SkyNav pilots and on a
live link. A pilot who also turns on **Show me on OGN** (off by default) is
forwarded to OGN, so that pilots with FANET or FLARM devices and every other OGN
consumer can see them. SkyNav also reads OGN to show other paragliders and hang
gliders to its pilots, and follows the OGN data usage rules and the OGN Device
Database choices when it does.

This document describes what the SkyNav server sends. The first packets go to
the test network (port 15580); production only after OGN has validated the
format.

## 1 Source and identifiers

* APRS-IS login: `SKYNAV`
* TOCALL: `OGNSKN`
* APRS source callsign: `SKN` followed by the six hex digit OGN address of the
  pilot (section 4)
* software identifier in the APRS-IS login: `SkyNav 1.0`

```
user SKYNAV pass <password> vers SkyNav 1.0
```

The phones send their fixes to the SkyNav server (a Cloudflare Worker with a
Durable Object, about every 10 s while flying). The server is the only thing
that talks to OGN: it holds one APRS connection while any pilot is sending,
applies the rules below and forwards the positions. Phones never connect to
OGN. The connection is closed after 5 minutes without a position to send and
opened again for the next one, so no keepalive is needed; the host name is
resolved again on every connect.

## 2 Sentences

What the SkyNav server sends (path ending in `qOR`):

```
SKNA51E3C>OGNSKN,qOR:/084000h1847.11N/07327.12Eg245/015/A=004429 !W86! id1CA51E3C +413fpm FNT11 Name="Asha Rao"
```

What an APRS client receives:

```
SKNA51E3C>OGNSKN,qAS,SKYNAV:/084000h1847.11N/07327.12Eg245/015/A=004429 !W86! id1CA51E3C +413fpm FNT11 Name="Asha Rao"
```

(`qAR,SKYNAV` further along the network.) More examples, flying and on the
ground, are in [valid_messages/OGNSKN_SkyNav.txt](valid_messages/OGNSKN_SkyNav.txt)
(sent) and [aprsmsgs.txt](aprsmsgs.txt) (received).

Fields:

* `084000h` the UTC time the phone measured that fix (section 3)
* `1847.11N/07327.12E` position, `/` symbol table, symbol `g`; `!W86!` the third
  decimal of the minutes
* `245/015` course over ground (degrees) and ground speed (knots). In flight the speed
  is the distance from the pilot's previous position over the time between the two
  fixes (the positions this sentence and the one before carry), so it agrees with the
  track; on the ground it is the phone's GPS speed
* `A=004429` GPS altitude in feet (section 3)
* `id1CA51E3C` details byte and address: address type 0 (random, section 4),
  aircraft type 7 paraglider (`id18…` for a hang glider, 6), stealth and no-track 0
  (a pilot who does not want to be seen does not turn on sharing, and then nothing
  is sent)
* `+413fpm` climb rate, measured by the phone (barometer where the phone has one)
* `FNT11` / `FNT7x` the pilot's status, with the codes FANET uses on OGN
  (`OGNFNT`), so readers that already understand FANET status read it the same
  way:
  * `FNT11` flying
  * `FNT79` landed well (sent once when the flight ends)
  * `FNT78` need a ride, `FNT71` walking, `FNT72` in a vehicle
  * `FNT7C` need technical support, `FNT7D` need medical help, `FNT7E` distress
    call — chosen by the pilot in the app after landing; the last two are asked
    once more before they are sent
* `Name="Asha Rao"` the pilot's name as they entered it in the app (printable
  characters only, at most 32), as FANET devices send it. Sent on a pilot's first
  sentence and then at most once every 5 minutes, not on every position

Not sent: signal strength, frequency offset and bit errors (nothing is received
by radio), turn rate and GPS accuracy (not yet measured by the app).

## 3 Time and altitude

The `HHMMSS` field is the time of the phone's GPS fix in that sentence, which the
phone sends with the fix; the server copies it through and never writes the time
it received or sent the position. The altitude is the phone's GPS altitude above
the geoid (mean sea level), converted to feet.

## 4 Identity

Pilots are not registered in the OGN Device Database, so SkyNav sends them with
**random addresses (address type 0)**. Each pilot's address is made on the server
from the random id of their app install (a hash; no personal data in it), so it
stays the same from flight to flight. Before it is used it is checked against
the OGN Device Database: an address registered there is skipped and the next
candidate taken, so nobody appears as somebody else's aircraft.

OGN addresses (type 3) are not used: they may only be allocated outside the ICAO
and FLARM ranges, and only when the ID is registered on
https://ddb.glidernet.org/ for that aircraft. If SkyNav later lets a pilot enter
an OGN ID they have registered there, it will be sent as type 3 for that pilot
only, under those rules.

We know some applications ignore random IDs; the pilot's name (`Name="…"`)
still identifies them where it is shown.

## 5 When, and how often

* Only for pilots who turned on both **Share my position while flying** and
  **Show me on OGN** in the app (both off by default).
* Flying: one position every 20 s per pilot at most. Sooner (never more than
  one a second) only when the pilot leaves the path expected from the last
  position sent: more than 150 m from where its track, ground speed and climb
  rate put them, or more than 50 m above or below (a spiral dive, a big sink, a
  sharp turn).
* After landing: one position with `FNT79`. If the pilot then chooses a ground
  status (a ride, help…), one position when chosen and then about one a minute
  while it asks for something; changing it back to "landed well" sends one more,
  then nothing.
* `FNT72` (in a vehicle) is sent as ground support: aircraft type E in the `id`
  field (`id38…`) and symbol `/>` (car).

## 6 Privacy

The pilot opts in, in the app, for OGN separately from SkyNav's own sharing.
The app tells them that OGN is public. Nothing is sent when they turn it off.
When reading OGN, SkyNav hides stealth and no-track devices and devices marked
"not tracked" in the OGN Device Database, shows names and registrations only
where the database allows, and keeps nothing older than 24 hours.

## Contact

skynav.support@gmail.com — https://skynav.co.in

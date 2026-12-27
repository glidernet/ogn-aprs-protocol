# Darkstar APRS format

Darkstar is the server behind a phone app (Android and iOS) for paraglider and
hang glider pilots in UK flying clubs. The app shows a pilot the airspace, the
wind and where their friends are. A pilot who chooses to can have their own
position forwarded to OGN, so that people outside the club can see them too.

The app does not have its final name yet. Darkstar is the developer's name, and
the login and the TOCALL use it so that they stay the same whatever the app is
called.

This document describes what the server will send. Nothing is sent yet; the
format is documented before the first packet goes out, and the first packets go
to the test network (port 15580).

## 1 Source and identifiers

* APRS-IS login: `DARKSTAR`
* TOCALL: `OGNDKS`
* APRS source callsign: `DKS` followed by a six hex digit address, or `FLR`
  or `FNT` followed by the address of the pilot's own FLARM or FANET device
  (section 4)
* software identifier in the APRS-IS login: `Darkstar-Server <version>`

```
user DARKSTAR pass <password> vers Darkstar-Server 1.0
```

The phones send their fixes to the server, not to APRS-IS. The server holds one
APRS-IS connection for all pilots, so each packet carries the client-side
construct `qOR` with no callsign after it. The APRS server rewrites it to `qAS`
followed by the login, and consumers see `...,qAS,DARKSTAR:`.

`OGNDKS` identifies version 1 of this format.

## 2 Which positions

Only the pilot's own position, and only when all of these hold:

* the pilot has turned on sending to OGN. It is a switch of its own, separate
  from sharing with their club. It is off by default, and it says that the
  position becomes public;
* the app has detected a takeoff and has not yet detected the landing. Nothing
  is sent on the walk up, in the car or after landing;
* the fix comes from the phone's GNSS;
* the fix is at most 60 seconds old when the server forwards it. The app keeps
  older fixes for the club's own map when there is no mobile signal, but they
  are never forwarded to OGN late;
* the OGN Device Database does not mark the address as not to be tracked. Until
  the server has a copy of the database, it forwards nothing.

No other traffic is relayed, and nothing taken from OGN is sent back.

## 3 Rate

At most one position every 20 seconds per pilot.

## 4 Identity and aircraft type

**A pilot with a FLARM or FANET device** is sent with that device's address and
address type 2, with the callsign prefix an OGN receiver gives it: `FLR` for
FLARM, `FNT` for FANET. The two tracks then belong to one aircraft. An address
that the pilot typed is not enough, because a typing error would put them on
somebody else's aircraft. It is used once the server has seen that device on OGN
next to the pilot's phone during a flight. Until then nothing is sent for that
pilot.

**A pilot with neither** is sent with a random address, address type 0 and the
callsign `DKS` + address. The server draws a new one for each flight, from
`000001` to `FFFFFE`. It is checked against the OGN Device Database: a
registered one is discarded and another is drawn. Some applications ignore
random addresses, so these pilots do not appear everywhere.

**A pilot who has registered an OGN address** for their aircraft in the OGN
Device Database is sent with that address, address type 3 and the callsign
`DKS` + address. The server never allocates an OGN address itself. It uses one
only while the database lists it as an OGN address.

**Aircraft type** is the one the pilot flies: paraglider (7) or hang glider (6).
Both use the symbol `/g`.

**Stealth and no-track** are always 0. A pilot who does not want to be seen
turns sending off, and then nothing is sent.

## 5 Privacy

The sentence carries the address, the position and the motion. It has no name,
no email address, no club and no identifier of the phone. A random address
changes with every flight, so it does not link one flight to the next.
Registration details appear next to an address only if the pilot has registered
it in the OGN Device Database.

## 6 Position message

```
<callsign>>OGNDKS,qOR:/<HHMMSS>h<lat>/<lon>g<course>/<speed>/A=<altitude> !W<xy>! id<detail><address>[ <climb>fpm][ gps<h>x<v>]
```

* **HHMMSS**: the UTC time at which the phone's GNSS measured this fix, copied
  through unchanged. Never the time the server received or sent it.
* **lat**, **lon**: uncompressed APRS position, `DDMM.mmN` and `DDDMM.mmW`, with
  the third decimal of the minutes in `!W<xy>!`.
* **course**: ground track in degrees, three digits.
* **speed**: ground speed in knots, three digits. `000/000` means that neither
  is known.
* **altitude**: GNSS altitude above mean sea level in feet, six digits. Not the
  barometric altitude. iOS reports it above mean sea level. Android reports it
  above the WGS84 ellipsoid, and the geoid separation is subtracted. A fix that
  has no altitude, or one below sea level, is not sent.
* **detail**, **address**: the `id` field, with the aircraft type and address
  type of section 4. A paraglider with a random address is `id1C...`, a hang
  glider with one is `id18...`, a paraglider with a FLARM or FANET address is
  `id1E...`, a paraglider with a registered OGN address is `id1F...`.
* **climb**: vertical speed in feet per minute, sign and three digits. Omitted
  when it is not known.
* **gps**: horizontal and vertical GNSS accuracy in metres, as the phone reports
  them. Omitted when the phone gives no vertical accuracy.

Deliberately not sent: signal strength, frequency offset and error count,
because no radio reception took place, and the turn rate, because the phone does
not send it to the server.

What the server SENDS, a paraglider in a thermal:

```
DKSB3A71C>OGNDKS,qOR:/131020h5053.11N/00006.24Wg041/017/A=001523 !W42! id1CB3A71C +295fpm gps5x8
```

What an APRS client RECEIVES:

```
DKSB3A71C>OGNDKS,qAS,DARKSTAR:/131020h5053.11N/00006.24Wg041/017/A=001523 !W42! id1CB3A71C +295fpm gps5x8
```

More examples of what the server sends are in
`valid_messages/OGNDKS_Darkstar.txt`.

## 7 Connection

The server looks up `aprs.glidernet.org` on every connect and does not reuse the
address of an earlier connection. While the connection is up it sends a
keepalive every 10 minutes:

```
# Darkstar-Server 1.0
```

The feed goes to the test port 15580 first. It moves to port 14580 only after
OGN has validated it.

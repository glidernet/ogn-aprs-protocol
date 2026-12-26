# Cloudbase APRS format

Cloudbase (https://flycloudbase.de/en/) is a cross-country flight assistant for
glider pilots, an app for iOS and Android with a moving map and a flight
computer that works offline in flight. It reads the glider's FLARM, directly
or through the flight computer the FLARM is wired to, and shows the FLARM
traffic and the OGN traffic around the glider.

The app sends positions to the Cloudbase backend. The backend validates and
rate-controls them and forwards them to OGN over one central persistent
APRS-IS connection. Phones never open a connection to OGN.

Two kinds of positions are forwarded:

* **own position:** the glider the app flies in, so that a pilot who is out
  of reach of the ground stations still leaves one continuous track;
* **relayed traffic:** FLARM aircraft that the glider's own FLARM received by
  radio. A glider low in a valley or far from the next ground station is
  often still heard by another glider nearby. Relaying it makes its last
  position visible on OGN, which is what a search needs.

A relayed position is forwarded only where OGN does not already have the
aircraft (section 6.3).

Nothing is sent yet. The format is documented before the first packet goes
out, and the first packets go to the test network (port 15580).

Cloudbase is not related to the MyCloudbase Tracker (TOCALL `OGNMYC`).

## 1 Identifiers and transport

* APRS-IS login: `CLOUDBASE`
* TOCALL: `OGNCLB`
* software identifier in the APRS-IS login: `Cloudbase-Backend 1.0`
* APRS source callsign: the aircraft the position belongs to. `FLR` or `ICA`
  followed by the aircraft's six hex digit radio address, or `CLB` followed by
  a random address for a glider that has none (section 3)

```
user CLOUDBASE pass <password> vers Cloudbase-Backend 1.0
```

The backend ends the path of each packet with the client-side construct `qOR`
and no callsign after it. The APRS-IS server rewrites it to `qAS` followed by
the login, and consumers see `...,qAS,CLOUDBASE:`. Relayed traffic carries
`RELAY*` before `qOR` (section 2).

Every example in this document is shown twice:

* **SEND** is the sentence the backend sends to APRS-IS;
* **RECV** is the sentence an APRS client receives.

`OGNCLB` identifies version 1 of this format.

The backend keeps a second, receive-only APRS-IS connection (passcode `-1`)
for the app's traffic display and for the duplicate suppression in section
6.3. That connection never sends a position.

## 2 Position message

The backend sends only complete position lines in this one form:

```
<prefix><address>>OGNCLB[,RELAY*],qOR:/<timestamp>h<latitude><table><longitude><symbol><course>/<speed>/A=<altitude> !W<precision>! id<identifier>[ <climb>fpm][ <turn>rot]
```

* **prefix**, **address**: section 3.
* **RELAY\***: present on relayed traffic, absent on the own position. The
  relaying glider is not named.
* **timestamp**: UTC `HHMMSS` of the fix (section 6.1).
* **latitude**, **longitude**: uncompressed APRS position, `DDMM.mmN` and
  `DDDMM.mmE`.
* **table**, **symbol**: `/'` for a glider and for any other aircraft, `/g`
  for a relayed paraglider or hang glider.
* **course**: ground track in degrees true, three digits.
* **speed**: ground speed in knots, three digits. `000/000` means that
  neither is known.
* **altitude**: height above the geoid in feet, six digits. A position whose
  altitude would be negative is not sent, because parsers read this field as
  unsigned.
  * Own position: the GNSS altitude of the fix. From a FLARM or a flight
    computer it is the altitude field of the GGA sentence, without the geoid
    separation. From the phone it is the altitude above mean sea level; on
    Android, where the GNSS height is above the WGS84 ellipsoid, the EGM96
    geoid separation is subtracted first. Never the barometric altitude, so
    that the track matches what the same FLARM sends through a ground station.
  * Relayed traffic: the own GNSS altitude plus the relative vertical
    distance to the target from the `$PFLAA` sentence.
* **precision**: the third decimal of the latitude and longitude minutes, as
  in OGN-flavoured APRS.
* **identifier**: eight hex digits, the detail byte `STttttaa` followed by the
  address:
  * stealth and no-track are always 0, because such an aircraft is not sent
    at all (section 4);
  * aircraft type `tttt`: section 3;
  * address type `aa`: section 3.

  A glider with a FLARM address gives `id06…`, with an ICAO address `id05…`,
  with a random address `id04…`.
* **climb**: vertical speed in feet per minute, sign and three digits.
  * Own position: from the GNSS altitude over at least 3 seconds. Not a total
    energy or netto vario.
  * Relayed traffic: the climb rate of the `$PFLAA` sentence. Omitted when
    the sentence carries none.
* **turn**: own position only. Rate of turn in half-turns per minute, from
  the ground track over the last 5 seconds, positive to the right. Omitted on
  the ground, where the track is noise, and on relayed traffic: most targets
  carry no turn rate, and `+0.0rot` would claim straight flight in a thermal.

Deliberately not sent:

* **signal strength, frequency offset, error count and received power**
  (`dB`, `kHz`, `e`, `dBm`). The backend receives nothing by radio. For
  relayed traffic the FLARM reports only an RSSI, not the signal-to-noise
  ratio the `dB` field carries, and a relayed position would otherwise count
  towards some receiver's range statistics;
* **GPS accuracy** (`gps`), software and hardware versions, and any hardware
  identifier of the phone or the FLARM;
* **names, registrations and status packets.** No name is sent, neither the
  pilot's own nor any relayed pilot's.

Cloudbase adds no field of its own.

## 3 Identity and aircraft type

### 3.1 Own position

The address is the first of these that applies:

1. **The radio address read from the FLARM.** The app reads it from the
   connected FLARM (`PFLAC,R,RADIOID`), together with its ID type. It is sent
   as `FLR` + address with address type 2 (FLARM), or as `ICA` + address with
   address type 1 (ICAO) when the FLARM transmits the aircraft's ICAO
   address. This is the callsign the OGN receivers produce for the same
   aircraft, so both tracks merge into one.
2. **The address from the aircraft profile, confirmed by the OGN Device
   Database.** Many gliders have the FLARM wired to a flight computer that
   does not pass configuration requests through, so the app cannot read the
   address. The address the pilot entered in the app's aircraft profile is
   then used only if the OGN Device Database lists that address with the same
   registration as the profile. Device type `F` gives `FLR` and address type
   2, device type `I` gives `ICA` and address type 1. An address the pilot
   typed is never used without that confirmation: a typing error would put
   the position on somebody else's aircraft.
3. **A random address.** Otherwise the backend draws six hex digits at random,
   once per app installation and aircraft profile, and keeps them. The
   address is sent as `CLB` + address with address type 0 (random). Cloudbase
   assigns no OGN address (address type 3) and uses no address range of its
   own. A candidate that is registered in the OGN Device Database, under any
   device type, is discarded and another one drawn. The backend checks every
   address it drew against the Device Database again once a day; one that has
   been registered since is replaced and never used again. The pilot sees
   the address in the app. Some consumers do not show random addresses.

When the app knows that the aircraft has a FLARM but can neither read nor
confirm its address, it tells the pilot, because an aircraft with a FLARM
and a random address appears twice where a ground station hears it.

The aircraft type is 1 (glider), which also covers motor gliders. When the
app has read another aircraft type from the FLARM (`PFLAC,R,ACFT`), that type
is sent.

### 3.2 Relayed traffic

Relayed aircraft are sent under their own identity: the callsign prefix,
address and address type that an OGN receiver gives the same radio packet.

| `$PFLAA` `IDType` | Callsign | Address type |
| --- | --- | --- |
| 2 (FLARM address) | `FLR` + address | 2 (FLARM) |
| 1 (ICAO address) | `ICA` + address | 1 (ICAO) |
| 0 (random address) | never relayed | |

The aircraft type is the one the `$PFLAA` sentence carries, which uses the
OGN numbers.

## 4 Privacy and consent

### 4.1 Identifiers and personal data

The sentence carries the address, the position and the motion, and nothing
else: no name, no registration, no e-mail address and no identifier of the
phone or of the app installation.

A `FLR` or `ICA` address is the one the aircraft's FLARM already broadcasts
to every receiver in range. Whether a registration is shown next to an
address is decided by its owner in the OGN Device Database, not by Cloudbase.

For the random addresses it draws, the backend stores the address next to a
hash of the app's installation identifier. It keeps no log of the positions
it forwarded.

### 4.2 Own position

The own position is sent only when all of these hold:

* the pilot has turned on forwarding to OGN in the app. It is off by default,
  it is separate from the consent to send flight data to the Cloudbase
  backend, and the setting says that the position becomes public on OGN. The
  app repeats the choice with every upload, and the backend checks it again
  immediately before forwarding;
* the position comes from a GNSS receiver in the real aircraft. Positions
  from the Condor soaring simulator, from the app's simulation mode and from
  the replay of a recorded flight are never forwarded to the production
  network;
* the FLARM is not set to stealth (`PRIV`) or no-track (`NOTRACK`), as far as
  the app could read it;
* the OGN Device Database does not mark the address as not to be tracked;
* the fix has a GNSS altitude that is not below mean sea level.

### 4.3 Relayed traffic

A relayed position is sent only when all of these hold:

* the pilot of the relaying glider has turned on forwarding to OGN. The one
  setting covers the own position and the relay;
* the relaying glider is itself in flight in the real world;
* the target was received **by radio** by the glider's own FLARM, as the
  FLARM reports it in its `$PFLAA` sentence:
  * `Source` is 0: the target was received over FLARM radio. Targets taken
    from ADS-B, ADS-R, TIS-B or Mode-S are never relayed. A `$PFLAA` sentence
    without the `Source` field is not relayed;
  * `NoTrack` is 0: the aircraft has not asked not to be tracked. A target
    whose `$PFLAA` sentence does not carry the `NoTrack` field is not relayed;
  * `IDType` is 1 or 2: the address is not a random (privacy) address;
* the OGN Device Database does not mark the address as not to be tracked;
* the aircraft is not ground support or a static object (aircraft types `E`
  and `F`);
* the target lies within 30 km of the relaying glider;
* OGN does not already report the aircraft (section 6.3).

Traffic the app received from OGN, from the Cloudbase backend or from any
other internet source is never sent back.

The backend downloads the OGN Device Database once a day and drops every
position, own or relayed, whose address it marks as not to be tracked. Until
the backend has a copy, it forwards nothing.

## 5 Aircraft that are flying

Cloudbase is used in gliders, so cars, boats and people on foot do not
appear. On the ground the own position is still sent, about once a minute,
with its flying type and symbol, so that a glider that landed out can be
located. The app decides between flight and ground with its take-off and
landing detection. A relayed aircraft counts as on the ground when its ground
speed is below 10 km/h and it neither climbs nor sinks.

## 6 Timestamp, rate, position age and reconnect behaviour

### 6.1 Timestamp

**The timestamp is the time of the position**, never the time the phone
uploaded it or the time the backend received or sent it.

* **Own position:** the UTC time of the GNSS fix: the time field of the GGA
  or RMC sentence when the position comes from the FLARM or the flight
  computer, the time of the location fix when it comes from the phone.
* **Relayed traffic:** FLARM radio packets carry no time field. They are
  transmitted within about a second of the fix they contain, and the FLARM
  outputs each received target (`$PFLAA`) in the same once-a-second cycle as
  its own GGA sentence. The timestamp is the time of the most recent GGA fix
  when the target was reported. That is within a second of reception, the
  same time an OGN receiver writes for the same packet.

The app attaches the timestamp when it takes the position, and the backend
copies it into the sentence unchanged.

### 6.2 Rate and position age

The backend applies the rate per aircraft address, across all phones. If
several Cloudbase pilots hear the same aircraft, it still goes out at most at
this rate.

* **In flight:** at most one position every 20 seconds.
* **Own position, sooner:** when the new fix lies far from the last sent
  position carried forward with its track, speed and climb rate, more than
  200 m horizontally or 50 m vertically, it is sent at once, but no sooner
  than 5 seconds after the previous one. In a thermal that is about one
  position every 10 seconds. Relayed traffic never goes out more often than
  every 20 seconds.
* **On the ground:** about one position a minute.

The app uploads its fixes to the backend every 5 seconds. The backend applies
the rate; the phone never decides what reaches OGN.

**Late positions.** A phone without mobile coverage keeps its fixes of the
last minutes and uploads them when the coverage returns. The backend forwards
them late, each with the time it was measured (section 6.1), in the order of
their timestamps and thinned to the rate above by measurement time, so a
short hole in coverage does not become a hole in the track.

**Backfill of the own track.** A longer hole, or a phone whose screen was
locked so that the app was suspended, leaves a gap the upload buffer cannot
close. When the app is back, it reads the missing part of the track from its
flight log and uploads it. The backend forwards these positions too:

* the own position only; relayed traffic is never backfilled;
* each with the time it was measured (section 6.1), never the time of the
  upload;
* only where OGN has nothing yet: a fix is skipped when the backend has
  forwarded, or has seen on the OGN feed, a position of the same address
  within 20 seconds of it. No position is sent twice;
* thinned to the rate above by measurement time, oldest first, and no faster
  than one sentence a second per aircraft, live positions included;
* at most 11 hours old when the sentence is sent. `HHMMSS` carries no date,
  and python-ogn-client resolves it to the day that puts it within 12 hours
  of the reference time, so within this limit every timestamp is
  unambiguous;
* under the same rules as live positions: sections 3 to 5 apply.

A backfilled position arrives after newer positions of the same aircraft.
Within the regular upload and within a backfill, positions go out in the
order of their timestamps; between the two they do not, so a client orders
the positions of an aircraft by their timestamp.

The backend rejects:

* a position from the regular upload whose timestamp is more than 5 minutes
  old when it arrives, or not newer than the last one forwarded from the
  regular upload for that address;
* a backfilled position older than 11 hours;
* any position whose timestamp is more than 5 seconds in the future.

### 6.3 Duplicate suppression

The backend reads the OGN feed on its receive-only connection (section 1).
For 30 seconds after OGN publishes a position for an address from any source
other than `OGNCLB`, the backend relays nothing for that address. Where a
ground station or another feeder already reports an aircraft, it is not
relayed. The backend relays only inside the area for which it reads the OGN
feed.

This applies to relayed traffic. The own position is sent at the rate above
wherever the pilot has turned forwarding on. It carries the address of the
aircraft's FLARM, so it merges with the positions of the ground stations into
one track.

A backfill of the own track is the exception: it fills only the times for
which OGN has no position of that address (section 6.2).

Sentences with the TOCALL `OGNCLB` that come back on the receive-only
connection are ignored: they are neither shown as traffic nor counted as an
OGN report.

### 6.4 Connection and reconnect

* **One connection:** the backend holds one persistent APRS-IS connection to
  `aprs.glidernet.org` on port 14580. It resolves the name on every
  connection and never reuses the address from the previous one.
* **Test network:** the feed runs on port 15580 until OGN has validated it.
  Synthetic positions, such as flights in the Condor simulator, are used
  there for testing and never reach port 14580.
* **Keepalive:** while connected, the backend sends
  `# Cloudbase-Backend 1.0` every 10 minutes.
* **Reconnect:** the backend reconnects with exponential backoff, starting at
  one second and doubling to a maximum of 60 seconds, with 20% jitter. The
  backoff returns to one second once a connection has stayed up for 30
  seconds.
* **No replay after a disconnect:** while the connection to APRS-IS is down,
  live positions are dropped and not queued, so a reconnect never replays a
  burst of them. A backfill (section 6.2) that is waiting to go out pauses
  and continues after the reconnect at its usual pace.

## 7 Examples

The addresses below were not in the OGN Device Database when this was
written. The same sentences, in the form the backend sends them, are in
[valid_messages/OGNCLB_Cloudbase.txt](valid_messages/OGNCLB_Cloudbase.txt).

Own position, a glider with a FLARM address circling in a thermal. The path
curves away from the last sent position, so a position goes out every 10
seconds:

```
SEND FLRDD4E91>OGNCLB,qOR:/123010h5028.21N/00959.19E'290/049/A=004265 !W21! id06DD4E91 +315fpm +4.0rot
RECV FLRDD4E91>OGNCLB,qAS,CLOUDBASE:/123010h5028.21N/00959.19E'290/049/A=004265 !W21! id06DD4E91 +315fpm +4.0rot
SEND FLRDD4E91>OGNCLB,qOR:/123020h5028.32N/00959.16E'050/049/A=004324 !W11! id06DD4E91 +354fpm +4.0rot
RECV FLRDD4E91>OGNCLB,qAS,CLOUDBASE:/123020h5028.32N/00959.16E'050/049/A=004324 !W11! id06DD4E91 +354fpm +4.0rot
```

The same glider on a glide, one position every 20 seconds, and after landing,
one position a minute without a turn rate:

```
SEND FLRDD4E91>OGNCLB,qOR:/125512h5033.78N/01009.24E'062/076/A=005643 !W00! id06DD4E91 -236fpm +0.0rot
RECV FLRDD4E91>OGNCLB,qAS,CLOUDBASE:/125512h5033.78N/01009.24E'062/076/A=005643 !W00! id06DD4E91 -236fpm +0.0rot
SEND FLRDD4E91>OGNCLB,qOR:/125532h5033.97N/01009.82E'062/076/A=005565 !W74! id06DD4E91 -236fpm +0.0rot
RECV FLRDD4E91>OGNCLB,qAS,CLOUDBASE:/125532h5033.97N/01009.82E'062/076/A=005565 !W74! id06DD4E91 -236fpm +0.0rot
SEND FLRDD4E91>OGNCLB,qOR:/151502h5029.93N/00957.19E'000/000/A=002992 !W42! id06DD4E91 +000fpm
RECV FLRDD4E91>OGNCLB,qAS,CLOUDBASE:/151502h5029.93N/00957.19E'000/000/A=002992 !W42! id06DD4E91 +000fpm
```

Own position, a glider whose FLARM transmits its ICAO address:

```
SEND ICA3E7B19>OGNCLB,qOR:/131004h4844.71N/00927.81E'210/085/A=006398 !W01! id053E7B19 -177fpm +0.1rot
RECV ICA3E7B19>OGNCLB,qAS,CLOUDBASE:/131004h4844.71N/00927.81E'210/085/A=006398 !W01! id053E7B19 -177fpm +0.1rot
```

Own position, a glider without a FLARM address, under a random address:

```
SEND CLB6B2E9D>OGNCLB,qOR:/140220h4740.27N/01132.41E'284/060/A=007218 !W28! id046B2E9D -157fpm +0.0rot
RECV CLB6B2E9D>OGNCLB,qAS,CLOUDBASE:/140220h4740.27N/01132.41E'284/060/A=007218 !W28! id046B2E9D -157fpm +0.0rot
```

Relayed: a glider with a FLARM address, heard by the FLARM of a Cloudbase
pilot:

```
SEND FLRDDC7A3>OGNCLB,RELAY*,qOR:/123012h5028.92N/01001.26E'044/064/A=004921 !W00! id06DDC7A3 -157fpm
RECV FLRDDC7A3>OGNCLB,RELAY*,qAS,CLOUDBASE:/123012h5028.92N/01001.26E'044/064/A=004921 !W00! id06DDC7A3 -157fpm
```

Relayed: a tow plane whose FLARM transmits its ICAO address, and a glider
whose `$PFLAA` sentence carries no climb rate:

```
SEND ICA3D2F4C>OGNCLB,RELAY*,qOR:/123014h5027.12N/00956.08E'255/074/A=003535 !W68! id093D2F4C +492fpm
RECV ICA3D2F4C>OGNCLB,RELAY*,qAS,CLOUDBASE:/123014h5027.12N/00956.08E'255/074/A=003535 !W68! id093D2F4C +492fpm
SEND FLRDF1C35>OGNCLB,RELAY*,qOR:/123016h5030.10N/01002.95E'118/058/A=005102 !W28! id06DF1C35
RECV FLRDF1C35>OGNCLB,RELAY*,qAS,CLOUDBASE:/123016h5030.10N/01002.95E'118/058/A=005102 !W28! id06DF1C35
```

## 8 Contact

info@flycloudbase.de, https://flycloudbase.de/en/

## 9 Related documents

* [Publishing data to OGN](Publishing_to_OGN.md)
* [OGN APRS messages](aprsmsgs.txt)
* [XCSoar APRS format](XCSoar_APRS_format.md)
* [SkySignals APRS message specification](SkySignals_APRS_format.md)
* [APRS Protocol Reference, Protocol Version 1.0](http://www.aprs.org/doc/APRS101.PDF)

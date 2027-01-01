# Using OGN data

This page is for applications that read the Open Glider Network feed. A consumer connects to the OGN APRS servers, parses the sentences, looks up the Device Database, and displays or redistributes traffic under the rules below.

Feeders that send positions into OGN follow [Publishing_to_OGN.md](Publishing_to_OGN.md). The sentences clients receive are collected in [aprsmsgs.txt](aprsmsgs.txt). The TOCALL on each sentence names the source; the list is in [tocalls.txt](tocalls.txt).

A developer who consumes OGN data is invited to join the [Open Glider Network Google Group](https://groups.google.com/g/openglidernetwork). Joining is not mandatory. It is strongly recommended, for announcements, protocol updates, and community discussion. When requesting to join, briefly specify why, for example which app or project the request is for.

## 1 Connecting to the feed

The feed is on `aprs.glidernet.org`. The servers behind that name are reached by DNS round robin, and a lookup can return a different server each time. A consumer resolves the name when it connects. After a disconnection it resolves the name again and connects to the address that lookup returns. The IP from the previous connection is not kept and not reused.

Port **14580** is the filtered feed. The login line carries a server-side filter, for example a range `r/lat/lon/dist` or an area `a/latN/lonW/latS/lonE`. Port **10152** is the full unfiltered feed. A regional display uses 14580 with a filter. The whole network uses 10152.

A read-only consumer logs in with `pass -1`. The login line names the application and its version:

```
user MYCALL pass -1 vers MySoftware 1.0 filter r/46.50/6.70/100
```

`MYCALL` is a callsign chosen for this client. `MySoftware` and `1.0` are the software name and version. On port 14580 the filter is part of that same login line. `r/46.50/6.70/100` asks for positions within 100 km of 46.50 N, 6.70 E. Latitude and longitude are signed decimal degrees: south and west are negative.

```
user MYCALL pass -1 vers MySoftware 1.0 filter a/47.00/5.00/45.00/8.00
```

`a/47.00/5.00/45.00/8.00` is a box from 47 N, 5 E to 45 N, 8 E. Several filters on one login are separated by spaces.

On port 10152 the login has no filter:

```
user MYCALL pass -1 vers MySoftware 1.0
```

The server answers the login, then sends APRS sentences and comment lines that start with `#`. Those comment lines are the server keepalive. The client reads the stream continuously.

While the connection stays up, the client sends a keepalive every 10 minutes. The keepalive is a line that starts with `#`, so the server reads it as a comment:

```
# MySoftware 1.0
```

If the stream goes silent for about a minute, the client drops the connection, resolves `aprs.glidernet.org` again, and reconnects. After a failed connect or a drop, the wait before the next attempt grows: a few seconds, then longer, up to about a minute. Avoid tight reconnect loops.

For a small setup, under about 10 users or devices, each client may open its own connection to `aprs.glidernet.org`. Direct connections remain acceptable up to roughly 100 simultaneous users. As a multi-user app grows toward that scale, a central server, app server, or proxy that consumes the feed once and serves its own clients is recommended. Above roughly 100 simultaneous users, that central server, app server, or proxy is required. The clients of that app then talk to the app server, which holds the single APRS connection.

## 2 Parsing messages and deduplication

The OGN APRS servers provide standard APRS messages extended with OGN-flavored comment fields. Some fields and format details can be specific to each TOCALL. The TOCALL list is in [tocalls.txt](tocalls.txt). Per-TOCALL specifications and example sentences live in this repository, for example [XCSoar_APRS_format.md](XCSoar_APRS_format.md), [valid_messages/](valid_messages/), and [aprsmsgs.txt](aprsmsgs.txt).

Parse the stream with an established parser such as [python-ogn-client](https://github.com/glidernet/python-ogn-client) (`pip3 install ogn-client`). Ad-hoc regular expressions miss TOCALLs, extra fields, and path variants that already appear on the feed.

A client receives sentences of this form. The path has already been rewritten by the server:

```
ICA3836BC>OGFLR,qAS,LFLE:/100956h4533.58N/00558.45E'000/000/A=000964 !W85! id053836BC +020fpm +0.0rot 32.5dB 0e +7.5kHz gps1x2
```

The first character after the colon tells the packet type. `/` (or `!`) starts a position. `>` starts a status.

### The `id` field

The `id` field is `id` followed by two hex digits and a six-digit address. The two hex digits are one byte, `STttttaa`:

* `S` — stealth
* `T` — no-track
* `tttt` — aircraft type
* `aa` — address type: `0` random, `1` ICAO, `2` FLARM, `3` OGN

In `id053836BC`, `05` is stealth 0, no-track 0, aircraft type `1` (glider), address type `1` (ICAO), and the address is `3836BC`. Aircraft type values and the matching APRS symbols are the table in [Publishing_to_OGN.md](Publishing_to_OGN.md) section 7. FANET uses address type FLARM (`2`).

OGN receivers drop packets whose no-track bit is set, so that bit should not appear on the public feed. A consumer that still sees it applies the privacy rules in section 4. The same section covers stealth.

### High-precision coordinates

Uncompressed APRS latitude and longitude carry two decimal minutes. `!Wxy!` adds a third decimal: `x` is the extra digit of the latitude minutes, `y` of the longitude minutes. In the example above, `4533.58N` with `!W85!` is 45° 33.585′ N, and `00558.45E` with `!W85!` is 5° 58.455′ E. A sentence with no `!W..!` field keeps the two-decimal position.

### Relayed messages

A path that carries `RELAY*` is a radio-relayed message. Another aircraft or device heard the original transmission and forwarded it. The source callsign is still the originating aircraft. Clients see the relay mark on the path the same way they see other path elements:

```
FLRDD9C70>OGNTRK,RELAY*,qAS,LZHL:/094124h4848.78N/01708.33E'000/000/A=000397 !W15! id06DD9C70 +099fpm +0.0rot 24.5dB 0e -1.4kHz gps10x15
```

Some OGN trackers also put the relaying aircraft on the path, as `OGN2FD00F*` in [valid_messages/OGNTRK_OGNtracker.txt](valid_messages/OGNTRK_OGNtracker.txt).

### Receiver paths and feeder paths

A receiver that heard an aircraft by radio puts that receiver on the path. After the server rewrite, clients see `qAS` and the receiver name:

```
ICA3836BC>OGFLR,qAS,LFLE:/100956h4533.58N/00558.45E'000/000/A=000964 !W85! id053836BC +020fpm +0.0rot 32.5dB 0e +7.5kHz gps1x2
```

The receiver's own station beacon uses `TCPIP*` and `qAC`, with the APRS server name after `qAC`:

```
Barton>OGNSDR,TCPIP*,qAC,GLIDERN2:/233133h5145.94NI00111.49W&/A=000295
```

A feeder sends `qOR` and does not write its login on the path. The server rewrites `qOR` and appends the login. Clients then see `qAR,MYNAME` or `qAS,MYNAME`. The feeder form and the client form are both shown in [Publishing_to_OGN.md](Publishing_to_OGN.md) section 2. A consumer reads the client form.

`qAC` on a receiver station beacon, and `qAS` on an aircraft heard by a receiver, are the receiver paths. `qOR` is the path a feeder sends. `qAR` and `qAS` with the feeder login are the paths a client sees for that feeder.

### Status messages

A status message uses `>` after the colon. Sources such as `OGNFNT` and `OGNSKN` send a name this way:

```
FNT1118C1>OGNFNT,qAS,BelaVista:>191924h Name="FlrmAIC" 26.0dB -12.1kHz
```

Receiver status messages use the same `>` form and carry version, load, and radio metrics, as in [valid_messages/OGNSDR_TCPIPmsgs.txt](valid_messages/OGNSDR_TCPIPmsgs.txt). A name or other identifier from a status message is shown only when section 4 allows identification of that aircraft.

### Deduplication

Several receivers and feeders can report the same aircraft. Those reports are one aircraft when they share `(address_type, address)`. Match on both fields: the same six hex digits with a different address type are a different device.

### Measurement time

The `HHMMSS` field is the UTC time of the position, or of the status. In the example above, `100956h` is 10:09:56 UTC of that fix. Arrival time at the client is a different instant. The track is built from the measurement time.

`HHMMSS` has no date and wraps at 24 hours. A consumer combines it with the current UTC date, and treats a time that would otherwise sit in the future as belonging to the previous day. Positions may arrive out of order, or late, after a reconnect or a delayed feeder. A late position is kept when its measurement time is still less than 24 hours old. A position whose measurement time is older than the latest fix already stored for that `(address_type, address)` updates history; the later measurement stays the current position. The 24-hour wrap is why a late packet older than that window cannot be placed on the right day.

## 3 Using the DDB

The Device Database is at [https://ddb.glidernet.org/](https://ddb.glidernet.org/). The recommended way to consume it is the CSV download linked from that page, at [https://ddb.glidernet.org/download/](https://ddb.glidernet.org/download/). No separate API is needed.

Download the file no more often than once every 30 minutes. Refresh the local copy at least within 24 hours, so privacy choices and the 24-hour rule in section 5 stay current.

Each row carries a device type, a device ID, the aircraft model, registration, competition number, and the `TRACKED` and `IDENTIFIED` flags. Match a packet to a row by device ID and address type together. In the CSV, device type `I` is ICAO (`address_type` `1`), `F` is FLARM (`address_type` `2`), and `O` is OGN (`address_type` `3`). Random IDs, `address_type` `0`, are not in the DDB.

## 4 Privacy and display rules

Honor both the DDB privacy flags (`tracked`, `identified`) and the beacon flags (`no-track`, `stealth`) on every packet. The stricter of the two sources wins.

* **No tracking**, in the DDB (`tracked` = `N`) or in the beacon (`no-track`): the aircraft must not be displayed, logged, or redistributed.
* **No identification**, in the DDB (`identified` = `N`) or in the beacon (`stealth`): the aircraft may be displayed anonymously. Show aircraft type, position, altitude, and track only. Leave out registration, competition number, and device ID.
* **Absent from the DDB**: the aircraft may be displayed anonymously. Show aircraft type, position, altitude, and track only, with no identifier.
* **Random IDs** (`address_type` = `0`): some applications ignore them. If they are displayed, treat them as anonymous.

An aircraft is identified only when it is present in the DDB, `tracked` is `Y`, `identified` is `Y`, and the beacon has neither `no-track` nor `stealth`. Registration, competition number, and a name from a status message then come from that DDB row, or from the packet when the DDB allows identification.

## 5 Licensing, 24-hour rule, and safety

The live tracking feed is licensed under the Open Database License (ODbL). The rules are at [https://www.glidernet.org/ogn-data-usage/](https://www.glidernet.org/ogn-data-usage/).

The Device Database is licensed under the Open Data Commons Attribution License (ODC-BY). The database is at [https://ddb.glidernet.org/](https://ddb.glidernet.org/).

Attribute the data to the Open Glider Network.

The 24-hour rule applies to both the traffic data and a local copy of the DDB. Neither is redistributed or publicly archived beyond 24 hours. A local DDB copy is refreshed at least within that same window, as section 3 requires.

OGN data is provided for informational and situational-awareness purposes only. It is not certified for collision avoidance, navigation, or air traffic control.

## 6 Contribute back

If an application uses OGN data, it is fair and encouraged to contribute back to the OGN community. That can mean feeding its own tracking positions back into OGN, following [Publishing_to_OGN.md](Publishing_to_OGN.md), promoting the installation of OGN receivers, or both.

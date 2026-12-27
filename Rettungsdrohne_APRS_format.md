# Rettungsdrohne APRS format

Rettungsdrohne Rhein-Hunsrück e.V. is a volunteer drone rescue association in
Germany. This feeder forwards the positions of its drones and of partner
drones (mostly DJI Matrice 4TD) so that other airspace users can see them.

## 1 Source and identifiers

* APRS-IS login: `RDRH` (proposed)
* TOCALL: `OGNRDR` (proposed)
* APRS source callsign: `RDR` followed by the six hex digit OGN address
* software name and version on the login line: `RDRBridge 1.0`

```
user RDRH pass <password> vers RDRBridge 1.0
```

The drones never connect to OGN. They report to a fleet system (UAV-BOS). One
feeder process reads the positions there over the internet and holds one
APRS connection.

## 2 Which positions

* Only drones. Vehicles and other objects in the fleet system are not read.
* Only positions that are less than one minute old when they are sent.
* The fleet system has no airborne flag. The feeder therefore estimates
  whether a drone is on the ground (see section 3).

## 3 Rate

The fleet system can provide a new position about every 5 seconds. Per drone,
the feeder sends at most

* one sentence every 20 seconds while airborne
* one sentence every 60 seconds while on the ground

A drone counts as on the ground if it has stayed within 15 m for 30 seconds,
is slower than 2 m/s and is within 10 m of its take-off or landing altitude.
If this is uncertain, it counts as airborne.

## 4 Identity

* Address type 3 (OGN), aircraft type D (UAV), stealth 0, no-track 0. The
  detail byte is `37`.
* Each drone has one fixed address in `F10000`-`F9FFFF`, outside the ICAO and
  FLARM ranges. An address is chosen only if it has no entry in the OGN Device
  Database, and is then registered there by us.
* Serial numbers and pilot names are never sent.

## 5 Timestamp

`HHMMSS` is the UTC time that the fleet system states for the position. It is
copied unchanged. The time at which the feeder reads or sends the position is
never used. We are confirming with the operator of the fleet system that this
is the measurement time of the fix.

## 6 Position message

```
RDR<address>>OGNRDR,qOR:/<HHMMSS>h<lat>/<lon>'<course>/<speed>/A=<altitude> !W<a><b>! id37<address>
```

* **course, speed**: direction of travel in degrees true and ground speed in
  knots, calculated from the last two positions of the drone. North is `360`.
  `000/000` means that they are unknown.
* **altitude**: height above the geoid (EGM96) in feet. The feeder adds the
  height above the take-off point to the GPS height of the take-off point
  (WGS84 ellipsoid) and subtracts the geoid separation. If the GPS height is
  not available, the terrain elevation at the take-off point is used instead.
  If no altitude can be determined, the position is not sent.

No other OGN fields and no fields of our own are sent.

What the feeder sends to the APRS server (addresses and positions are
invented):

```
RDRF3A7C1>OGNRDR,qOR:/180412h5014.04N/00735.47E'000/000/A=001414 !W76! id37F3A7C1
RDRF3A7C1>OGNRDR,qOR:/180513h5014.34N/00735.68E'024/019/A=001430 !W78! id37F3A7C1
RDRF9D204>OGNRDR,qOR:/180540h5012.70N/00736.51E'275/008/A=001319 !W63! id37F9D204
```

What an APRS client receives for the first sentence:

```
RDRF3A7C1>OGNRDR,qAR,RDRH:/180412h5014.04N/00735.47E'000/000/A=001414 !W76! id37F3A7C1
```

A client further along the network may see `qAS,RDRH` instead.

## 7 Connection

The feeder keeps one connection open, resolves `aprs.glidernet.org` on every
connect and sends `# RDRBridge 1.0` every 10 minutes. It starts on the test
port 15580 and moves to 14580 only after validation by OGN.

## Contact

Rettungsdrohne Rhein-Hunsrück e.V., wittig@rettungsdrohne.info

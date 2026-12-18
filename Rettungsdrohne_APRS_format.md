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
* The fleet system has no airborne flag. A position reported shortly before
  take-off or after landing can therefore be sent.

## 3 Rate

The fleet system can provide a new position about every 5 seconds. The feeder
sends at most one sentence every 20 seconds per drone.

## 4 Identity

* Address type 3 (OGN), aircraft type D (UAV), stealth 0, no-track 0. The
  detail byte is `37`.
* Each drone has one fixed address in `B00000`-`BFFFFF`. An address is chosen
  only if it has no entry in the OGN Device Database, and is then registered
  there by us.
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
* **altitude**: height above the geoid (EGM96) in feet. The fleet system
  appears to report the height above the WGS84 ellipsoid, so the feeder
  subtracts the geoid separation. We will confirm this with a test on the
  ground before using the production port.

No other OGN fields and no fields of our own are sent.

What the feeder sends to the APRS server (addresses and positions are
invented):

```
RDRB3A7C1>OGNRDR,qOR:/180412h5014.04N/00735.47E'000/000/A=001414 !W76! id37B3A7C1
RDRB3A7C1>OGNRDR,qOR:/180513h5014.34N/00735.68E'024/019/A=001430 !W78! id37B3A7C1
RDRB9D204>OGNRDR,qOR:/180540h5012.70N/00736.51E'275/008/A=001319 !W63! id37B9D204
```

What an APRS client receives for the first sentence:

```
RDRB3A7C1>OGNRDR,qAR,RDRH:/180412h5014.04N/00735.47E'000/000/A=001414 !W76! id37B3A7C1
```

A client further along the network may see `qAS,RDRH` instead.

## 7 Connection

The feeder keeps one connection open, resolves `aprs.glidernet.org` on every
connect and sends `# RDRBridge 1.0` every 10 minutes. It starts on the test
port 15580 and moves to 14580 only after validation by OGN.

## Contact

Rettungsdrohne Rhein-Hunsrück e.V., wittig@rettungsdrohne.info

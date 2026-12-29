# Tally Traffic APRS format (OGNTLY)

Tally Traffic (https://tally-traffic.com) trackers never connect to OGN. They send
their GNSS position to the Tally Traffic server over LoRaWAN, and that server
forwards it over a single APRS-IS connection.

| Item            | Value                                                 |
| --------------- | ----------------------------------------------------- |
| APRS-IS login   | `TALLYTFC`                                            |
| TOCALL          | `OGNTLY`                                              |
| Source callsign | `ICA`, `FLR` or `TLY`, then the six-digit address     |
| Path            | `qOR`                                                 |
| Software        | `TallyTraffic 1.0`                                    |
| Data source     | GNSS fix of the tracker, nothing received by radio    |
| Timestamp       | `HHMMSS` is the UTC time of that GNSS fix             |
| Rate            | one position every 20 seconds at most, in flight only |
| Maximum age     | 60 seconds when sent                                  |
| Keepalive       | `# TallyTraffic 1.0` every 10 minutes                 |

## Sentences

What the Tally Traffic server **sends** to the APRS server:

```
TLYF3A7C1>OGNTLY,qOR:/094230h4927.25N\00206.76E^238/080/A=002008 !W97! id20F3A7C1 +276fpm
```

What an APRS client **receives** (`qAR` may replace `qAS`):

```
TLYF3A7C1>OGNTLY,qAS,TALLYTFC:/094230h4927.25N\00206.76E^238/080/A=002008 !W97! id20F3A7C1 +276fpm
```

## Fields

Only existing OGN fields are used; this feeder adds none.

- `238/080`: ground track in degrees, ground speed in knots.
- `/A=002008`: altitude above the geoid, in feet.
- `!W97!`: third decimal of the minutes of latitude and longitude.
- `id20F3A7C1`: `STttttaa` then the address. `S` and `T` are always 0. `tttt` is
  the aircraft type chosen by the owner (powered aircraft by default) and the APRS
  symbol follows it.
- `+276fpm`: climb rate.

## Identity

- ICAO address entered by the owner: that address, address type 1.
- FLARM ID entered by the owner: that ID, address type 2.
- OGN ID entered by the owner and listed in the Device Database as an OGN device:
  that ID, address type 3. Accepted range: `F10000` to `F9FFFF`.
- Otherwise: a random address in `F10000` to `F9FFFF`, address type 0, kept for
  one flight and drawn again after 30 minutes without a position.

## Source callsign

`ICA` plus the address for an ICAO address (type 1) and `FLR` plus the ID for a
FLARM ID (type 2), as OGN receivers name them, so that both sources are
deduplicated. `TLY` plus the address for random and OGN IDs (types 0 and 3).

## No tracking

An aircraft that refuses tracking is not published at all, rather than sent with
the `T` bit set. Publishing needs the owner's opt-in. An ICAO address, FLARM ID
or OGN ID marked `TRACKED=N` in the Device Database gets no position either.
While no copy of the database less than 24 hours old is available, only aircraft
with a random address are published.

## When a position is sent

Only when the owner has opted in, the tracker reports being airborne, and the
aircraft has climbed 30 metres since its last position on the ground. Nothing is
sent on the ground.

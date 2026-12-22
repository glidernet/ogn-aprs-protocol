# Escola Catalana de Parapent Tracker (OGNECP) APRS format

Tracker EscolaParapent.cat is a native iOS and Android flight computer and
live-tracking app for paraglider and hike-and-fly pilots, operated by Escola
Catalana de Parapent (`https://escolaparapent.cat`). With opt-in OGN sharing
enabled, the ECP backend gateway forwards airborne paraglider positions to the
Open Glider Network so gliders, general aviation aircraft, and rescue/safety
networks can see them.

This document describes what the ECP Tracker server sends. The feed starts on
the OGN test network (`aprs.glidernet.org:15580`) and moves to production
(`aprs.glidernet.org:14580`) after validation.

## 1 Source and identifiers

* APRS-IS login: `ECPTRK` (single server-side feeder; password issued by OGN)
* TOCALL: `OGNECP`
* APRS source callsign: `ECP` followed by the six hex digits of the pilot's
  OGN address (section 4), for example `ECPE14A2B`
* software identifier in the APRS-IS login: `EcpTracker 1.0`

```
user ECPTRK pass <password> vers EcpTracker 1.0
```

Individual mobile apps never open direct TCP connections to OGN. Pilots' phones
upload binary telemetry batches to the ECP backend, which maintains a single
long-lived APRS-IS connection (`ECPTRK`), re-resolves `aprs.glidernet.org` via
DNS round robin on every reconnect, sends a `# EcpTracker 1.0` keepalive every
10 minutes, and forwards positions with path ending in `qOR` (no login name
appended). The OGN server rewrites `qOR` and appends `ECPTRK` (`qAR,ECPTRK` or
`qAS,ECPTRK`).

The examples in section 6 and in `valid_messages/OGNECP_EcpTracker.txt` are
what the ECP Tracker server **sends** (`qOR`). `aprsmsgs.txt` carries them in
the form APRS clients **receive** (`qAS,ECPTRK`).

## 2 Which positions

* Only paragliders (aircraft type `7`) and hang gliders (aircraft type `6`)
  whose pilot has explicitly opted in to OGN visibility in Tracker settings.
  Nothing is forwarded by default, and the opt-in setting states that the
  position becomes public on OGN.
* No ground vehicles, cars, or non-flying hikers: hike-and-fly walks on foot
  before takeoff are not forwarded to OGN.
* While a flight is active, positions are forwarded after confirmed takeoff,
  plus a low-rate heartbeat (~1/min) after landing while the flight session
  remains open (e.g. to help locate a landed or downed pilot). Once the flight
  is closed/saved, forwarding stops.
* Synthetic, demo, and IGC replay sessions are strictly excluded from the
  production port (`14580`).

## 3 Rate

* Airborne: at most one position every 20 seconds per pilot in steady glide.
* Rapidly diverging path (e.g. high sink rate or tight manoeuvres where linear
  extrapolation over 20 s diverges significantly from the true track): faster
  updates up to at most 1 position per second.
* On the ground (post-landing while session open): about 1 position per minute.

## 4 Identity

* **Address type**: OGN (`3`) for phone-only pilots without a physical
  ICAO/FLARM transceiver. Each opted-in pilot is assigned a 24-bit OGN hex
  address (checked against `ddb.glidernet.org` and outside ICAO/FLARM
  allocations before adoption).
* **Aircraft type**: Paraglider (`7`, `id1F<HEX>`) by default, or Hang Glider
  (`6`, `id1B<HEX>`) if configured by the pilot.
* **Stealth and no-track**: both `0` when the pilot opts in to public OGN
  conspicuity; if the pilot enables Private Flight or disables OGN sharing,
  the backend stops forwarding entirely.
* If a pilot registers their physical FLARM address (`2`) in their profile and
  opts in, the backend may forward using that FLARM address (`id1E<HEX>`) so
  their tracks unify under one aircraft identity.
* No IMEI or device hardware identifier is sent.

## 5 Timestamp and altitude

* **Timestamp (`HHMMSSh`)**: exact UTC measurement instant of the GNSS fix
  recorded on the pilot's device — never the server receive time or transmit
  time.
* **Altitude (`A=`)**: height above the geoid (AMSL) in feet, derived from the
  device's GNSS geoid altitude (`GGA`/MSL), not WGS84 ellipsoid height.

## 6 Position sentences

### Sent by the ECP Tracker server (`qOR`)

```
ECPE14A2B>OGNECP,qOR:/121504h4204.87N/00148.99Eg185/018/A=004659 !W20! id1FE14A2B +354fpm +2.5rot gps4x6
ECPE14A2B>OGNECP,qOR:/121524h4204.76N/00148.95Eg192/021/A=004780 !W41! id1FE14A2B -216fpm +0.0rot gps4x6
ECPE27B9C>OGNECP,qOR:/121610h4208.15N/00151.40Eg045/015/A=005912 !W35! id1FE27B9C +492fpm -3.0rot gps3x5
ECPE14A2B>OGNECP,qOR:/124200h4204.12N/00149.10Eg000/000/A=002198 !W14! id1FE14A2B +000fpm +0.0rot gps5x8
```

### Received by APRS clients (`qAR`/`qAS`)

```
ECPE14A2B>OGNECP,qAS,ECPTRK:/121504h4204.87N/00148.99Eg185/018/A=004659 !W20! id1FE14A2B +354fpm +2.5rot gps4x6
ECPE14A2B>OGNECP,qAS,ECPTRK:/121524h4204.76N/00148.95Eg192/021/A=004780 !W41! id1FE14A2B -216fpm +0.0rot gps4x6
ECPE27B9C>OGNECP,qAS,ECPTRK:/121610h4208.15N/00151.40Eg045/015/A=005912 !W35! id1FE27B9C +492fpm -3.0rot gps3x5
ECPE14A2B>OGNECP,qAS,ECPTRK:/124200h4204.12N/00149.10Eg000/000/A=002198 !W14! id1FE14A2B +000fpm +0.0rot gps5x8
```

### Extra fields used

* `!Wxy!` — APRS DAO extension for sub-minute latitude/longitude precision
* `id1F<HEX>` — OGN detail byte (paraglider `7`, address type OGN `3`,
  stealth `0`, no-track `0`) + 6-hex address
* `+354fpm` / `-216fpm` — vertical climb/sink rate in feet per minute
  (fused barometer + GNSS vario)
* `+2.5rot` / `-3.0rot` — turn rate in half-turns per minute
* `gps4x6` — horizontal and vertical GPS accuracy in metres

Radio-only fields (`dB`, `e`, `kHz`, `dBm`) are intentionally omitted because
positions arrive over the internet rather than direct 868 MHz RF reception.

## 7 Contact

Sergio Toro — Escola Catalana de Parapent  
`sergio@escolaparapent.cat`  
`https://escolaparapent.cat`

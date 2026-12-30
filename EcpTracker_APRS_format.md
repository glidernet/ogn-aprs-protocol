# Escola Catalana de Parapent Tracker (OGNECP) APRS format

Tracker EscolaParapent.cat is a native iOS and Android flight computer and
live-tracking app for paraglider and hike-and-fly pilots, operated by Escola
Catalana de Parapent (`https://escolaparapent.cat`). While OGN sharing
is enabled (on by default in flight, and pilots can turn it off), the ECP
backend gateway forwards airborne paraglider positions to the Open Glider
Network so gliders, general aviation aircraft, and rescue/safety
networks can see them.

This document describes what the ECP Tracker server sends. The feed starts on
the OGN test network (`aprs.glidernet.org:15580`) and moves to production
(`aprs.glidernet.org:14580`) after validation.

## 1 Source and identifiers

* APRS-IS login: `ECPTRK` (single server-side feeder; password issued by OGN)
* TOCALL: `OGNECP`
* APRS source callsign:
  * `ECP` followed by the six hex digits of the pilot's persistent OGN address
    (section 4), for example `ECPF14A2B`
  * `FLR` (address type `2`) or `ICA` (address type `1`) followed by the six
    hex digits of the connected device's hardware radio address when read over
    BLE via `$PFLAC,R,RADIOID`, for example `FLRDD5A01`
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
  in real flight. Airborne OGN conspicuity is enabled by default as an
  aviation-safety feature (with clear notice in Tracker settings that the
  aircraft's pseudonymous OGN ID and airborne position are shared publicly on
  OGN); pilots can disable it in settings or via Private Flight, and protected
  minor accounts are never forwarded.
* No ground vehicles, cars, retrieve drivers, or non-flying hikers:
  hike-and-fly walks on foot before takeoff are not forwarded to OGN.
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

## 4 Identity (Hybrid Model)

* **Connected FLARM/ICAO hardware over BLE**: when the pilot flies with a
  connected BLE variometer that answers `$PFLAC,R,RADIOID` (for example an XC
  Tracer with FLARM), the app reads the hardware radio address and address type
  (`2` FLARM or `1` ICAO) directly from the device (never a hand-typed guess)
  and forwards it while the BLE link stays up. The backend emits using that
  address with the matching callsign prefix (`FLR<HEX>`, `id1E<HEX>` for
  paraglider FLARM; `ICA<HEX>`, `id1D<HEX>` for ICAO) so ground-station RF
  receptions and internet positions merge under one aircraft identity. If the
  BLE link drops, the hardware address is cleared immediately.
* **DDB-verified OGN address (`address_type = 3`, `id1F<HEX>`)**: ECP only
  emits `address_type = 3` (OGN) once the pilot's 6-hex address is **verified
  as registered in `ddb.glidernet.org` with `device_type = O`** (checked
  against the daily DDB refresh). On a pilot's first confirmed takeoff (never
  on app install, ground use, hiking, or retrieve driving), ECP suggests a free
  address from **`F10000`–`F4FFFF`** (262,144 addresses, strictly outside ICAO
  `000000`–`F07FFF`, FLARM `D0`/`DD`/`DE`/`DF`, and FANET `FC`/`FD`/`FE`,
  pre-checked against the DDB), and pilots can also enter any pre-existing OGN
  ID they already registered on `ddb.glidernet.org`. The profile guides pilots
  step by step with direct links to `https://ddb.glidernet.org/?a=u` and
  `https://ddb.glidernet.org/` to register as device type `O`.
* **Unregistered phone-only fallback (`address_type = 0`, `id1C<HEX>`)**: while
  a phone-only pilot has not yet registered their ID in `ddb.glidernet.org`,
  the backend emits with **`address_type = 0` (random / non-DDB)** and
  callsign `ECP<HEX>` using an address strictly inside `F10000`–`F4FFFF`
  (never claiming `address_type = 3` and never transmitting an unverified
  address outside `F10000`–`F4FFFF`), so recreational paragliders remain visible
  for safety without colliding with the DDB-managed OGN namespace.
* **DDB privacy**: the backend refreshes `ddb.glidernet.org` every 24 h and
  stops forwarding any address marked `tracked=N`.
* **Aircraft type**: Paraglider (`7`, `id1F<HEX>` verified OGN / `id1C<HEX>`
  unregistered random / `id1E<HEX>` FLARM) by default, or Hang Glider (`6`,
  `id1B<HEX>` / `id18<HEX>` / `id1A<HEX>`) if configured by the pilot.
* **Stealth and no-track**: both `0` while public OGN conspicuity is
  enabled; if the pilot enables Private Flight or disables OGN sharing,
  the backend stops forwarding entirely.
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
ECPF14A2B>OGNECP,qOR:/121504h4204.87N/00148.99Eg185/018/A=004659 !W20! id1FF14A2B +354fpm +2.5rot gps4x6
ECPF14A2B>OGNECP,qOR:/121524h4204.76N/00148.95Eg192/021/A=004780 !W41! id1FF14A2B -216fpm +0.0rot gps4x6
ECPF27B9C>OGNECP,qOR:/121610h4208.15N/00151.40Eg045/015/A=005912 !W35! id1CF27B9C +492fpm -3.0rot gps3x5
FLRDD5A01>OGNECP,qOR:/121830h4206.40N/00150.12Eg270/020/A=005120 !W12! id1EDD5A01 +197fpm -1.5rot gps4x5
ECPF14A2B>OGNECP,qOR:/124200h4204.12N/00149.10Eg000/000/A=002198 !W14! id1FF14A2B +000fpm +0.0rot gps5x8
```

### Received by APRS clients (`qAR`/`qAS`)

```
ECPF14A2B>OGNECP,qAS,ECPTRK:/121504h4204.87N/00148.99Eg185/018/A=004659 !W20! id1FF14A2B +354fpm +2.5rot gps4x6
ECPF14A2B>OGNECP,qAS,ECPTRK:/121524h4204.76N/00148.95Eg192/021/A=004780 !W41! id1FF14A2B -216fpm +0.0rot gps4x6
ECPF27B9C>OGNECP,qAS,ECPTRK:/121610h4208.15N/00151.40Eg045/015/A=005912 !W35! id1CF27B9C +492fpm -3.0rot gps3x5
FLRDD5A01>OGNECP,qAS,ECPTRK:/121830h4206.40N/00150.12Eg270/020/A=005120 !W12! id1EDD5A01 +197fpm -1.5rot gps4x5
ECPF14A2B>OGNECP,qAS,ECPTRK:/124200h4204.12N/00149.10Eg000/000/A=002198 !W14! id1FF14A2B +000fpm +0.0rot gps5x8
```

### Extra fields used

* `!Wxy!` — APRS DAO extension for sub-minute latitude/longitude precision
* `id1F<HEX>` / `id1C<HEX>` / `id1E<HEX>` — OGN detail byte (paraglider `7`,
  address type DDB-verified OGN `3`, unregistered random `0`, or connected BLE
  FLARM `2`, stealth `0`, no-track `0`) + 6-hex address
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

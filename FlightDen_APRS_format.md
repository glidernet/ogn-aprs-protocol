# FlightDen APRS format

[FlightDen](https://www.flightden.com/) is a mobile flight recorder. This is
the proposed format for forwarding a pilot's own live position to OGN when
the pilot has enabled public sharing. Sharing is off by default.

## Connection

The phones send fixes to the FlightDen server. The server keeps one APRS-IS
connection open, logs in as `FLIGHTDEN` with software `FlightDen 1.0` and
sends the comment `# FlightDen 1.0` every ten minutes. It resolves
`aprs.glidernet.org` again on reconnect. Testing uses port 15580. Production
on port 14580 requires OGN validation under [Publishing to OGN](Publishing_to_OGN.md).

Login line (placeholder only)

```text
user FLIGHTDEN pass <password> vers FlightDen 1.0
```

Each packet uses TOCALL `OGNFDN` and source callsign `FDN` followed by the
same six uppercase hexadecimal address digits as in the `id` field.
The feeder sends `qOR` with no login in the path or comment. The APRS
server appends the login and clients see `qAR,FLIGHTDEN` or `qAS,FLIGHTDEN`.

## Position

The feeder sends at most one position per aircraft every 20 seconds in
flight. It omits ground positions, stale fixes, replays, imported tracks
and other aircraft's traffic. It does not backfill a gap after reconnecting.

* `HHMMSSh` is the UTC time at which the phone measured the fix. Neither
  receipt nor transmission changes that timestamp.
* Coordinates use degrees and decimal minutes. The two digits of `!Wxy!`
  give the thousandths of a minute for latitude and longitude respectively.
* Course is in degrees true (`360` for north) and ground speed is in knots.
  `A=` is altitude above the geoid in feet. A position without a usable
  course, speed or altitude is omitted.
* The only OGN extra field is `id`. It contains one detail byte followed by
  the 24-bit address, all in hexadecimal. No radio reception fields, pilot
  names, account IDs or device serial numbers are included.

## Identity

Bits 0–1 of the detail byte encode the address type. The feeder uses the
aircraft's ICAO (1) or FLARM (2) address when supplied, so other reports
of that aircraft can be matched. A dedicated OGN address (type 3) in the
range `F10000`–`F9FFFF` requires pilot opt-in and verified registration in
the [OGN Device Database](https://ddb.glidernet.org/). FlightDen does not
register devices on the pilot's behalf. A pilot without a configured
aircraft address gets a random type 0 address for each flight from
`F20000` to `F2FFFF`, outside the ICAO and FLARM ranges. The feeder skips
addresses in use or reserved for an aircraft in FlightDen.

Bits 2–5 encode the aircraft type. The two high bits are clear for these
public reports. The pilot can stop sharing altogether.

| Aircraft | Type | APRS symbol |
| --- | --- | --- |
| Glider | 1 | `/'` |
| Hang glider | 6 | `/g` |
| Paraglider, foot-launched paramotor or paratrike | 7 | `/g` |
| Powered aircraft | 8 | `\^` |

## Synthetic examples

The four addresses below illustrate the format only. In the first packet
`1C` means aircraft type 7 and address type 0. The remaining packets show
an ICAO address (`21`), a FLARM address (`06`) and an OGN address (`1B`).

**What the FlightDen feeder sends to the APRS server**
([test fixtures](valid_messages/OGNFDN_FlightDen.txt))

```text
FDNF2ABCD>OGNFDN,qOR:/123456h4807.40N/00739.47Eg224/014/A=001903 !W73! id1CF2ABCD
FDN123ABC>OGNFDN,qOR:/123506h5030.10N\00110.54W^360/103/A=004133 !W04! id21123ABC
FDND12345>OGNFDN,qOR:/123507h4618.33N/00710.01E'147/051/A=007800 !W30! id06D12345
FDNF1FACE>OGNFDN,qOR:/123508h3307.84S/15120.82Eg270/020/A=001831 !W99! id1BF1FACE
```

**What APRS clients receive** ([client examples](aprsmsgs.txt))

```text
FDNF2ABCD>OGNFDN,qAR,FLIGHTDEN:/123456h4807.40N/00739.47Eg224/014/A=001903 !W73! id1CF2ABCD
FDN123ABC>OGNFDN,qAS,FLIGHTDEN:/123506h5030.10N\00110.54W^360/103/A=004133 !W04! id21123ABC
FDND12345>OGNFDN,qAR,FLIGHTDEN:/123507h4618.33N/00710.01E'147/051/A=007800 !W30! id06D12345
FDNF1FACE>OGNFDN,qAS,FLIGHTDEN:/123508h3307.84S/15120.82Eg270/020/A=001831 !W99! id1BF1FACE
```

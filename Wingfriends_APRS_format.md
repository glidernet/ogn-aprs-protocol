# OGNWFR APRS message specification

Wingfriends (https://wingfriends.com) is a logbook, sites and community app for paragliding and hang
gliding pilots, run by Trollstack AS in Norway. This describes the positions the Wingfriends server
sends to OGN for pilots who turned it on.

## 1 Identifiers and transport

* APRS-IS login: `WINGFRNDS`
* TOCALL: `OGNWFR`
* APRS source callsign: `WFR` followed by the six hex digits of the pilot's ID
* software in the login line: `wingfriends-live 1.0`

```
user WINGFRNDS pass <passcode> vers wingfriends-live 1.0
```

Phones send to the Wingfriends server. The server holds one APRS-IS connection for all pilots, and
each sentence ends its path at `qOR` with no callsign after it. Phones never connect to OGN.

## 2 Position message

```
WFR<address>>OGNWFR,qOR:/<time>h<latitude>/<longitude>'<course>/<speed>/A=<altitude> !W<precision>! id<identifier> <climb>fpm
```

* **time**: UTC, when the phone measured the position, never when it was sent.
* **latitude**, **longitude**: degrees and minutes to two decimals, the third in `!W..!`.
* **course**, **speed**: over the ground, in degrees and knots. North is `360`. `000/000`: not known.
* **altitude**: by GPS, in feet above the EGM96 geoid. A phone that gives height above the WGS84
  ellipsoid (Android) has it converted on the server. Never a pressure height. Without a GPS height,
  or below the sea, nothing is sent.
* **climb**: feet a minute, over about 8 seconds; left out when not known.

No turn rate, signal values, names, or fields of our own.

## 3 Identity and aircraft type

A pilot is given one ID and keeps it. It is drawn at random from `B00000` to `BFFFFF`, and never one that
is in the OGN Device Database (DDB) at that time.

* Until the pilot registers it in the DDB, it is sent as a random ID, address type `0`.
* Once the DDB lists it as an OGN device, it is sent with address type `3`.
* An ID the DDB says is not to be tracked or identified is not sent.

The server downloads the DDB once a day.

| Activity | OGN aircraft type | detail byte, type 0 | detail byte, type 3 |
|---|---|---|---|
| paragliding, speed flying, speed riding, soaring | `7` paraglider | `1C` | `1F` |
| hang gliding | `6` hang glider | `18` | `1B` |
| paramotor, paramotor trike, powered hang glider | `8` powered aircraft | `20` | `23` |

Ground handling and kiting are not sent.

## 4 Consent

Off until the pilot turns OGN on, by name, after being told that the data is public. Only flights the
app records are sent, between its own detection of take-off and landing. Nothing received from others
is relayed.

## 5 Rate

* one position every 20 seconds while flying;
* sooner, never under 10 seconds apart, when the last position carried forward is more than 200 m or
  50 m in height off;
* nothing older than 30 seconds, and nothing queued: what cannot be sent at once is dropped;
* nothing on the ground.

The connection sends a keepalive every 10 minutes and reconnects after 5 seconds, doubling to 120.

## 6 Examples

As the server SENDS them: a paraglider with a random ID, a hang glider with a random ID whose course and
speed are not known, and a paramotor whose ID is registered in the DDB. Clients receive them with
`qAS,WINGFRNDS`.

```
WFRBAB12C>OGNWFR,qOR:/120000h6037.70N/00625.10E'090/017/A=004757 !W01! id1CBAB12C +098fpm
WFRB4D07E>OGNWFR,qOR:/120412h6038.11N/00624.37E'000/000/A=003940 !W52! id18B4D07E -256fpm
WFRB90A3F>OGNWFR,qOR:/121530h6036.92N/00627.48E'215/024/A=002310 !W38! id23B90A3F +059fpm
```

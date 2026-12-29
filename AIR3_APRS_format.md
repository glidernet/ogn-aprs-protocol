# AIR³ APRS format

AIR³ Fly and AIR³ Vario Wear are flight instruments for paragliding and hang gliding:
AIR³ Fly runs on Android watches, phones and tablets (including the AIR³ tablets, which have a
built-in FLARM / FANET module), AIR³ Vario Wear on Wear OS watches.

Both apps can share the pilot's position live. Publishing to OGN is a separate switch,
"Visible on OGN", off by default and only active while the pilot shares his position live.

The apps send their positions over the internet to the AIR³ server, which publishes them to OGN
on one APRS-IS connection for all pilots. This is a non-receiving source: no radio is involved
on this path, so the fields that only a receiver can know (signal strength, frequency offset,
errors) are not sent.

TOCALL: `OGAIR3`
Callsign: the prefix of the address type + the six hex digits of the address sent (see "Address"):
`FLR` for a FLARM address (`ICA` for an ICAO address), so that it deduplicates with the radio
reception of the same device, and `AI3` for a random address
Path: `qAS,AIR3LIVE`
Symbol: `/g` for paragliders and hang gliders, `/'` otherwise

## Login

    user AIR3LIVE pass <APRS passcode> vers air3live 1.0

A keepalive line (`#keepalive`) is sent every 10 minutes. The connection stays open and is
opened again 30 s after it is lost.

## Position

    FLR0A1234>OGAIR3,qAS,AIR3LIVE:/120020h4551.54N/00611.43Eg046/016/A=004961 !W00! id1E0A1234 +118fpm

Fields:

- `120020h` the time of the GPS fix, UTC (not the time it was received or sent)
- `4551.54N/00611.43E` and `!W00!` the position, with the third decimal of the minutes in the
  `!Wxy!` extension, and the `/g` symbol
- `046/016` course over ground and ground speed in knots, computed from the previous position
  sent for this pilot (both 0 for the first position of a session, or after a gap)
- `A=004961` altitude above the geoid in feet: the GPS altitude above mean sea level given by
  Android, or computed with the EGM96 geoid when Android does not give it. Only when there is
  no GPS altitude, the barometric altitude of the standard atmosphere (1013.25 hPa) is sent.
- `id1E0A1234` aircraft type (paraglider 7, hang glider 6, glider 1, powered 8, unknown 0) and
  address type, no stealth, no no-tracking (see "OGN DDB")
- `+118fpm` vertical speed, computed from the previous position sent

## Address

One address per pilot, chosen by the server in this order:

1. The address of the FLARM device the pilot flies with, as address type FLARM (2), so that OGN
   merges it with the radio reception of the same device:
   - the built-in FLARM module of his AIR³ tablet (one module = one address, the same in FLARM
     and FANET), sent even when the module does not answer, since it is soldered on the
     tablet;
   - or, if the built-in module does not answer, an external FLARM device registered in his AIR³
     account, when the pilot chose it in the app;
   - or, on a device without a built-in module, the FLARM device registered in his AIR³ account.
2. Otherwise a random address, address type random (0), drawn again every UTC day in
   `F10000`–`F9FFFF` (outside the ICAO and FLARM ranges) and not present in the OGN DDB. The
   apps never send a stable OGN address (type 3) that is not registered in the DDB.

## Pilot name

    FLR0A1234>OGAIR3,qAS,AIR3LIVE:>120140h Name="Example Pilot"

A status beacon with the name of the pilot's AIR³ account, at most every 5 minutes, and only if
the pilot agreed to be shown with his name on the public AIR³ live map. Plain ASCII (accents
removed, no quotes), 32 characters at most.

## OGN DDB

The server reads the OGN DDB once a day:

- an address marked "not tracked" is never sent;
- an address marked "not identified", or already registered with a name, is sent without the
  name of the AIR³ account.

## How often

- in flight: at most one position every 20 s;
- on the ground (live sharing started before takeoff): about one position per minute;
- nothing after landing; positions older than 3 minutes (late batches) are not sent.

## Contact

https://www.fly-air3.com/

# GolfHaus course data

Hole geometry for golf courses in the United States, the United Kingdom and
Canada, as downloaded by the GolfHaus app the first time a course is opened.

`updates.json` is the app's file of course changes (names, new holes, added
courses) for every country, read when the app opens.

Each file is a JSON object mapping a course id (its OpenStreetMap way or
relation) to that course's holes: tees, lines of play, green outlines, bunkers
and water, packed as integer offsets from the course's position.

```
<country>/<build>/geo-<n>.json
```

A build's files never change once published. New builds get a new folder.

## Licence

The data is derived from OpenStreetMap and is made available under the
[Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL).

© OpenStreetMap contributors. See https://www.openstreetmap.org/copyright.

If you use it, credit OpenStreetMap and keep any database you derive from it
under the same licence.

### Ground heights in the Philippines

Some holes in `updates.json` carry approximate ground heights. They were
produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence
and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and
ESA; all rights reserved.

The organisations in charge of the Copernicus programme by law or by delegation
do not incur any liability for any use of the Copernicus WorldDEM-30.

Anyone passing these heights on must keep this notice and this sentence with
them. Their use here does not mean the Copernicus programme endorses GolfHaus.

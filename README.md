# gtfs-travelski-night-express

A [GTFS](https://gtfs.org) feed for the Travelski Night Express, the winter night trains that take skiers from Paris and the Benelux to the Tarentaise valley in the French Alps.

## Why this exists

Travelski sells the Night Express as part of ski packages and publishes its timetable as images on a landing page. There's no official GTFS feed, so this rebuilds one from the booking API behind their search widget.

This feed also feeds into [Panto](https://getpanto.app), a real-time train tracking app currently in beta.

## Download

**[Download latest GTFS package (`gtfs-travelski-night-express.zip`)](./gtfs-travelski-night-express.zip)**

See `feed_info.txt` in the zip for the date range and `feed_version` (generation date) it currently covers.

## Trains

Each line runs once a week in each direction during the ski season: out on Friday night, back on Saturday night.

- **Paris** (running): Paris Gare d'Austerlitz → Albertville → Moûtiers → Aime-La Plagne → Landry → Bourg-Saint-Maurice
- **Benelux** (suspended): Amsterdam Centraal → Rotterdam Centraal → Anvers-Central (Antwerpen-Centraal) → Bruxelles-Midi → Albertville → Moûtiers → Aime-La Plagne → Bourg-Saint-Maurice

The Benelux line was due to start on 18 December 2026, but its first rotations (18-19 and 25-26 December) were cancelled because of a problem with the traction provider, and nothing is guaranteed beyond that. Its offers disappeared from Travelski's API on 10 December 2026, so the feed currently only contains the Paris line. The line comes back in the feed by itself if the offers reappear.

The returns of 20 and 27 March 2027 arrive at Paris Bercy Bourgogne-Pays d'Auvergne instead of Austerlitz, as Travelski announces on its page and in the API (`arrivalStationVariant`).

The trains are run by [Pegasus Trains](https://pegasus-trains.com) for Travelski.

The timetable isn't the same every week: departure and arrival times shift on some dates (holidays, engineering works). Each distinct timetable becomes its own trip, tied to the dates it runs on through `calendar_dates.txt`.

## Where the data comes from

| Source | What it provides |
|--------|-------------------|
| `api.travelski.com/flight-connector/travelski-night-express` | The endpoint the train search widget on travelski.com calls (found in `cms.travelfactory.fr/component/standalone-component/tf-train-results.js`). With `full_list=true` it pages through every bookable offer of the season, one-way and round trip, with departure and arrival times for each origin/destination pair. |
| [Wikidata](https://www.wikidata.org) | Coordinates and UIC codes for the ten stations, stored in `generate.py` (the Wikidata item is noted next to each). |

The API never gives a train's full stop list, only the pairs it sells (Amsterdam → Aime, Rotterdam → Moûtiers, …). `generate.py` puts each train back together by linking legs that share a stop at the same moment: Amsterdam → Moûtiers and Rotterdam → Moûtiers arrive at Moûtiers at the same minute, so they're the same train. So there's no hardcoded list of lines or stops. A new origin station shows up by itself, as long as its code is added to the station table (the run fails loudly if it isn't).

## Generating

Requires Python 3.10+.

```bash
pip install requests
python3 generate.py
```

About two dozen HTTP requests, a few seconds end to end. Runs automatically every Monday via GitHub Actions.

## Limitations

- **Boarding and alighting only.** Travelski sells tickets from the hubs to the Alps and back, never between two hubs or two Alpine stations. So on the way out hub stops are pickup-only and Alpine stops (Albertville and Landry included) are drop-off-only, and the reverse on the way back, and each stop has a single time (the one printed on the ticket), with no separate arrival and departure.
- **Landry is Paris only.** Only the Paris train calls at Landry (the cancelled Benelux train was also announced to stop there, but the API never sold it).
- **Sold-out legs probably drop out.** Each offer carries a `stock` count, and none has been seen at 0 so far, so sold-out offers are most likely removed from the API. If every combination involving a given stop on a given date sells out, that stop would disappear from that date's trip. The trip itself stays, since other pairs still describe it.
- No fares: prices are dynamic and mostly bundled with accommodation.
- No shapes: the only stops known are hours apart (Bruxelles → Moûtiers is one hop), and the actual routing isn't published, so map-matching would only guess the path.

## License

Feed: [CC0](https://creativecommons.org/publicdomain/zero/1.0/). Station data: © Wikidata contributors, CC0.

Not affiliated with Travelski, Travel Factory, Compagnie des Alpes or Pegasus Trains.

# GTFS East Java

Unofficial [GTFS Schedule](https://gtfs.org) feeds for public transport in East Java, Indonesia.

> **This is a personal community project.** It is not affiliated with, endorsed by, or maintained by KAI, KAI Commuter, DJKA or any government agency. The data may contain mistakes. Check official channels, such as the C-Access app or [kci.id](https://www.kci.id), before you travel.

## Download

| Feed | Download |
|---|---|
| Rail (KAI Commuter, KAI local, KAI airport trains) | [rail.zip](https://github.com/MCXGenesis/GTFS-EastJava/releases/latest/download/rail.zip) |

The link always points to the latest release.

## Coverage

| Line | Route | Trains |
|---|---|---|
| Dhoho | Surabaya Kota - Kertosono - Blitar - Malang - Surabaya Kota | KA 435-446, 448 |
| Penataran | Surabaya Kota - Malang - Blitar - Kertosono - Surabaya Kota | KA 449-461 |
| Blorasura | Cepu - Bojonegoro - Surabaya Pasarturi | KA 462-465 |
| Arjonegoro | Bojonegoro - Surabaya Pasarturi - Sidoarjo | KA 466-474 |
| SuPasPro | Surabaya Kota - Pasuruan - Probolinggo | KA 475-482 |
| Jenggala | Indro / Babat - Surabaya - Sidoarjo / Mojokerto | KA 483-494, 496-506 |
| Pandanwangi (operated by KAI) | Jember - Banyuwangi Kota - Ketapang | KA 507-510 |
| BIAS (operated by KAI) | Caruban - Madiun - Ngawi - Solo - Adi Soemarmo Airport | KA 595-604 |

More lines are planned.

## Scope

- This project covers public transport that serves East Java.
- A service is included if it stops at least once in East Java. Its full route is shown, including stops in other provinces (for example, Blorasura to Cepu in Central Java).
- The rail feed currently covers local and airport trains only. Intercity trains may be added later to the same feed.

## Data source

- Schedules are transcribed by hand from DJKA's official Gapeka 2026 document (Grafik Perjalanan Kereta Api), in effect since 1 December 2026.
- Station coordinates and route shapes © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [ODbL](https://opendatacommons.org/licenses/odbl/). 
- Route shapes and some station coordinates were taken from [DenShubi/Indonesian-Railway-](https://github.com/DenShubi/Indonesian-Railway-), with shapes renamed and limited to the trips in this feed.

## Known limitations

- Station coordinates are approximate and still need to be checked.
- All trips are assumed to run every day.
- The end date in `calendar.txt` is an assumption, not an official expiry date.
- Stations that a train passes without stopping ("Ls") are left out of that trip.
- There are no fares. Contributions are also welcomed :)

## Repository layout

```
bus/                    GTFS text files for buses
rail/                   GTFS text files for trains
.github/workflows/      Validation and release workflow
```

## Validation

A GitHub Actions workflow ([gtfs.yml](.github/workflows/gtfs.yml)) checks every feed with the [MobilityData GTFS Validator](https://github.com/MobilityData/gtfs-validator).

- It runs on pushes to `main`, on pull requests, on tags starting with `gtfs`, and on manual runs.
- It fails if the validator reports any errors. Warnings are listed but do not fail the run.
- Validation reports and built ZIP files are saved as workflow artifacts.
- For `gtfs` tags, the ZIP files are attached to a release only after validation passes.

Passing validation means the feed follows the format. It does not prove that the times or locations are correct.

## Releasing an update

1. Edit the files and update `feed_version` in `feed_info.txt`.
2. Commit, push and wait for the check to pass.
3. Tag the release with a new name starting with `gtfs`:

## Contributing

Corrections are welcome. Please [open an issue](https://github.com/MCXGenesis/GTFS-EastJava/issues) or a pull request, and include your source.

## License

The GTFS data in this repository is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). See [LICENSE](LICENSE) for the full text.

You may use, share and adapt the data, including commercially, if you:

- credit "GTFS East Java" and "© OpenStreetMap contributors", and
- share any adapted version of the database that you publish under the ODbL too.

This license covers only the rights held by this project and OpenStreetMap contributors. Schedules are transcribed from DJKA's Gapeka 2026, whose reuse terms have not been confirmed.
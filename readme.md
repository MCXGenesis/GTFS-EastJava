# GTFS East Java

Unofficial [GTFS Schedule](https://gtfs.org) feeds for public transport in East Java, Indonesia.

> **This is a personal community project.** It is not affiliated with, endorsed by, or maintained by KAI, KAI Commuter, DJKA or any government agency. The data may contain mistakes. Check official channels, such as the C-Access app or [kci.id](https://www.kci.id), before you travel.

## Download

| Feed | Download |
|---|---|
| KAI Commuter | [kai-commuter.zip](https://github.com/MCXGenesis/GTFS-EastJava/releases/latest/download/kai-commuter.zip) |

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

More lines are planned.

## Data source

- Schedules are transcribed by hand from DJKA's official Gapeka 2026 document (Grafik Perjalanan Kereta Api), in effect since 1 December 2026.
- Station coordinates © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL.

## Known limitations

- Station coordinates are approximate and still need to be checked.
- All trips are assumed to run every day.
- The end date in `calendar.txt` is an assumption, not an official expiry date.
- Stations that a train passes without stopping ("Ls") are left out of that trip.
- There is no `shapes.txt` yet, so apps may draw straight lines between stations. Contributions are welcomed :)
- There are no fares. Contributions are also welcomed :)

## Repository layout

```
kai-commuter/           GTFS text files for KAI Commuter
.github/workflows/      Validation and release workflow
```

## Validation

A GitHub Actions workflow ([gtfs.yml](.github/workflows/gtfs.yml)) checks every feed with the [MobilityData GTFS Validator](https://github.com/MobilityData/gtfs-validator).

- It runs on pushes to `main`, on pull requests, on tags starting with `gtfs`, and on manual runs.
- It fails if the validator reports any errors. Warnings are listed but do not fail the run.
- Validation reports and built ZIP files are saved as workflow artifacts.
- For `gapeka` tags, the ZIP files are attached to a release only after validation passes.

Passing validation means the feed follows the format. It does not prove that the times or locations are correct.

## Releasing an update

1. Edit the files and update `feed_version` in `feed_info.txt`.
2. Commit, push and wait for the check to pass.
3. Tag the release with a new name starting with `gtfs`:

## Contributing

Corrections are welcome. Please [open an issue](https://github.com/MCXGenesis/GTFS-EastJava/issues) or a pull request, and include your source.

## License

No license has been chosen yet. The reuse terms of the source data still need to be confirmed.
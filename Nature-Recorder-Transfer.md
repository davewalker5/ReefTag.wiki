_ReefTag_ can transfer identified species from its image database into an existing _Nature Recorder_ database. This provides a way to use ReefTag for visual identification and _Nature Recorder_ for maintaining and analysing wildlife sighting records.

The transfer is a separate command-line operation, not an action within the ReefTag image viewer.

You choose a date and a destination location, and the command creates any required fish species records and adds sightings that are not already present.

## What Gets Transferred?

The command examines _ReefTag_ images whose recorded date matches the date you specify. It uses the identified species associated with those images to create Nature Recorder sightings.

- **Species:** existing Nature Recorder species are reused where their common and scientific names match. Missing species are created in the `Fish` category
- **Sightings:** one record is created for each distinct combination of species, destination location and date, unless that sighting already exists.
- **Unknown markers:** these do not represent an identified species and are not transferred as sightings.

_ReefTag_ may contain several markers for the same species, perhaps across several images taken on the same day. These become one _Nature Recorder_ sighting at the nominated location, not several.

The transfer does not provide an individual count so the new sighting's `Number` field is left empty. Image coordinates and annotation details are not transferred.

## Before you begin

1. Install ReefTag and activate the Python environment used for the project - see [[Installation and Development Environment|Installation-and-Development-Environment]]
2. Ensure that both the _ReefTag_ and _Nature Recorder_ SQLite database files already exist. The transfer does not create either database
3. In Nature Recorder, create the destination location if it does not already exist - the location name supplied to the transfer script must refer to an existing location
4. Ensure that Nature Recorder has a category named `Fish`
5. For any _ReefTag_ species that do not belong in the `Fish` category, create the appropriate category and species record in _Nature Recorder_ before running the transfer - the transfer command only creates missing species under Fish
6. Check that the images to be transferred have the correct recorded date and that their species identifications are ready
7. Make a backup of the _Nature Recorder_ database before the first transfer

### Command-Line Options

| Short option | Long option            | Purpose                                                                       | Required?                          |
| ------------ | ---------------------- | ----------------------------------------------------------------------------- | ---------------------------------- |
| `-r`         | `--reeftag-db`         | Path to the existing ReefTag SQLite database                                  | No, if `REEFTAG_DB_PATH` is set    |
| `-n`         | `--nature-recorder-db` | Path to the existing Nature Recorder SQLite database                          | No, if `NATURE_RECORDER_DB` is set |
| `-l`         | `--location`           | Name of the existing Nature Recorder location to associate with the sightings | **Yes**                            |
| `-d`         | `--date`               | Date of the ReefTag images to transfer, in `YYYY-MM-DD` format                | **Yes**                            |

## Running the transfer

From the ReefTag project directory, with its Python environment active, run:

```bash
python scripts/transfer.py \
  -r /path/to/reeftag.db \
  -n /path/to/nature-recorder.db \
  -l "Maldives" \
  -d 2026-10-13
```

This example transfers identified species from _ReefTag_ images dated 13<sup>th</sup> October 2026, recording sightings at the existing Nature Recorder location named "Maldives".

If the database paths aren't specified in the transfer command, they default to the values set in the following environment variables:

| Database        | Environment Variable |
| --------------- | -------------------- |
| Reef Tag        | `REEFTAG_DB_PATH`    |
| Nature Recorder | `NATURE_RECORDER_DB` |

If those variables are set, and are correct for the required transfer, the command can be shortened to:

```bash
python scripts/transfer.py -l "Reef" -d 2026-10-13
```

## How Species are Matched

Before writing any data, the command checks the species that need to be transferred against the species already held in _Nature Recorder_.

Matching is performed across all species categories:

1. Look for a matching common name
2. If none is found, look for a matching scientific name
3. If a species is found, both names must agree, ignoring differences in case
4. If no species matches, create a new species in the Nature Recorder `Fish` category

If a matching species has conflicting common or scientific names, the transfer stops with an error rather than silently choosing one in which case the names should be corrected or the appropriate _Nature Recorder_ species records added manually before re-running the command.

All species mappings are checked before records are inserted and any failure stops the transfer, so it does not leave behind a partially completed batch.

## How Sightings are Created

For each identified species on the chosen date, the command checks whether Nature Recorder already contains a sighting with the same:

- Species
- Location
- Calendar date

Only the date portion is used for this comparison, so a previously recorded sighting with a time component still counts as an existing sighting.

If a match exists, the command skips it rather than creating a duplicate so the transfer can safely be run again for the same date and location to transfer any new identifications.

## Checking the Result

The command reports the species and sightings it creates and the records it skips.

The console output should be reviewed for any errors or unexpected skips, then _Nature Recorder_ should be used to inspect the sightings for the selected location and date.

For installation and database configuration, see [[Installation and Development Environment|Installation-and-Development-Environment]]. For the image-identification workflow, see the [[User Guide|User-Guide]].

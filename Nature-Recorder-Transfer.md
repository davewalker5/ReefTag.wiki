_ReefTag_ can transfer identified species from its image database into an existing _Nature Recorder_ database. This provides a way to use ReefTag for visual identification and _Nature Recorder_ for maintaining and analysing wildlife sighting records.

The transfer is a separate command-line operation, not an action within the ReefTag image viewer.

You choose a date and a destination location, and the command creates any required categories and species records, then adds sightings that are not already present.

## What Gets Transferred?

The command examines _ReefTag_ images whose recorded date matches the date you specify. It uses the identified species associated with those images to create Nature Recorder sightings.

- **Categories:** Categories required by the species being transferred are matched in _Nature Recorder_ by name, ignoring case, and created when missing
- **Species:** Existing Nature Recorder species are reused where their common and scientific names match and missing species are created under their corresponding category
- **Sightings:** One record is created for each distinct combination of species, location and date, unless that sighting already exists
- **Uncategorised species:** Identifications associated with species that have no category are reported but not transferred

_ReefTag_ may contain several markers for the same species, perhaps across several images taken on the same day. These become one _Nature Recorder_ sighting at the nominated location, not several.

The transfer does not provide an individual count so the new sighting's `Number` field is left empty. Image coordinates and annotation details are not transferred.

## Before you begin

1. Install ReefTag and activate the Python environment used for the project - see [[Installation and Development Environment|Installation-and-Development-Environment]]
2. Ensure that both the _ReefTag_ and _Nature Recorder_ SQLite database files already exist. The transfer does not create either database
3. In Nature Recorder, create the destination location if it does not already exist - the location name supplied to the transfer script must refer to an existing location
4. Check that each species you want to transfer has an appropriate category assigned in _ReefTag_
5. You can edit a species from the _All Species_ tab, or manage the available categories via _Tools → Manage Categories_, to set missing category assignments before transfer
6. Check that the images to be transferred have the correct recorded date and that their species identifications are ready
7. Make a backup of the _Nature Recorder_ database before the transfer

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

## How Categories and Species are Matched

### Categories

The tranfer process checks the _ReefTag_ categories required by the selected identifications against the `Categories` table in _Nature Recorder_. Existing categories are matched by name using a case-insensitive comparison and any missing categories are created automatically.

### Species

The tranfer process checks species against those already held in _Nature Recorder_. Matching is performed across all species categories:

1. Look for a matching common name
2. If none is found, look for a matching scientific name
3. If a species is found, both names must agree, ignoring differences in case
4. If no species matches, create a new species in its corresponding _Nature Recorder_ category

If a matching species has conflicting common or scientific names, the transfer stops with an error before any data is transferred.

## How Sightings are Created

For each identified species on the chosen date, the command checks whether Nature Recorder already contains a sighting with the same:

- Species
- Location
- Date

For the date check, the time is ignored so, for example, the following both count as the same date:

```text
2026-10-19 00:00:00
2026-10-19 09:56:45
```

If a match exists, the command skips it rather than creating a duplicate so the transfer can safely be run again for the same date and location to transfer any new identifications.

## Checking the Result

The command reports the categories, species and sightings it creates, together with skipped records, including identifications whose species have no category.

The console output should be reviewed for any errors or unexpected skips, then _Nature Recorder_ should be used to inspect the sightings for the selected location and date.

For installation and database configuration, see [[Installation and Development Environment|Installation-and-Development-Environment]]. For the image-identification workflow, see the [[User Guide|User-Guide]].

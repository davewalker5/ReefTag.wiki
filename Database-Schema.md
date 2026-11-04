_ReefTag_ stores image references, species, identified fish and locations of fish awaiting identification in a local **SQLite** database. The application uses _yoyo-migrations_ for initial schema creation and subsequent changes. Pending migrations are automatically applied when the application starts.

## Entity relationship diagram

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/database-schema.png" alt="ReefTag database entity relationship diagram" width="100%">

The model contains four principal entities:

- **IMAGE**: a photograph with saved observations or examination status, including its footage date
- **SPECIES**: a reusable species-catalogue entry, with common and scientific names
- **IDENTIFICATION**: one identified fish at a recorded position within one photograph
- **PENDING_IDENTIFICATION**: one fish that has been marked in a photograph but not yet identified

An `IMAGE` can have many `IDENTIFICATION` and `PENDING_IDENTIFICATION` records. A `SPECIES` can be referred to by many `IDENTIFICATION` records. Each `IDENTIFICATION` references exactly one `IMAGE` and one `SPECIES`, while each `PENDING_IDENTIFICATION` references one `IMAGE` and has no species assigned.

## IMAGE

| Field                | Meaning                                                                                       |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `id`                 | SQLite-generated integer primary key                                                          |
| `Name`               | Filename, **including extension**; used as the image's identity                               |
| `Date`               | Original footage date, recorded as a date value (ISO `YYYY-MM-DD` was specified in the brief) |
| `FurtherExamination` | 0 or 1, indicating whether the image has been flagged for further examination                 |

**Important:** The application stores *only the filename*. Matching filenames in different folders therefore refer to the same `IMAGE` record. This simplifies the model but requires unique filenames for distinct photographs that should not share observations.

Adding a pending identification sets `FurtherExamination` to `1`. An image with one or more pending identifications cannot have this flag switched off through the UI. Once no pending identifications remain, the flag can again be changed manually. Clearing the last pending identification restores manual control of the flag; automatic clearing is not part of the documented behaviour.

## SPECIES

| Field            | Meaning                                  |
| ---------------- | ---------------------------------------- |
| `id`             | SQLite-generated integer primary key     |
| `CommonName`     | Common name supplied by the observer     |
| `ScientificName` | Scientific name supplied by the observer |

The species catalogue is shared across all images. A single species can be used for any number of identifications. Names are not automatically verified against an external taxonomy.

## IDENTIFICATION

| Field       | Meaning                                                            |
| ----------- | ------------------------------------------------------------------ |
| `id`        | SQLite-generated integer primary key                               |
| `ImageId`   | Integer foreign key referencing `IMAGE.id`                         |
| `SpeciesId` | Integer foreign key referencing `SPECIES.id`                       |
| `Number`    | Number shown beside the fish marker; scoped to an individual image |
| `X`         | Horizontal pixel coordinate in the original photograph             |
| `Y`         | Vertical pixel coordinate in the original photograph               |

An identification represents one observed individual in one photograph. Several `IDENTIFICATION` records can point to the same `SPECIES` record, even in the same `IMAGE`.

## PENDING_IDENTIFICATION

This table was introduced in v1.2.0 to store fish locations awaiting species identification.

| Field     | Meaning                                                |
| --------- | ------------------------------------------------------ |
| `id`      | SQLite-generated integer primary key                   |
| `ImageId` | Integer foreign key referencing `IMAGE.id`             |
| `X`       | Horizontal pixel coordinate in the original photograph |
| `Y`       | Vertical pixel coordinate in the original photograph   |

A pending identification represents a single unknown fish at a recorded position in one image. It does not reference `SPECIES` and does not have a marker number: the viewer displays it as a red question mark.

Deleting an unknown marker removes its `PENDING_IDENTIFICATION` record. Identifying that fish removes the pending record and creates an `IDENTIFICATION` record using the normal identified-fish workflow.

## Coordinates and Marker Numbering

Coordinates are stored against the original photograph, not the size or position of the preview displayed on screen:

- Origin: the upper-left corner, `(0, 0)`
- `X` increases from left to right
- `Y` increases from top to bottom
- Zooming, panning and brightness adjustments do not modify the stored coordinates or source image

Both identified and pending markers use these original-image coordinates. Only identified markers have per-image numbers; pending markers are shown as unnumbered red question marks.

## Relationships and Integrity

The intended relationships are:

| Relationship                 | Cardinality | Purpose                                         |
| ---------------------------- | ----------- | ----------------------------------------------- |
| `IMAGE` → `IDENTIFICATION`   | One to many | A photograph may contain several annotated fish |
| `SPECIES` → `IDENTIFICATION` | One to many | One species may appear in many observations     |
| `IMAGE` → `PENDING_IDENTIFICATION` | One to many | A photograph may contain several fish awaiting identification |

## Database configuration and migrations

The path to the SQLite file is supplied via the `REEFTAG_DB_PATH` environment variable. This should be an absolute file path, for example:

```bash
export REEFTAG_DB_PATH="$HOME/Documents/ReefTag/reeftag.db"
```

The application creates and migrates the schema as needed on startup using _yoyo-migrations_. The v1.2.0 schema change adds `PENDING_IDENTIFICATION` through a new migration. Users should not need to run SQL scripts to initialise a new installation.

SQLite contains references and observations, not copies of the source images. Back up the database separately from the image files.

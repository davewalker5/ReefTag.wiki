_ReefTag_ allows identification records and unknown markers to be exported to a CSV file and subsequently imported into a _ReefTag_ database, providing a convenient way to back up identification data, transfer records between installations, or combine identification work carried out in separate databases.

## Exporting Data

The export facility saves identification records and unknown markers from the _currently selected image folder_ to a CSV file, so the export option is only available when an image folder is open.

### How to Export

1. Open the folder containing the images whose data you wish to export
2. Select _File → Export_ from the menu
3. Choose a location and filename for the CSV file
4. A summary dialog will show the results of the export, once complete

If the selected CSV file already exists, _ReefTag_ will ask whether you wish to replace it.

If the current folder contains no identification records or unknown markers, the application will display a warning and no file will be exported.

### What Is Exported?

The CSV file contains:

- The image filename and associated observation date
- The image's _Further Examination_ flag
- Identified species, including their category, common name and scientific name
- Identification marker numbers and positions within the image
- Unknown markers and their positions within the image

Each identification or unknown marker is represented by a separate row in the CSV file.

## Importing Data

The import facility reads a previously exported CSV file and adds its records to the current database. Unlike export, import does not require an image folder to be open.

### How to Import

1. Select _File → Import_ from the menu
2. Browse to the CSV file containing the exported ReefTag data
3. Select the file to begin the import
4. A summary dialog will show the results of the import

Imported records are added to the database, with duplicate records skipped automatically.

### Handling Duplicate Records

_ReefTag_ checks imported records against existing data to avoid creating duplicate markers. For species identifications, a record is considered a duplicate when the following details match an existing record:

- Image filename
- Marker number
- X coordinate
- Y coordinate

For unknown markers, a record is considered a duplicate when the following details match:

- Image filename
- X coordinate
- Y coordinate

### Unknown Markers and Further Examination

When an unknown marker is imported, _ReefTag_ automatically sets the _Further Examination_ flag on its associated image, ensuring that images containing unidentified wildlife remain marked for subsequent examination.

## CSV File Format

| Column              | Description                                                            |
| ------------------- | ---------------------------------------------------------------------- |
| Date                | Observation date in YYYY-MM-DD format                                  |
| Image               | Image filename                                                         |
| Further Examination | Image's _Further Examination_ flag                                     |
| Type                | `IDENTIFICATION` for identified species, `UNKNOWN` for unknown markers |
| Number              | Identification marker number                                           |
| X                   | Horizontal marker coordinate                                           |
| Y                   | Vertical marker coordinate                                             |
| Category            | Species category                                                       |
| Common Name         | Species common name                                                    |
| Scientific Name     | Species scientific name                                                |

For unknown markers, the `Number`, `Category`, `Common Name` and `Scientific Name` columns are left blank.

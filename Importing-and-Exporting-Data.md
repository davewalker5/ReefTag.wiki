## Exporting Data

The export facility saves identification records and unknown markers from the _currently selected image folder_ to a CSV file, so the export option is only available when an image folder is open.

### How to Export

1. Open the folder containing the images for which identifications and unknown markers are to be exported
2. Select _File → Export_ from the menu
3. Choose a location and filename for the CSV file
4. A summary dialog will show the results of the export, once complete

If the current folder contains no identification records or unknown markers, the application will display a warning and no file will be exported.

## Importing Data

The import facility reads a previously exported CSV file and adds its records to the current database. Unlike export, import does not require an image folder to be open.

### How to Import

1. Select _File → Import_ from the menu
2. Browse to the CSV file containing the data for import
3. Select the file to import it
4. A summary dialog will show the results of the import

Imported records are added to the database, with duplicate records skipped automatically.

### Handling Duplicate Records

_ReefTag_ checks imported records against existing data to avoid creating duplicate markers. For species identifications, a record is considered a duplicate when the following details match an existing record:

- Folder path
- Image filename
- Marker number
- X coordinate
- Y coordinate

For unknown markers, a record is considered a duplicate when the following details match:

- Folder path
- Image filename
- X coordinate
- Y coordinate

### Unknown Markers and Further Examination

When an unknown marker is imported, _ReefTag_ automatically sets the _Further Examination_ flag on its associated image, ensuring that images containing unidentified wildlife remain marked for subsequent examination.

## CSV File Format

| Column              | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| Date                | Observation date associated with the folder (`YYYY-MM-DD`)                   |
| Folder              | Path to the folder containing the image                                      |
| Location            | Name of the location associated with the folder                              |
| Region              | Location's administrative region                                             |
| Country             | Location's country                                                           |
| Latitude            | Optional latitude in decimal format                                          |
| Longitude           | Optional longitude in decimal format                                         |
| Image               | Image filename and extension                                                 |
| Further Examination | Image's further examination flag, 0 or 1                                     |
| Type                | `IDENTIFICATION` for identification records or `UNKNOWN` for unknown markers |
| Number              | Identification marker number or blank for unknown markers                    |
| X                   | Horizontal marker coordinate in the original image                           |
| Y                   | Vertical marker coordinate in the original image                             |
| Category            | Species category or blank for unknown markers                                |
| Common Name         | Species common name or blank for unknown markers                             |
| Scientific Name     | Species scientific name or blank for unknown markers                         |

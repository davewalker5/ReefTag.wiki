The _Folder Management_ window is used to manage the folders associated with recorded images, check image availability, update folder locations and maintain default footage dates.

If a folder is moved, renamed or temporarily disconnected, _Folder Management_ allows you to reconnect saved image records to their new location without losing the associated identification data.

Note that the functionality updates the information stored in _ReefTag's_ database only - it does not move, copy, rename or modify image files on disk.

## The Folder Management Window

Select _Tools → Manage Folders_ to open the Folder Management window. It provides a consolidated view of all the folders registered in _ReefTag_, together with their default dates and image availability:

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/folder-management.png" alt="ReefTag Folder Management" width="100%">

The following information is displayed:

| Column         | Description                                                                   |
| -------------- | ----------------------------------------------------------------------------- |
| Status         | An indicator showing the availability of the folder and its associated images |
| Path           | The current filesystem location of the folder                                 |
| Date           | The default footage date associated with the folder                           |
| Images         | The number of image records associated with the folder                        |
| Missing        | The number of associated images that cannot be found                          |
| Current Folder | An arrow identifies the currently selected folder, if any                     |

### Folder Status Indicators

When the window opens, _ReefTag_ validates each registered folder and checks the availability of its associated images. Three status indicators are used:

| Indicator                | Meaning                                                                |
| ------------------------ | ---------------------------------------------------------------------- |
| 🟢 ✓ Green tick           | The folder is accessible and all expected images are present           |
| 🟡 ? Yellow question mark | The folder contains some, but not all, of its expected images          |
| 🔴 * Red asterisk         | None of the expected images can be found, or the folder is unavailable |

For example, a folder containing 100 registered images, of which 5 are missing, would display:

- Images: 100
- Missing: 5
- Status: Yellow question mark

This makes it possible to identify incomplete or inaccessible image collections at a glance.

## Changing a Folder Location

1. Double-click the _Path_ for the folder in the _Folder Management Window_
2. Use the folder selection dialog to choose the replacement directory
3. _ReefTag_ validates the selected directory against the expected image filenames
4. Once the replacement is accepted, the changes are saved immediately

### Folder Validation

When a replacement folder is selected, _ReefTag_ applies the following folder-validation logic:

| Validation Result                | Outcome                                                                                                                            |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| All Expected Images Are Present  | The mapping is accepted and the stored path is updated                                                                             |
| Some Expected Images Are Missing | The partial match is reported and the option given to apply or cancel the replacement                                              |
| No Expected Images Are Present   | The replacement folder is rejected                                                                                                 |
| Conflicting Image Paths          | If a replacement folder would produce image paths that conflict with existing database records, the replacement folder is rejected |

## Changing a Default Date

Each registered folder has an associated default footage date that can be maintained directly from the _Folder Management_ window:

1. Double-click the _Date_ for the folder in the _Folder Management Window_
2. Select the required date using the date picker
3. The new default date is saved immediately

## Automatic Checks at Startup

_ReefTag_ checks the integrity of its registered folders when the application starts.

If all folder locations are valid, startup proceeds normally but if a problem is detected, the Folder Management window is displayed, allowing the affected folders to be reviewed and corrected.

Folder mapping problems do not require the underlying image or identification records to be modified or deleted.

## Preservation of Observations

Changing a folder location updates the stored filesystem references only and preserves the following information:

- Image records and their identifiers
- Original footage dates
- Species identifications
- Unknown markers
- Further Examination flags

## Limitations and Special Cases

### Temporarily Unavailable Folders

A folder may be inaccessible because an external drive is disconnected, a network location is unavailable or filesystem permissions have changed.

In these cases, restoring access to the original folder may be preferable to selecting a replacement.

### Older Filename-Only Records

Before version 1.5.0, _ReefTag_ stored only image filenames and extensions, without their full directory paths. These records do not contain sufficient information to determine their original folder locations automatically and a manual database update will be required to migrate these records to the later format.

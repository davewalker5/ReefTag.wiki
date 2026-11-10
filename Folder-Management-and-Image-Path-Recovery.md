If a folder is moved, renamed or temporarily disconnected, _Folder Management_ allows you to reconnect saved image records to their new location without losing the associated identification data.

Select _Tools → Manage Folders_ to see the registered folders:

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/folder-management.png" alt="ReefTag Folder Management" width="100%">

| Column         | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Status         | Folder and associated-image availability indicator                    |
| Path           | Folder path                                                           |
| Location       | Name of the geographical location assigned to the folder, if any      |
| Date           | Observation date shared by the images in that folder                  |
| Images         | Number of image records associated with the folder                    |
| Missing        | Number of registered image files that cannot be found                 |
| Current Folder | Arrow indicating the folder currently open in the main window, if any |

### Folder Status Indicators

On opening the window, _ReefTag_ validates the registered folders and their expected images:

| Indicator                | Meaning                                                     |
| ------------------------ | ----------------------------------------------------------- |
| Green tick (✓)           | Folder accessible and all expected images present           |
| Yellow question mark (?) | Some, but not all, expected images are present              |
| Red asterisk (*)         | Folder unavailable or none of the expected images are found |

For example, a folder with 100 registered images and five missing images shows `images` as 100, `missing` as 5 and the status indicator as a yellow question mark.

## Editing Folder Details

Double-click anywhere on a folder's row in the table to open the _Folder Editor_:

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/folder-editor.png" alt="ReefTag Folder Editor" width="100%">

Use the `...` button to select the replacement folder. The replacement folder path is validated as follows:

| Validation result           | Outcome                                                          |
| --------------------------- | ---------------------------------------------------------------- |
| All expected images present | Replacement accepted                                             |
| Some images missing         | Partial match reported, with an option to proceed or cancel      |
| No expected images present  | Replacement rejected                                             |
| Conflicting image paths     | Replacement rejected to prevent collisions with existing records |

Note that updating a folder path changes the information stored in _ReefTag's_ database only - it does not move, copy, rename or modify image files on disk.

Use the _Location_ drop-down to specify the geographical location associated with the folder and the date picker to set the observation date.

Available locations are created and edited separately through _Tools → Manage Locations_ - see [[Geographical Location Management|Geographical-Location-Management]] for details.

## Automatic Checks at Startup

_ReefTag_ checks the availability of its registered folders on startup. If it detects a problem, it opens _Folder Management_ automatically so affected folders can be inspected or corrected.

## Preservation of Observations

Folder remapping preserves image records, identification markers, unknown markers and _Further Examination_ flags. Folder dates and location assignments remain associated with the folder unless you explicitly edit them.

## Older Filename-Only Records

Before version 1.5.0, _ReefTag_ stored only filenames and extensions, without sufficient path information to recover the source folder automatically. Such records may require manual database correction before they can be reconciled with the newer folder-based model.

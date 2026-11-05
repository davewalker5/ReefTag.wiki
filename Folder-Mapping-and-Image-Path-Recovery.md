_ReefTag_ stores the full path of each recorded photograph. If a folder is moved, renamed or temporarily disconnected, _Folder Mapping_ allows you to reconnect your saved observations to its new location.

Folder mapping changes only the paths stored in ReefTag's database. It does not move, copy or modify any photographs.

## When the Check Runs

_ReefTag_ automatically checks the folders referenced by its image records every time the application starts:

- If all folders exist, startup continues normally without displaying a message
- If one or more folders cannot be found, the _Folder Mapping_ dialog opens
- If you choose not to resolve a missing folder, ReefTag continues to operate normally

The startup check examines folder locations, not individual photographs, and it does not search your computer for missing files. A missing photograph within an existing folder will therefore not trigger folder mapping.

You can repeat the check at any time by selecting _Tools → Check Image Paths_.

## Mapping a Missing Folder

The _Folder Mapping_ dialog presents missing folders in alphabetical order, one at a time. For each folder, it displays the original path and the number of image records affected.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/folder-mapping.png" alt="Folder Mapping" width="100%">

To map a folder:

1. Review the original folder path displayed in the dialog
2. Enter the new folder location in the path field, or click _..._ to select it using the standard folder picker
3. When a replacement folder is selected, _ReefTag_ immediately validates it against the expected image filenames
4. If validation succeeds, the new image paths are saved to the database immediately
5. Use `Next >>` to move to the next folder, or _Done_ to close the dialog

There is no separate save operation. Once a replacement folder has been successfully validated and accepted, its mapping is saved without requiring the user to click Next or Done.

The replacement folder must exist and be accessible. _ReefTag_ checks filenames directly within that folder but does not search subfolders.

### What Happens if Some Images are Missing?

If the selected replacement folder contains all the expected photographs, _ReefTag_ accepts and saves the mapping automatically.

If only some photographs are found, _ReefTag_ displays the number of matches and asks whether you want to proceed.

Choosing _Yes_ updates the stored paths for **all images originally associated with that folder**, including photographs that are not currently present in the replacement folder.

This is intentional, as the folder's new location is treated as confirmed even if some of its photographs are temporarily unavailable or have been removed.

As a result:

- _ReefTag_ will not repeatedly request mapping for the same folder merely because individual photographs are missing
- Records for missing photographs are preserved, with paths pointing to their expected location within the replacement folder
- Those photographs will remain unavailable until their files are restored to the expected location

Choosing _Cancel_ leaves the mapping unchanged and allows you to select another folder.

If none of the expected photographs is found, _ReefTag_ rejects the replacement folder. You must choose another location or leave the mapping unresolved.

## Navigating Between Folders

When multiple folders are missing, the dialog allows you to move between them independently of the mapping process.

| Control   | Action                                                                                                                  |
| --------- | ----------------------------------------------------------------------------------------------------------------------- |
| `<< Back` | Move to the previous folder                                                                                             |
| `Next >>` | Move to the next folder                                                                                                 |
| _Skip_    | Leave the current folder unresolved and advance to the next entry, disabled once a validated replacement has been saved |
| _Done_    | Close the Folder Mapping dialog, leaving any unresolved folders unchanged                                               |

The buttons appear in the order shown in the screenshot: Back, Next, Skip and Done.

Unlike the mapping operation, Back and Next do not validate or save any paths. They are navigation controls only.

Mappings are saved as soon as a valid replacement folder is selected and confirmed. Consequently, moving backwards or forwards does not undo any previously completed mappings.

If you return to a folder that has already been successfully mapped, its replacement path is displayed as read-only. The mapping is not repeated.

The _Done_ button is always available and closes the dialog regardless of which folder is currently displayed. It does not perform any additional mapping operations.

### Skipping a Folder

Skipping is useful when a folder is only temporarily unavailable, such as when an external drive is disconnected.

Selecting _Skip_ leaves the current folder's image paths unchanged and moves to the next entry. If the current folder is the final entry, the dialog closes.

Alternatively, selecting _Done_ closes the dialog immediately, leaving all unresolved folders unchanged.

Any mappings already completed during the session remain saved.

_ReefTag_ continues to operate normally, and unresolved folders can be reconsidered the next time folder mapping is run.

## Observations are Preserved

Folder mapping changes only the full image paths stored in the database. All existing observation information is preserved, including:

- Image records and their identifiers
- Footage dates
- Species identifications
- Unknown markers
- Further Examination flags

Each successfully validated folder mapping is saved immediately as a single database transaction. If an update fails, none of that folder's paths are changed.

## Limitations and Special Cases

There are a few circumstances worth being aware of.

### Individual Missing Photographs

Folder mapping checks whether the referenced folders exist. It does not report individual missing photographs within otherwise accessible folders.

### Temporarily Inaccessible Folders

A folder may be unavailable because a drive is disconnected or access is restricted. _ReefTag_ does not automatically assume that such a folder has been relocated.

### Conflicting Image Paths

If a replacement location would create a conflict with image records already stored under those full paths, _ReefTag_ reports the problem without merging or replacing existing observations. Choose another location or leave the folder unresolved.

### Older Filename-Only Records

Prior to version 1.5.0, only the image filename and extension were stored in the database. This does not provide enough information to identify the original directory. _ReefTag_ reports these records and leaves them unchanged.

For such records, a manual change to the SQLite database is necessary.

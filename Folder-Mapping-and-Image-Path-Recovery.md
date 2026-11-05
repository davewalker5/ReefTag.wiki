_ReefTag_ stores the full path of each image. If a folder is moved, renamed or temporarily disconnected, _Folder Mapping_ allows you to reconnect your saved observations to its new location.

Folder mapping changes only the paths stored in _ReefTag's_ database. It does not move, copy or modify any images.

## When the Check Runs

_ReefTag_ automatically checks the folders referenced by its image records every time the application starts:

- If all folders exist, startup continues normally without displaying a message
- If one or more folders cannot be found, the _Folder Mapping_ dialog opens
- If you choose not to resolve a missing folder, _ReefTag_ continues to operate normally

The startup check examines folder locations, not individual images, and it does not search your computer for missing files. A missing image within an existing folder will therefore not trigger folder mapping.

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

If the selected replacement folder contains all the expected images, _ReefTag_ accepts and saves the mapping automatically.

If only some images are found, _ReefTag_ displays the number of matches and asks whether you want to proceed. Choosing _Yes_ updates the stored paths for all images originally associated with that folder, including images that are not currently present in the replacement folder. This is intentional, as the folder's new location is treated as confirmed even if some of its images are temporarily unavailable or have been removed.

As a result:

- _ReefTag_ will not repeatedly request mapping for the same folder merely because individual images are missing
- Records for missing images are preserved, with paths pointing to their expected location within the replacement folder
- Those images will remain unavailable until their files are restored to the expected location

Choosing _Cancel_ leaves the mapping unchanged and allows you to select another folder.

If none of the expected images is found, _ReefTag_ rejects the replacement folder. You must choose another location or leave the mapping unresolved.

## Observations are Preserved

Folder mapping changes only the full image paths stored in the database. All existing observation information is preserved, including:

- Image records and their identifiers
- Footage dates
- Species identifications
- Unknown markers
- Further Examination flags

Each successfully validated folder mapping is saved immediately as a single database transaction. If an update fails, none of that folder's paths are changed.

## Limitations and Special Cases

There are a few circumstances worth being aware of:

### Individual Missing images

Folder mapping checks whether the referenced folders exist. It does not report individual missing images within otherwise accessible folders.

### Temporarily Inaccessible Folders

A folder may be unavailable because a drive is disconnected or access is restricted.

### Conflicting Image Paths

If a replacement location would create a conflict with image records already stored under those full paths, _ReefTag_ reports the problem without updating image records with replacement folder. Choose another location or leave the folder unresolved.

### Older Filename-Only Records

Prior to version 1.5.0, only the image filename and extension were stored in the database. This does not provide enough information to identify the original directory. _ReefTag_ reports these records and leaves them unchanged.

For such records, a manual change to the SQLite database is necessary.

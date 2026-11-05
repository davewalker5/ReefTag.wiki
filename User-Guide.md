_ReefTag_ provides a single workspace in which to browse underwater photographs, identify fish, mark fish that still need identification and build a catalogue of observations.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

## The Main Window

The window is divided into three main areas:

- _Left:_ the selected folder path, a large image preview, brightness and zoom sliders, _Reset_, folder controls and _Footage Date_
- _Upper right:_ the image file list, with filenames, sizes (MiB), an indicator for already-tagged images and a separate Further Examination flag
- _Lower right:_ the _Current Image_ and _All Species_ views, including a species filter in the _All Species_ table

The status bar at the bottom provides brief feedback, such as confirmation when an identification is saved.

## Choose a Folder and Browse Photographs

1. Select _Choose Folder..._
2. Choose a local folder containing still photographs
3. Select a filename in the list to display its preview
4. Use _Refresh Folder_ to rescan the currently selected folder after adding or changing files

_ReefTag_ recognises PNG and JPEG files (`.png`, `.jpg`, `.jpeg`, regardless of extension case). It scans the selected directory only, not its subdirectories.

Each file's size is displayed in MiB. A tick in the first column indicates that the image already has recorded identifications; hovering over the indicator shows the tag count.

An asterisk in the second column indicates that the image has been flagged for further examination. Click the column to turn the flag on or off when the image has no unknown markers.

Adding an unknown marker automatically flags its image for Further Examination. While at least one unknown marker remains on that image, the flag cannot be turned off. When no unknown markers remain, you can manage the flag manually again; resolving unknown markers does not necessarily mean that no further examination is needed.

## Find Photographs Containing a Species

The _All Species_ tab can filter the file list to photographs in which a particular species has already been identified.

1. Select _All Species_ in the lower-right panel
2. Locate the species you want to find in the catalogue
3. Click the filter icon in the third column beside that species. The icon changes colour to indicate that the filter is active
4. The upper-right file list now shows only photographs with recorded identifications for the selected species. Select different filenames to browse the matching photographs; changing images doesn't clear the filter
5. Click the same filter icon again to remove the filter and return to the unfiltered file list

The filter is based on saved species identifications, not visual recognition of fish in the photographs. An unknown marker does not establish a species match. Filtering affects which photographs appear in the file list; it does not remove or alter identifications or markers in the database.

Filters are temporary and are not persisted when _ReefTag_ is restarted_.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-filter.png" alt="All Species tab showing an active species filter and the matching photograph list" width="100%">

## Examine an Image

The controls beneath the preview help you inspect fish without altering the photograph:

| Control              | Behaviour                                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Brightness           | Changes the displayed preview only, not the source image or marker appearance                                     |
| Zoom                 | Enlarges the view from the fitted image size to a maximum of 400%; zooming below the fitted view is not supported |
| Right-click and drag | Pans a zoomed image, within the boundaries of the photograph                                                      |
| Reset                | Restores neutral brightness, fitted zoom and centred positioning                                                  |

The coordinates of saved fish markers are anchored to the original image, so zooming, panning and resizing the window do not change their recorded positions.

Switching to a different image resets brightness and zoom. Refreshing the currently selected image preserves those adjustments.

## Identify a Fish

1. Select an image
2. Click the position of the fish you want to record
3. In the identification details dialog, choose a species already in the catalogue or enter a new common name and scientific name
4. Confirm the identification to save it
5. Select _Cancel_ to leave the observation unchanged

A numbered marker appears at the clicked position, and the identification appears in the _Current Image_ table. The same species can be used for several fish in one image or across multiple images.

Image marker numbers identify individual annotations, not species. For example, two Moorish idols may be markers _1_ and _2_, both referring to _Zanclus cornutus_.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-identification-details.png" alt="Species Identification Details dialog" width="100%">

## Mark a Fish as Unknown

You do not need to know the species before recording where a fish appears in an image.

1. Click the fish in the image preview, just as you would for an ordinary identification
2. In the _Species Identification Details_ dialog, click the _Unknown_ button
3. _ReefTag_ saves an unknown marker at the clicked location and displays it as a red question mark, without a number
4. The image is automatically flagged for further examination

Unknown markers are saved with the image and reappear when you load it again. You can therefore continue working through a folder without losing the positions of fish you want to identify later.

### Resolve or Remove an Unknown Marker

Click the red question-mark marker to reopen the _Species Identification Details_ dialog. You can then:

- Identify the fish by choosing or entering a species and clicking _OK_. _ReefTag_ removes the unknown marker and creates an ordinary numbered identification marker at that location.
- Delete the marker by clicking on the _Delete_ button to remove the unknown observation without creating an identification

As long as an image contains at least one unknown marker, it must remain flagged for Further Examination. Once all its unknown markers have been identified or deleted, the flag can again be toggled manually. If further examination is no longer needed, check the flag separately.

## Review, Change or Delete an Identification

To review an existing identification, click its numbered marker. The editing dialog allows the recorded species to be changed, or the identification to be deleted with confirmation.

Deleting one identification does not delete its species from the shared catalogue or alter other surviving annotations.

The original image remains untouched throughout.

## Record the Footage Date

Use _Footage Date_ beneath the preview to associate the photograph with its original recording date. This refers to the date the footage was captured, _not_ the date you made the identification.

The date is stored with the image record in the observations database. Check the displayed value when moving between images or working with footage captured on different days.

## Saved Observations and Session Restoration

When an identification is saved, _ReefTag_ writes the observation to its SQLite database. Reopening the photograph displays its previously saved numbered identification markers, unknown question-mark markers and identification rows.

_ReefTag_ also remembers your last folder and successfully loaded image, where the files remain available. Brightness and zoom settings for the last image are restored after that image loads successfully.

The application does _not_ store copies of the photographs in the database. Moving, renaming or deleting the image files can affect your ability to view them again.

### Full Paths Identify Images

An image is identified by its full path, including its filename and extension so, for example, two different folders containing `image.png` have separate annotations, unknown markers, further examination status and footage dates.

If a folder is moved, renamed or disconnected, ReefTag offers _Folder Mapping_ at startup. You can select a replacement location or skip it and continue working. Choose _Tools → Check Image Paths_ to repeat the check manually. See [[Folder Mapping and Image Path Recovery|Folder-Mapping-and-Image-Path-Recovery]] for validation, navigation and recovery details.

For setup information, see [[Installation and Development Environment|Installation-and-Development-Environment]]. For how observations are stored, see [[Database Schema|Database-Schema]].

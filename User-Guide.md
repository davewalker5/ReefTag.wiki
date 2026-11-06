_ReefTag_ provides a single workspace in which to browse underwater images, identify animals, mark those that still need identification and build a catalogue of observations.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

## Choose a Folder and Browse images

1. Select _Choose Folder..._
2. Choose a local folder containing still images
3. If the folder has no saved default footage date, choose its recording date in the prompt. ReefTag remembers this date for that folder
4. Select a filename in the list to display its preview
5. Use _Refresh Folder_ to rescan the currently selected folder after adding or changing files

When a folder is selected, _ReefTag_ scans its contents for PNG and JPEG files (`.png`, `.jpg`, `.jpeg`) and populates the file list, displaying each file's size in Mb:

- A tick in the first column indicates that the image already has recorded identifications
- Hovering over the indicator shows the tag count for that image
- An asterisk in the second column indicates that the image has been flagged for further examination
- Clicking the asterisk will toggle the flag unless the image has some "unknown species" markers, in which case the flag cannot be toggled off until those markers have been deleted or resolved.

## Find images Containing a Species

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-filter.png" alt="All Species tab showing an active species filter and the matching image list" width="100%">

The _All Species_ tab can filter the file list to images in which a particular species has already been identified:

1. Select _All Species_ in the lower-right panel
2. Locate the species you want to find in the catalogue
3. Click the filter icon in the third column beside that species. The icon changes colour to indicate that the filter is active
4. The upper-right file list now shows only images with recorded identifications for the selected species. Select different filenames to browse the matching images; changing images doesn't clear the filter
5. Click the same filter icon again to remove the filter and return to the unfiltered file list

## Examine an Image

The controls beneath the preview help you inspect fish without altering the image:

| Control              | Behaviour                                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Brightness           | Changes the displayed preview only, not the source image or marker appearance                                     |
| Zoom                 | Enlarges the view from the fitted image size to a maximum of 400%; zooming below the fitted view is not supported |
| Right-click and drag | Pans a zoomed image, within the boundaries of the image                                                           |
| Scrollbars           | Move horizontally and vertically through a zoomed image; when fully zoomed out, the bars span the image extent    |
| Reset                | Restores neutral brightness, fitted zoom and centred positioning                                                  |

The coordinates of saved fish markers are anchored to the original image, so zooming, panning and resizing the window do not change their recorded positions.

Switching to a different image resets brightness and zoom. Refreshing the currently selected image preserves those adjustments.

## Identify a Fish

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-identification-details.png" alt="Species Identification Details dialog" width="100%">

1. Select an image
2. Click the position of the fish you want to record
3. In the identification details dialog, choose a species already in the catalogue or enter a new common name and scientific name
4. Review or choose the optional _Category_ value
5. Choosing an existing species selects its saved category automatically and if it has none, the field remains blank
6. For a new species, choose a category if appropriate or leave it blank
7. Confirm the identification to save it
8. Select _Cancel_ to leave the observation unchanged

A numbered marker appears at the clicked position, and the identification appears in the _Current Image_ table. The same species can be used for several fish in one image or across multiple images so, for example, two Moorish idols may be markers _1_ and _2_, both referring to _Zanclus cornutus_.

## Manage Species and Categories

### Edit a Species

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-editor.png" alt="Species Editor, showing common and scientific names and category selection" width="100%">

1. Select the _All Species_ tab in the lower-right panel
2. Double-click the species you want to edit
3. In the _Species Editor_, update its _Common Name_, _Scientific Name_ or _Category_
4. Choose _OK_ to save, or _Cancel_ to close without saving

The editor checks that the change does not create a duplicate species and the category dropdown includes a blank option, so an existing category assignment can be removed.

### Manage Categories

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/category-management.png" alt="Species Categories window, showing category names and associated species counts" width="100%">

Choose _Tools → Manage Categories_ to open the _Species Categories_ management window. This lists each category, together with the number of catalogue species assigned to it.

- Select _Add Category_ to create a new category
- Double-click a category name to edit it
- Names must not be blank or duplicate another category
- Use the trash icon to delete a category
- Deletion is available only when its species count is zero, and prompts for confirmation before deleting the category
- Select _OK_ to close the category window

Renaming a category updates the shared category entry, so species associated with that category automatically inherit the updated category name.

## Mark a Fish as Unknown

You do not need to know the species before recording where a fish appears in an image:

1. Click the fish in the image preview, just as you would for an ordinary identification
2. In the _Species Identification Details_ dialog, click the _Unknown_ button
3. _ReefTag_ saves an unknown marker at the clicked location and displays it as a red question mark, without a number
4. The image is automatically flagged for further examination

Unknown markers are saved with the image and reappear when you load it again. You can therefore continue working through a folder without losing the positions of fish you want to identify later.

### Resolve or Remove an Unknown Marker

Click the red question-mark marker to reopen the _Species Identification Details_ dialog. You can then:

- Identify the fish by choosing or entering a species and clicking _OK_. _ReefTag_ removes the unknown marker and creates an ordinary numbered identification marker at that location
- Delete the marker by clicking on the _Delete_ button to remove the unknown observation without creating an identification

As long as an image contains at least one unknown marker, it must remain flagged for _Further Examination_. Once all its unknown markers have been identified or deleted, the flag can again be toggled manually.

## Review, Change or Delete an Identification

To review an existing identification, click its numbered marker. This shows the _Species Identification Details_ window to allow the associated species to be reviewed and, if necessary, changed or deleted.

Deleting an identification does not delete its species from the shared catalogue or alter other remaining annotations.

## Record the Footage Date

_Footage Date_ beneath the preview identifies when the original footage was recorded, _not_ when an identification was made. _ReefTag_ uses a default footage date for each folder, reducing the need to enter the same date repeatedly when working through a set of images.

### Set a Folder's Default Footage Date

1. Select _Choose Folder..._ and choose the folder containing your images
2. If the folder has not been used before, _ReefTag_ prompts you to choose its default footage date

_ReefTag_ saves the folder and its default date in user preferences and recalls it when you open the folder again. To change the date later, select the folder and choose _Tools → Set Default Date_.

Changing a folder's default sets the date that will be used for images that don't have a saved image record but does not replace dates already stored against individual images.

### How the Footage Date Is Displayed

| Current selection                            | Footage Date display                |
| -------------------------------------------- | ----------------------------------- |
| No folder selected                           | Empty                               |
| Folder selected, no image selected           | The folder's default footage date   |
| Image selected, image is in the database     | The date saved on that image record |
| Image selected, image is not in the database | The folder's default footage date   |

The _Footage Date_ control is enabled only when an image is selected for preview.

### Change the Date for an Individual Image

1. Select the image in the file list
2. Check the _Footage Date_ shown beneath the preview
3. If the image was recorded on a different day, choose the correct date in the _Footage Date_ control

_ReefTag_ saves the change immediately against that image. If it already has a database record, its date is updated and if it has no record, the application creates one with the selected date, even if no fish have yet been identified in that image.

## Saved Observations and Session Restoration

When an identification is saved, _ReefTag_ writes the observation to its database. Reopening the image displays its previously saved numbered identification markers, unknown markers and _Current Image_ identification details.

_ReefTag_ also remembers your last folder and successfully loaded image, where the files remain available. Brightness and zoom settings for the last image are restored after that image loads successfully.

The application does _not_ store copies of the images in the database. Moving, renaming or deleting the image files can affect your ability to view them again.

### Full Paths Identify Images

An image is identified by its full path, including its filename and extension so, for example, two different folders containing `image.png` have separate annotations, unknown markers, further examination status and footage dates.

If a folder is moved, renamed or disconnected, ReefTag offers _Folder Mapping_ at startup. You can select a replacement location or skip it and continue working. When a folder mapping updates image paths, it also updates the saved folder-to-default-date mapping in user preferences, preserving the association with the footage date. Choose _Tools → Check Image Paths_ to repeat the check manually. See [[Folder Mapping and Image Path Recovery|Folder-Mapping-and-Image-Path-Recovery]] for validation, navigation and recovery details.

For category-aware export of observations, see [[Nature Recorder Transfer|Nature-Recorder-Transfer]]. For setup information, see [[Installation and Development Environment|Installation-and-Development-Environment]]. For how observations are stored, see [[Database Schema|Database-Schema]].

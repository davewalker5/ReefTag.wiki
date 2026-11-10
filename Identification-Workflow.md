<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

## Choose a Folder and Browse images

1. Select _Choose Folder..._
2. Choose a local folder containing still images
3. Confirm the folder’s footage date and location in _Tools → Manage Folders_
4. Select a filename in the list to display its preview
5. Use _Refresh Folder_ to rescan the currently selected folder after adding or removing files

When a folder is selected, _ReefTag_ scans its contents for PNG and JPEG files (`.png`, `.jpg`, `.jpeg`) and populates the file list:

- A tick in the first column indicates that the image has some species identifications
- Hovering over the indicator shows the marker count for that image
- An asterisk in the second column indicates that the image has been flagged for further examination
- Clicking the asterisk will toggle the flag unless the image has some "unknown species" markers, in which case the flag cannot be toggled off until those markers have been deleted or resolved

## Image Preview

The following controls underneath the preview window allow you to adjust the image preview:

| Control    | Behaviour                                                                     |
| ---------- | ----------------------------------------------------------------------------- |
| Brightness | Changes the displayed preview only, not the source image or marker appearance |
| Zoom       | Enlarges the view from the fitted image size                                  |
| Reset      | Restores neutral brightness, fitted zoom and centred positioning              |

When zoomed in, the horizontal and vertical scroll bars can be used to pan around the image. The preview also supports right-click-and-drag to pan around the image.

The coordinates of saved fish markers are anchored to the original image, so zooming, panning and resizing the window do not change their recorded positions.

## Identify an Animal

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-identification-details.png" alt="Species Identification Details dialog" width="100%">

1. Click the position of the animal you want to record
2. This shows the _Species Identification Details_ dialog
3. You can select a species that is already in the catalogue from the drop-down
4. Alternatively, to create a new species, enter the common name and scientific name and select an optional category
5. Click _OK_ to save the identification or _Cancel_ to abandon the changes

A numbered marker appears at the clicked position, and the identification appears in the _Current Image_ table. The same species can be used for several fish in one image or across multiple images so, for example, two Moorish idols may be markers _1_ and _2_, both referring to _Zanclus cornutus_.

## Mark an Animal as Unknown

You do not need to know the species before recording where an animal appears in an image:

1. Click the animal in the image preview, just as you would for an ordinary identification
2. In the _Species Identification Details_ dialog, click the _Unknown_ button
3. An unknown marker is created at the clicked location, displayed it as an un-numbered red question mark
4. The image is automatically flagged for further examination

## Resolve or Remove an Unknown Marker

Click the red question-mark marker to reopen the _Species Identification Details_ dialog. You can then:

- Identify the animal by choosing or entering a species and clicking _OK_ - this removes the unknown marker and creates an ordinary numbered identification marker at that location
- Delete the marker by clicking on the _Delete_ button to remove the unknown marker without creating an identification

As long as an image contains at least one unknown marker, it remains flagged for _Further Examination_. Once all its unknown markers have been identified or deleted, the flag can again be toggled manually.

## Review, Change or Delete an Identification

To review an existing identification, click its numbered marker. This shows the _Species Identification Details_ window to allow the associated species to be reviewed and, if necessary, changed or deleted.

Deleting an identification does not delete its species from the shared catalogue or alter other remaining annotations.

## Saved Observations and Session Restoration

When an identification is saved, _ReefTag_ writes the observation to its database. Reopening the image displays its previously saved numbered identification markers, unknown markers and _Current Image_ identification details.

_ReefTag_ also remembers your last folder and successfully loaded image, where the files remain available. Brightness and zoom settings for the last image are restored after that image loads successfully.

The application does _not_ store copies of the images in the database. Moving, renaming or deleting the image files can affect your ability to view them again.

## Species and Category Management

### Search for Species Identifications in the Current Folder

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-filter.png" alt="All Species tab showing an active species filter and the matching image list" width="100%">

The _All Species_ tab can be sued to filter the file list to show only images in which a particular species has already been identified:

1. Select _All Species_ in the lower-right panel
2. Click the filter icon associated with the species of interest
3. The icon changes colour to indicate that the filter is active
4. The upper-right file list now shows only images with recorded identifications for the selected species
5. Click on a filename in the list to preview that image and review the identifications
6. Click the filter icon in the _All Species_ table again to remove the filter and return to the unfiltered file list

### Edit a Species

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/species-editor.png" alt="Species Editor, showing common and scientific names and category selection" width="100%">

1. Select the _All Species_ tab in the lower-right panel
2. Double-click the species you want to edit
3. In the _Species Editor_, update its details
4. Choose _OK_ to save, or _Cancel_ to close without saving

The editor checks that the change does not create a duplicate species and the category dropdown includes a blank option, so an existing category assignment can be removed.

### Manage Categories

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/category-management.png" alt="Species Categories window, showing category names and associated species counts" width="100%">

#### Adding New Categories

1. Choose _Tools → Manage Categories_ to open the _Species Categories_ management window
2. Select _Add Category_ to create a new category
3. A popup is displayed prompting for the category name
4. Enter a name and click _OK_ to add the category
5. Click _Cancel_ to close without saving

Category names must not be blank or duplicate another category.

#### Editing an Existing Category

1. Choose _Tools → Manage Categories_ to open the _Species Categories_ management window
2. Double-click a category in the table to edit it
3. A popup is displayed, pre-populated with the category name
4. Update the name as required and click _OK_ to save the changes
5. Click _Cancel_ to close without saving

Category names must not be blank or duplicate another category.

Renaming a category updates the shared category entry, so species associated with that category automatically inherit the updated category name.

#### Deleting an Existing Category

1. Choose _Tools → Manage Categories_ to open the _Species Categories_ management window
2. Click on the trash icon associated with the category to be deleted
3. A popup is displayed prompting for confirmation
4. Click _Yes_ to delete the category and _No_ to close without deleting it

Deletion is available only when the species count for a category is zero.

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

_ReefTag_ is a small Python desktop application for examining underwater images and recording the marine wildlife visible in them. It combines an image viewer, point annotations and a reusable species catalogue in a single interface.

Identified species can also be transferred to _Nature Recorder_ as dated wildlife sightings for subsequent analysis and reporting.

The application grew out of an October 2026 visit to the Maldives and the subsequent work with GoPro footage. _ReefFrame_ was developed to prepare and enhance that footage; _FishTrack_ explores the detection and tracking of fish in video. ReefTag addresses a different, simpler question:

> Which species are visible in a still image, and where are they?

It is deliberately human-operated and does not automatically detect or identify fish. You make the identification; the application records the species and location for future reference. If you cannot identify a fish immediately, you can mark its location as unknown and return to it later.

## What can ReefTag do?

- Open a local folder of PNG or JPEG images and browse the images
- Inspect details using preview-only brightness adjustment, zoom and panning
- Click individual fish to add numbered markers for identified fish, or red question-mark markers for fish not yet identified
- Assign existing species or add new common and scientific names, with an optional species category
- Maintain categories and edit the names and category assigned to catalogue species
- Review, edit and delete identifications, and convert unknown markers into identified fish when a species is established
- Switch between identifications in the current image and the shared species catalogue
- Filter the image list by a species in the catalogue to find and browse images containing that species
- Set a default footage date for each folder, reuse it for new image records and override it for individual images
- See which images have already been tagged, and flag images that need further examination
- Automatically flag images containing unknown fish for further examination until their unknown markers have been resolved or removed
- Save observations to a local SQLite database and resume work between sessions
- Recover image references and their associated folder-default dates after a folder moves
- Transfer species categories, identified species and sightings for a selected date to an existing _Nature Recorder_ database, avoiding duplicate sightings

## A Typical Workflow

1. Choose a folder containing images and, if prompted, set its default footage date. _ReefTag_ remembers the date for that folder
2. Select an image, check its _Footage Date_ and adjust its preview if needed. Existing image records retain their recorded dates; new images initially use the folder default
3. Click an animal, then select or enter its species and, optionally, a category. If you cannot identify it, choose _Unknown_ to mark its position for later investigation
4. Repeat for other individuals in the image, including any that remain unidentified
5. Return to unknown markers when you have more information and either identify or delete them
6. Use the filter icon beside a species in the _All Species_ table to show only images containing an identification of that species; browse the matching images and click the icon again to clear the filter
7. Use _Tools → Manage Categories_ to maintain the category list, or double-click an entry in _All Species_ to edit its names or category
8. Continue through the folder. Saved annotations, including unknown markers, appear when an image is revisited
9. When ready, run the separate [[Nature Recorder Transfer|Nature-Recorder-Transfer]] command to record the identified species as sightings for a chosen date and location in _Nature Recorder_

Markers identify individual observations, not just species — two Moorish idols in the same image can have two numbered markers referencing the same species record. Unknown fish are shown with unnumbered red question marks and automatically keep the image flagged for **Further Examination**.

Species filtering remains active as you select different images, but is cleared when _ReefTag_ is restarted.

To revise the default date for the current folder, choose _Tools → Set Default Date_. To change just one image’s date, select that image and edit _Footage Date_. See [[User Guide|User-Guide]] for details.

### Transferring Sightings to Nature Recorder

The optional transfer command takes identified species from images dated on a specified day and records them in _Nature Recorder_ under a chosen existing location.

It creates missing categories and species where appropriate, checks species-name consistency and skips sightings already recorded for the same species, location and date. Identifications belonging to species without a category are reported but not transferred.

The transfer creates one sighting per species, location and day, not one sighting per image marker. Individual counts and marker positions are not transferred. See [[Nature Recorder Transfer|Nature-Recorder-Transfer]] for prerequisites, commands and transfer behaviour.

## Wiki Contents

- **[[Installation and Development Environment|Installation-and-Development-Environment]]** — obtain the project, create a virtual environment, configure SQLite and run the application
- **[[User Guide|User-Guide]]** — illustrated guide to the complete image-identification workflow
- **[[Folder Mapping and Image Path Recovery|Folder-Mapping-and-Image-Path-Recovery]]** — reconnect observations to moved folders, or postpone recovery safely
- **[[Nature Recorder Transfer|Nature-Recorder-Transfer]]** — transfer identified species and sightings to Nature Recorder from the command line
- **[[Database Schema|Database-Schema]]** — entities, relationships, image identity and migration management

For defects and suggestions, use the repository's [GitHub Issues](https://github.com/davewalker5/ReefTag/issues) page.

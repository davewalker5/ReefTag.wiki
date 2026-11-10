<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

_ReefTag_ is a small Python desktop application for examining underwater images and recording the marine wildlife visible in them. It combines an image viewer, point-and-click annotations and a reusable species catalogue.

Identified species can also be transferred to _Nature Recorder_ as dated wildlife sightings for subsequent analysis and reporting.

The application is part of a series of small software projects inspired by a requirement to process underwater video footage:

- _ReefFrame_ enhances and stabilises underwater footage
- _FishTrack_ explores the detection and tracking of marina animals within video sequences
- _ReefTag_ provides a simple, interactive workspace for examining still images, identifying individual animals and building a catalogue of the species encountered

It is intended to be a small, practical cataloguing tool, supporting the process of examining representative frames from video footage, making manual identifications and maintaining an organised record of what has been observed.

## What can _ReefTag_ do?

| Feature                        | Description                                                                                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Browse Photographs             | Browse PNG and JPEG images in the currently selected folder, adjust brightness, zoom and pan using scrollbars or drag controls without changing the originals |
| Point-and-Click Annotations    | Mark individual animals at their image positions using a point-and-click interface                                                                            |
| Flag Unknown Animals           | Mark unidentified individuals and flag images for further examination                                                                                         |
| Species Catalogue              | Maintain a species catalogue, holding the common and scientific names for each species and organising species into categories                                 |
| Species Filter                 | Filter images in the currently selected folder by an identified species to view or revise saved annotations                                                   |
| Species Search                 | Search for identified species across the database and browse matching images                                                                                  |
| Geographical Locations         | Maintain a catalogue of observation locations with names, regions, countries and optional latitude and longitude                                              |
| Folder Management              | Manage folder paths, footage dates and associated geographical locations, check image availability and remap folders that have been moved                     |
| Import and Export Observations | Import/export species identifications in CSV format                                                                                                           |
| Nature Recorder Tranfer        | Transfer sightings from the _ReefTag_ database to _Nature Recorder_                                                                                           |

## A Typical Workflow

1. Select a folder containing underwater photographs and set its footage date
2. Choose an image and examine it, adjusting brightness or zoom as necessary
3. Click on an animal and select an existing species or enter its common and scientific names, optionally assigning a category
4. If you cannot identify the animal yet, mark it as unknown and return to it later
5. Repeat for other animals, then move on to the next photograph

Identified animals are annotated with numbered markers, while those that are unidentified are marked with question marks. The underlying photograph remains unchanged.

## Wiki Contents

- **[[Installation and Development Environment|Installation-and-Development-Environment]]** — obtain the project, create a virtual environment, configure SQLite and run the application
- **[[Identification Workflow|Identification-Workflow]]** — illustrated guide to the complete image-identification workflow
- **[[Folder Management and Image Path Recovery|Folder-Management-and-Image-Path-Recovery]]** — edit folder dates and locations and reconnect moved folders
- **[[Geographical Location Management|Geographical-Location-Management]]** — maintain a directory of observation locations with region, country, latitude and longitude
- **[[Species Search|Species-Search]]** — find species identifications across the database
- **[[Importing and Exporting Data|Importing-and-Exporting-Data]]** — exchange observations and location details using CSV
- **[[Nature Recorder Transfer|Nature-Recorder-Transfer]]** — transfer identified species and sightings to Nature Recorder from the command line
- **[[Database Schema|Database-Schema]]** — entities, relationships and migration management

For defects and suggestions, use the repository's [GitHub Issues](https://github.com/davewalker5/ReefTag/issues) page.

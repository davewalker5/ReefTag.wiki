**Identify, annotate and catalogue fish in underwater photographs.**

<img src="https://github.com/davewalker5/ReefTag/blob/main/diagrams/main-window.png" alt="ReefTag Main Window" width="100%">

_ReefTag_ is a small Python desktop application for examining underwater photographs and recording the fish visible in them. It combines an image viewer, point annotations and a reusable species catalogue in a single interface.

The application grew out of an October 2026 visit to the Maldives and the subsequent work with GoPro footage. _ReefFrame_ was developed to prepare and enhance that footage; _FishTrack_ explores the detection and tracking of fish in video. ReefTag addresses a different, simpler question:

> Which fish are visible in a still image, and where are they?

It is deliberately human-operated and does not automatically detect or identify fish. You make the identification; the application records the species and location for future reference.

## What can ReefTag do?

- Open a local folder of PNG or JPEG photographs and browse the images
- Inspect details using preview-only brightness adjustment, zoom and panning
- Click individual fish to add numbered location markers
- Assign existing species or add new common and scientific names
- Review, edit and delete identifications
- Switch between identifications in the current photograph and the shared species catalogue
- Associate photographs with their original footage date
- See which images have already been tagged
- Save observations to a local SQLite database and resume work between sessions

## A typical workflow

1. Choose a folder containing photographs
2. Select an image and adjust its preview if needed
3. Click a fish, then select or enter its species
4. Repeat for other individuals in the photograph
5. Continue through the folder. Saved annotations appear when an image is revisited

Markers identify individual observations, not just species - two Moorish idols in the same photograph can have two numbered markers referencing the same species record.

## Wiki contents

- **[[Installation and Development Environment|Installation-and-Development-Environment]]** — obtain the project, create a virtual environment, configure SQLite and run the application
- **[[Using ReefTag|Using-ReefTag]]** — illustrated guide to the complete user workflow
- **[[Database Schema|Database-Schema]]** — entities, relationships, image identity and migration management

For defects and suggestions, use the repository's [GitHub Issues](https://github.com/davewalker5/ReefTag/issues) page.

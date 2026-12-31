# 200 - Media Import

## Purpose

Media Import brings photographs and videos from a folder on the user's computer into Media Manager so they can be managed as Media Items.

The user can choose a folder from any accessible location, including a folder on a USB drive. Media Manager copies the media into its managed local `Media` directory, following the filesystem structure described in `TECHNICAL-DETAILS/FILE-SYSTEM-ARCHITECTURE.md`.

Importing media does not upload it to the Remote Server, add it to a Collection, or publish an Event Page. Those are separate activities.

## Selecting a Source Folder

The user starts Media Import and chooses a folder containing photographs and videos. The folder may be on the computer's internal storage, a removable drive such as a USB drive, or another location the application can access.

The selected folder is the source of the import. Media Manager reads media from that location and copies it into the managed local `Media` directory. The imported media is then managed from Media Manager's own storage and does not depend on the source folder remaining connected.

## Copying Media into Media Manager

Media Manager copies the selected media into the `Media` directory using the directory organization described in `TECHNICAL-DETAILS/FILE-SYSTEM-ARCHITECTURE.md`. Imported media becomes available to manage as Media Items.

Importing copies the media; it does not move it out of the selected folder. The user can continue to access the source files after the import.

The `Media` directory also contains JSON metadata, and directories contain `data.json` indexes. The exact metadata and index schemas, and how imported files are represented in them, remain to be established by the filesystem architecture.

## Import Outcome

After an import, the user should be able to tell whether media was brought into Media Manager and access the resulting Media Items from the application's media-management experience.

Import is a local management operation. It does not transfer the copied files to the Remote Server. Media Upload remains a separate operation that the user can perform later.

## Relationship to Collections and Events

Imported Media Items can be organized into Collections. Importing files does not itself create a Collection or associate the Media Items with an Event.

A Media Item may later be referenced by multiple Collections. The Collection workflows are described in the Collection walkthroughs.

## Open Questions

The following details need further envisioning or specification:

- Whether selecting a folder includes media in its subfolders.
- Which photograph and video file formats are recognized as Media.
- How the user reviews or filters discovered files before importing.
- How duplicate files or files with matching names are handled.
- What progress and cancellation behavior is provided for large imports.
- How unreadable, unsupported, or partially copied files are reported and recovered.
- Which metadata is extracted from media and saved with each Media Item.
- How the filesystem's date-based directory organization is chosen for imported Media Items.
- Whether and how Media Items are added to a Collection during or after import.

## Guiding Principle

The user can import media from an accessible folder, including removable storage, by copying it into Media Manager's managed local `Media` directory. The imported files remain available to manage after the source location is disconnected.

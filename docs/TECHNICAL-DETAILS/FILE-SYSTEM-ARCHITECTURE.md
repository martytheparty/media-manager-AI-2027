# Filesystem Architecture

## 1. Purpose

The Media Manager uses a filesystem-based data structure for managing Events, Collections, and Media.

The filesystem is designed to provide a consistent representation of application data both locally and remotely.

The architecture should support:

- Local and remote filesystem synchronization.
- Independent storage of media files.
- Directory indexing through JSON files.
- Application navigation and dynamic route discovery.
- Efficient access to large collections of files.
- Straightforward backup, copying, and restoration.
- Minimal dependence on backend business logic.

## 2. Top-Level Directory Structure

The application maintains three primary directories:

```text
MediaManager/
├── Media/
├── Events/
└── Collections/
```

Each directory represents a separate domain object.

| Directory | JSON metadata | Physical media |
|---|---|---|
| Media | Yes | Yes |
| Events | Yes | No |
| Collections | Yes | No |

## 3. Chronological Directory Organization

All three directories use a YYYY/MM/DD directory hierarchy.

This organization primarily addresses filesystem scalability by preventing excessive numbers of files from accumulating in individual directories.

Example:

```text
Events/
└── 2027/
    └── 01/
        └── 15/
            ├── data.json
            └── event-001.json
```

The same organizational convention applies to Collections and Media.

The date associated with an object's directory establishes its storage location. Changes to an object's descriptive metadata should not require moving the object.

## 4. Directory Index Files

Every directory contains a `data.json` file describing its immediate children.

These files provide a predictable mechanism for discovering the contents of the filesystem without repeatedly enumerating directories.

For example:

`Events/2027/data.json`

```json
{
  "january": {
    "eventCount": 3,
    "events": [5, 7, 12]
  },
  "march": {
    "eventCount": 2,
    "events": [3, 18]
  }
}
```

The exact JSON schema remains to be established.

Directory indexes should provide enough information to support navigation, counting, discovery, and route construction.

Individual object JSON files remain the authoritative source for their respective object metadata.

## 5. Local and Remote Filesystems

The application maintains corresponding local and remote directory structures.

The local filesystem does not necessarily contain physical copies of all remote media.

JSON metadata and directory indexes can be synchronized independently of the actual media files.

This allows the local application to maintain a complete logical representation of the remote system without requiring every media file to be downloaded.

## 6. Synchronization

Local and remote filesystems can be in-sync or out-of-sync.

Synchronization identifies differences between corresponding files and directories and reconciles those differences.

Synchronization should distinguish between:

- JSON metadata.
- Directory indexes.
- Physical media files.

These resource types may have different synchronization rules.

Media uploads and downloads remain independently controllable operations.

## 7. Application Responsibilities

The filesystem architecture is shared by both applications:

- Local Administration
- Remote Media Viewer

Both applications should be able to understand the same directory structure, JSON schemas, directory indexes, and object relationships.

The Local Administration application uses Angular. The Remote Media Viewer uses HTML, CSS, and JavaScript; whether it uses Angular remains undecided. The filesystem data model should not depend on either application's implementation.

### 7.1 Local Administration

The Local Administration application uses the filesystem to:

- Discover Events, Collections, and Media.
- Navigate the directory hierarchy.
- Create and edit object metadata.
- Import media.
- Maintain directory indexes.
- Compare local and remote filesystem states.
- Perform synchronization.
- Manage media uploads and remote deployments.
- Identify missing or inconsistent data.

### 7.2 Remote Media Viewer

The Remote Media Viewer uses the same filesystem representation to:

- Discover published Events.
- Navigate Collections associated with Events.
- Locate and display Media.
- Construct routes dynamically from available data.
- Display media without requiring a separate backend endpoint for every object or navigation operation.

The Remote Media Viewer should respect publication state and should not expose unpublished administrative data.

### 7.3 Shared Architecture

Neither application should require a different representation of Events, Collections, or Media.

The two applications have different responsibilities, but they share the same underlying data model and filesystem conventions.

## 8. Backend Responsibilities

The backend primarily provides filesystem access and protected operations.

Responsibilities include:

- Reading and writing JSON files.
- Creating and deleting directories.
- Managing filesystem integrity.
- Transferring media through SFTP.
- Enforcing access and operation permissions.
- Performing filesystem synchronization operations.

The backend should not need a separate business-specific endpoint for every navigation or discovery operation.

## 9. Portability and Backup

The filesystem structure should be independently portable.

Copying the directory structure and its JSON files should preserve the logical representation of the application.

Physical media files can be copied separately or selectively.

A new installation should be able to reconstruct its understanding of the application from the filesystem data.

## 10. Open Architectural Questions

The following decisions require further investigation:

1. Exact `data.json` schemas at each directory level.
2. Whether indexes contain identifiers, counts, or both.
3. How synchronization detects additions, modifications, and deletions.
4. How synchronization handles conflicting local and remote changes.
5. How missing local media files are represented.
6. How object identifiers map to filesystem paths.
7. How dynamic Remote Media Viewer routes are constructed and refreshed, including deployment at the web root or under a subdirectory.
8. How interrupted synchronization operations are recovered.
9. Whether directory indexes are generated or incrementally maintained.
10. How published resources relate to the filesystem representation.

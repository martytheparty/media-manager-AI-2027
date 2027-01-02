# Top-Level Technologies

## Purpose

This document records the top-level technologies selected for Media Manager and the roles they serve. It establishes the broad technology boundaries without selecting implementation details that have not yet been decided.

## Technology Overview

| Technology | Application area | Role |
|---|---|---|
| ImageMagick | Media preprocessing | Creates PNG thumbnails from image media and participates in video thumbnail processing. |
| FFmpeg | Media preprocessing | Provides video decoding used to obtain the first frame for video thumbnails through ImageMagick's video delegate. |
| HTML, CSS, and JavaScript; Angular under consideration | Remote Media Viewer | Provides the browser-based view for linked and browsable pictures and movies hosted remotely. The framework choice is open. |
| Angular | Local Administration | Provides the local user interface for administrative media management workflows. |
| Angular Material | Local Administration | Provides the Material Design component library and starter theme. |
| Node.js | Local API | Runs the local API that supports the local application and its protected operations. |
| Playwright | End-to-end testing | Runs browser-based end-to-end tests for the Media Manager applications. |

## Technology Responsibilities

### ImageMagick and FFmpeg

Media Preprocessing uses ImageMagick to apply image orientation, resize media, and write PNG thumbnails. Video thumbnails use the video's first frame. ImageMagick relies on an FFmpeg video delegate to decode that frame, so FFmpeg and a suitable ImageMagick build must be available to Media Manager.

See [201 - Media Preprocessing](../ENVISONINGS/201-MEDIA-PREPROSSING.md) for the thumbnail behavior and its open questions.

### Remote Media Viewer

The Remote Media Viewer is a web page built with HTML, CSS, and JavaScript. Angular is also under consideration for the viewer. It provides links and presents pictures and movies from the remote media location.

If Angular is selected, its application can be built as static browser assets. A distribution may install the viewer at the web root or under a subdirectory. The build and asset URLs must work at the selected mount path. Path-based client-side routes also require the remote web server to return the application entry page for deep links. These are distinct deployment concerns: supporting a subdirectory does not by itself establish deep-link fallback support. The distribution approach must account for both.

The specific JavaScript libraries, browser support targets, deployment structure, and interaction details have not been selected here.

### Local Administration

The Local Administration interface uses Angular 22.3 with Angular Material 22.3. It provides the local user interface for administration workflows, including media and event management. The initial Angular workspace is named `media-manager-admin`, uses CSS component styles, and has routing enabled. Angular Material is configured with the Azure/Blue starter theme. Angular 22.3 supports Node.js `^22.22.3`, `^24.15.0`, or `^26.0.0`, according to the [Angular compatibility table](https://angular.dev/reference/versions).

The dependency versions and exact package ranges are recorded in [`admin-ui/package.json`](../../admin-ui/package.json) and [`admin-ui/package-lock.json`](../../admin-ui/package-lock.json). Additional UI libraries and the eventual visual theme remain open.

### Local API

The Local API runs on Node.js and supports operations performed by the local application. Existing project documentation assigns backend responsibilities such as filesystem access, protected operations, and SFTP transfer to this backend.

The API framework, Node.js version, interface protocol, and packaging approach remain to be defined.

### End-to-End Testing

Playwright is maintained as a standalone NPM project in [`e2e/`](../../e2e/README.md). Its initial configuration targets Chromium, Firefox, and WebKit. Application startup commands and specific test workflows will be added when they are established.

## Initial Application and Test Directories

The repository starts with three application directories and one E2E testing directory:

| Directory | Application | Purpose |
|---|---|---|
| [`public/`](../../public/README.md) | Remote Media Viewer | Holds the web application intended for remote publication. Its framework choice remains open. |
| [`admin-ui/`](../../admin-ui/README.md) | Local Administration | Holds the local Angular administration application. |
| [`api/`](../../api/README.md) | Local API | Holds the Node.js API used by the local application. |
| [`e2e/`](../../e2e/README.md) | End-to-end testing | Holds the standalone Playwright project. |

These directories establish application and test boundaries. They do not settle build tooling, package management outside the E2E project, deployment details, or shared-code organization.

## Relationship to Other Documentation

- [Media Preprocessing](../ENVISONINGS/201-MEDIA-PREPROSSING.md) defines the thumbnail requirements for ImageMagick and FFmpeg.
- [Filesystem Architecture](FILE-SYSTEM-ARCHITECTURE.md) describes the shared filesystem model and responsibilities of the applications and backend.
- [Credential Storage](CREDENTIAL-STORAGE.md) defines credential encryption behavior relevant to protected local API operations.

The [Filesystem Architecture](FILE-SYSTEM-ARCHITECTURE.md) describes Angular for Local Administration and leaves the Remote Media Viewer framework open, consistent with this document.

## Open Technical Decisions

The following choices are not established by this document:

- Supported operating systems and packaging/distribution method for ImageMagick, FFmpeg, Node.js, and the local applications.
- Required versions and update policy for each technology.
- ImageMagick build configuration and supported media formats.
- JavaScript libraries and browser support for the Remote Media Viewer.
- How each distribution configures the viewer's mount path, including root and subdirectory installations.
- Whether the remote host can serve the Remote Media Viewer entry page for deep links, and which route strategy the viewer should use.
- Local Administration build configuration beyond the generated Angular CLI setup, additional UI libraries, and the final visual theme.
- Node.js API framework, API protocol, authentication/authorization boundaries, and runtime lifecycle.
- How the Remote Media Viewer is deployed and how it accesses published media.

These decisions should be documented when requirements or implementation planning establish them.

## Guiding Principle

Use each technology for its documented application role. Record version, packaging, framework, and deployment decisions separately when they become defined; do not infer them from the technology names alone.

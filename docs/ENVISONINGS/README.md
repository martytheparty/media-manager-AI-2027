# Envisioning Walkthroughs

## Purpose

This directory contains walkthroughs describing the intended user experience of Media Manager AI 2027.

Each walkthrough describes an envisioned interaction with the application, written as though the application already exists.

The objective is to explore how the application should look, behave, and respond to user actions before defining detailed requirements or making architectural decisions.

These documents are intended to help establish a clear picture of the finished application.

## Approach

Walkthroughs should be written in descriptive, conversational language.

They should focus on the experience rather than the technical implementation.

A walkthrough may describe:

- What the user sees.
- What the user is trying to accomplish.
- What actions the user takes.
- How the application responds.
- What information is presented.
- What happens when something succeeds or fails.
- What happens next in the user's workflow.

Do not constrain an envisioned experience prematurely based on implementation details or current technical limitations.

Questions, uncertainties, and alternative ideas should be captured as part of the envisioning process.

## Organization

Walkthroughs use a three-digit numeric identifier followed by a descriptive name.

Related walkthroughs are grouped into numeric ranges.

Example:

| Range | Area |
|---|---|
| 000–099 | Setup |
| 100–199 | Login and authentication |
| 200–299 | Media import |
| 300–399 | Event and Collection management |
| 400–499 | Event publishing |
| 500–599 | Media uploads |
| 600–699 | Public media viewing |

Numbers identify and organize walkthroughs. They do not represent development priority or implementation order.

## Walkthrough Documents

### Current Walkthroughs

| Document | Description |
|---|---|
| `000-SETUP-REMOTE-SERVER.md` | Configure and test the remote SFTP server |
| `100-LOGIN.md` | Validate the remote connection at session start and view synchronization status |
| `200-MEDIA-IMPORT.md` | Copy media from a user-selected folder into Media Manager's local Media directory |
| `201-MEDIA-PREPROSSING.md` | Create a 400-pixel-wide PNG thumbnail for each Media Item while preserving its aspect ratio |
| `300-CREATE-FIRST-EVENT.md` | Create the first Event |
| `301-MANAGING-EVENTS.md` | View and manage Events, including Event Page publication |
| `302-EDIT-EVENT.md` | Edit an Event and manage its Collection associations |
| `310-LIST-COLLECTIONS.md` | View and access Collections |
| `311-EDIT-COLLECTION.md` | Edit a Collection and manage its Media Items |

### Planned Walkthroughs

The following walkthroughs are planned but do not yet have files in this directory:

| Proposed Document | Description |
|---|---|
| `101-LOGIN-SET-KEY.md` | Establishing an application key |

The list will be expanded as additional walkthroughs are created.

## Relationship to Other Documentation

Envisioning walkthroughs help establish the intended application experience.

They are not formal requirements, technical specifications, or architectural designs.

Information discovered during envisioning may eventually be used to create:

- Functional requirements.
- Detailed specifications.
- Architectural documentation.
- Development issues.
- Testing and acceptance criteria.

These documents should remain consistent with the overall project vision.

## Guiding Principle

**Describe the application we want to build, not the application we currently know how to build.**

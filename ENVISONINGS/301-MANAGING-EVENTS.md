# 101-MANAGING-EVENTS

## Purpose

The Events page allows the user to view and manage the Events created in Media Manager.

An Event represents an occasion or subject around which media is organized. Each Event can contain multiple Collections, and those Collections contain references to Media Items.

The Events page provides an overview of the user's Events and allows them to create, select, edit, copy, delete, and publish Events.

## Opening the Events Page

The user navigates to the Events page by selecting **Events** from the application header or toolbar.

The application displays the Events that have been created.

If no Events exist, the page displays an empty state explaining that no Events have been created and provides an option to create the first Event.

## Displaying Events

Events are displayed in a grid.

Each Event should provide enough information for the user to identify it and understand its current publication status.

An Event should display:

- Event Title
- Event URL
- Publication Status

The user can select an Event to open and manage it.

## Publication Status

Each Event has a publication status indicating how much of its media is currently available to the public.

There are three possible statuses:

### Unpublished

None of the Event's media has been published.

The Event is available for management within Media Manager but is not yet available to the public.

### Partially Published

Some of the Event's media has been published, but some has not.

This can happen when the user publishes only selected Collections or Media Items, or when additional media is added after an earlier publication.

### Published

All of the Event's media intended for publication has been published.

The Event and its published media are available through the public-facing application.

The publication status should be visible on the Events page without requiring the user to open the Event.

## Selecting an Event

The user can select an Event from the grid.

Selecting an Event opens that Event for management.

The user can then work with its Collections and Media Items.

## Editing an Event

The user can edit an existing Event.

The editable properties include:

- Event Title
- Event URL

The Event Title is the human-readable name displayed within Media Manager and on the public-facing Event page.

The Event URL identifies the Event's public web address.

The user can change either value and save the changes.

## Copying an Event

The user can create a copy of an existing Event.

Copying an Event creates a new Event with its own identity.

The new Event does not inherit the original Event Title or Event URL. The user must provide a new title and URL.

The new Event includes copies of the original Event's Collections and their associations with Media Items.

The underlying Media Items are referenced rather than physically duplicated.

This allows the user to create a new Event using media that is already managed by Media Manager.

The original Event remains unchanged.

## Deleting an Event

The user can delete an Event.

An Event cannot be deleted while it contains Collections.

The user must first remove or otherwise manage its Collections before deleting the Event.

Deleting an Event does not automatically delete the underlying Media Items.

Media Items may be referenced by other Collections or Events and must be managed separately.

## Publishing an Event

The Events page provides a way for the user to initiate publication of an Event.

The user can select the publishing action associated with an Event.

The application then allows the user to publish the Event's media so it becomes available through the public-facing application.

Publishing may include media that has not previously been published, as well as changes or additions made since the previous publication.

The application should make the current publication status visible so the user can determine whether an Event needs to be published or updated.

The publication process itself is described in a separate envisioning document.

## General Expectations

The Events page should provide a useful overview of the user's Events without requiring the user to open each one.

The user should be able to identify:

- Which Events exist.
- Which Event they want to manage.
- Which Events have not been published.
- Which Events have been partially published.
- Which Events have been fully published.
- Which Events may need to be published or updated.

The Events page is the central place for managing the Events themselves and initiating publication.


# 301 - MANAGING EVENTS

## Purpose

The Events page allows the user to view and manage the Events created in Media Manager.

An Event represents an occasion or subject around which media is organized. Each Event can contain multiple Collections, and those Collections contain references to Media Items.

The Events page provides an overview of the user's Events and allows them to create, select, edit, copy, delete, and publish Event Pages.

## Opening the Events Page

The user navigates to the Events page by selecting **Events** from the application header or toolbar.

The application displays the Events that have been created.

If no Events exist, the page displays an empty state explaining that no Events have been created and provides an option to create the first Event.

## Displaying Events

Events are displayed in a grid.

Each Event should provide enough information for the user to identify it and understand whether its public-facing Event Page has been published.

An Event should display:

- Event Title
- Event URL
- Event Page Publication Status

The user can select an Event to open and manage it.

## Event Page Publication Status

Each Event has a publication status indicating whether its public-facing Event Page has been published.

There are two possible statuses:

### Unpublished

The Event Page has not been published.

The Event is available for management within Media Manager but its public-facing Event Page is not available to the public.

### Published

The Event Page has been published and is available through the public-facing application.

Changes made to an Event after publication may require the Event Page to be published again before those changes become publicly visible.

Media upload status is independent of Event Page publication status. An Event Page's publication status does not indicate whether its associated Media Items have been uploaded to the Remote Server.

The Events page should make the Event Page publication status visible without requiring the user to open the Event.

## Selecting an Event

The user can select an Event from the grid.

Selecting an Event opens that Event for management.

The user can then work with its Collections and Media Items.

## Editing an Event

The user can edit an existing Event.

The editable properties include:

- Event Title
- Event URL

The Event Title is the human-readable name displayed within Media Manager and on the public-facing Event Page.

The Event URL identifies the Event's public web address.

The user can change either value and save the changes.

## Copying an Event

The user can create a copy of an existing Event.

Copying an Event creates a new Event with its own identity.

The new Event does not inherit the original Event Title or Event URL. The user must provide a new title and URL.

The new Event is associated with the same existing Collections as the original Event. Collections are reused, not copied.

The underlying Media Items are also reused through their existing Collection associations. No Collections or Media Items are physically duplicated.

Changes to a shared Collection are reflected in every associated Event's managed Collection. They become available through an already published Event Page when the Collection is deployed; deploying the Collection does not change the Event Page's publication status.

This allows the user to create a new Event using media that is already managed by Media Manager.

The new Event has its own Event Page publication status. Copying an Event does not automatically publish the new Event Page.

The original Event and its associations remain unchanged.

## Deleting an Event

The user can delete an Event.

An Event cannot be deleted while it has any associated Collections.

The user must first remove all Collection associations from the Event before deleting it.

Removing an Event's association with a Collection does not delete the Collection or its Media Items. Deleting an Event does not automatically delete the underlying Collections or Media Items.

Collections and Media Items may be associated with other Events and must be managed separately.

## Publishing an Event Page

The Events page provides a way for the user to initiate publication of an Event Page.

The user can select the **Publish Event Page** action associated with an Event.

Publishing an Event Page makes its public-facing page available through the public-facing application.

Publishing an Event Page does not upload its associated Media Items to the Remote Server.

Media Items must be uploaded separately. A Media Item only needs to be uploaded once, even when it is referenced by multiple Collections or associated with multiple Events.

Changes made to an Event after publication may require the Event Page to be published again.

The application should make the current Event Page publication status visible so the user can determine whether an Event Page needs to be published or updated.

The Event Page publication process itself is described in a separate envisioning document.

## Media Upload and Event Page Publication

Media Manager treats media upload and Event Page publication as separate operations.

**Upload Media** makes a Media Item available on the Remote Server.

**Publish Event Page** makes the public-facing Event Page available.

Neither operation automatically performs the other.

Uploading media does not publish an Event Page. Publishing an Event Page does not automatically upload its associated media.

This distinction is important because Media Items and Collections can be shared across multiple Events. Uploading a Media Item once makes it available for use wherever it is referenced.

## General Expectations

The Events page should provide a useful overview of the user's Events without requiring the user to open each one.

The user should be able to identify:

- Which Events exist.
- Which Event they want to manage.
- Which Event Pages have not been published.
- Which Event Pages have been published.
- Which Event Pages may need to be published again after changes.

The Events page is the central place for managing Events and initiating Event Page publication.

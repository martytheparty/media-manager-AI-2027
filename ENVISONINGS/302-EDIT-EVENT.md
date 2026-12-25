# 302-EDIT-EVENT

## Purpose

The Edit Event experience allows the user to modify an existing Event and manage the Collections associated with it.

An Event has a human-readable title and a URL used to identify its public-facing address.

The user can update these properties and manage the Event's Collections without unexpectedly changing the underlying Media Items.

## Opening an Event

The user navigates to the Events page and selects an Event from the Events grid.

The application opens the selected Event.

The Event's current information is displayed, including:

- Event Title
- Event URL
- Event Page Publication Status
- Associated Collections

The user can edit the Event's information and manage its Collections.

## Editing Event Information

The user can edit the following properties.

### Event Title

The Event Title is the human-readable name of the Event.

It is displayed within Media Manager and on the public-facing Event page.

The user can change the title to better identify the Event.

Changing the Event Title does not automatically change the Event URL. The user can change the URL separately if desired.

### Event URL

The Event URL identifies the Event's public web address.

The application displays the current URL and allows the user to modify it.

The user can change the URL independently of the Event Title.

If the user changes an Event URL, the previous URL is no longer associated with the Event. The application does not preserve the previous URL or redirect visitors to the new one.

If the user enters a URL that is already being used by another Event, the application warns the user that the URL already exists.

## Managing Collections

The Event page allows the user to manage the Collections associated with the Event.

The user can:

- Create a new Collection for the Event by selecting the Create Collection link. The application takes the user to the Collection creation experience.
- Link an existing Collection to the Event.
- Remove an existing Collection association from the Event.

Creating a new Collection allows the user to establish a new grouping of Media Items for the Event.

Linking an existing Collection allows the user to associate a Collection that already exists in Media Manager with the Event.

The user should be able to see which Collections are currently associated with the Event.

An Event cannot be deleted while it has any associated Collections. The user must remove all of its Collection associations before deleting the Event. Removing an association does not delete the Collection or its Media Items; the Collection remains available to other Events that reference it.

Collection management does not require duplicating the underlying Media Items. Collections maintain their associations with Media Items independently of the Event.

## Saving Changes

After making changes, the user can save the Event.

The application saves the updated Event information and confirms that the changes were saved.

The updated title and URL are reflected wherever the Event information is displayed.

Changes to the Event's title or URL do not automatically publish the Event or its media.

Publication is a separate user action.

## Unsaved Changes

If the user makes changes and attempts to leave the Event without saving, the application warns that there are unsaved changes.

The user can choose to remain on the page and save the changes or leave without saving.

Changes that have not been saved must not be applied to the Event.

## Publication Status

The Event Page Publication Status remains visible while the user is managing the Event. It indicates whether the Event Page itself is available to the public; it does not indicate whether associated Media Items have been uploaded to the Remote Server.

The possible statuses are:

- **Unpublished:** The Event Page has not been published and is not available to the public.
- **Published:** The Event Page has been published and is available to the public.

Changes made to an Event after publication may require the Event Page to be published again before those changes become publicly visible. Media upload status is independent of Event Page Publication Status.

Editing the Event does not itself change the publication status.

Publication is a separate action.

## Collections and Media

Editing the Event's properties does not modify the underlying Media Items.

The user can associate Collections with the Event without physically duplicating the media contained in those Collections.

The Event remains associated with its Collections until the user changes those associations.

## Guiding Principle

Editing an Event should be straightforward. The user should be able to manage its identity and Collection associations without unexpectedly changing its media or publishing anything.

# 311 - EDIT COLLECTION

## Purpose

The Collection editing experience allows the user to view and manage an existing Collection.

A Collection is an independent grouping of Media Items. It can exist without being associated with an Event and can be associated with multiple Events.

This walkthrough describes how the user views and edits a Collection.

## Opening a Collection

The user navigates to the Collections page and selects a Collection from the list.

The application opens the selected Collection for viewing and management.

The Collection displays its identifying information and the Media Items it contains.

## Displaying Collection Information

The Collection displays the following information:

- Collection Name
- Description
- List of Media Items

The Collection Name identifies the Collection within Media Manager.

The Description provides additional information about the Collection and its contents.

The Media Items list displays the media belonging to the Collection.

## Editing Collection Information

The user can edit the Collection's information.

The editable properties include:

- Collection Name
- Description

The user can change either value and save the changes.

Changing the Collection Name does not affect the Media Items belonging to the Collection or any Events associated with it.

Changing the Description does not affect the Collection's relationships with Media Items or Events.

## Managing Media Items

The Collection contains a list of Media Items.

The user can view the Media Items belonging to the Collection.

The Media Items are references to existing media managed by Media Manager. A Collection does not contain separate physical copies of those files.

A Media Item may belong to multiple Collections.

Adding or removing a Media Item from a Collection changes that Collection's contents without duplicating or deleting the underlying media. Because Events reference the Collection itself, this membership change is reflected in every Event associated with that Collection.

The specific workflow for importing and managing Media Items may be described in separate envisioning walkthroughs.

## Collection and Event Associations

A Collection can be associated with multiple Events.

An Event can be associated with multiple Collections.

These associations are managed through the Event management experience rather than through the Collection's basic editing properties.

Events reference Collections and do not own or define the Media Items inside them. Editing a Collection does not automatically change its Event associations, but changes to the Collection's name, description, or Media Item membership are changes to the shared Collection and apply wherever that Collection is associated.

## Saving Changes

The user can save changes made to the Collection.

The application should make it clear when there are unsaved changes.

If the user attempts to leave the Collection with unsaved changes, the application should provide an appropriate warning.

Changes to the Collection's name, description, or Media Item membership should be saved to the shared Collection. Every associated Event references the modified Collection; unrelated Collections and Event-to-Collection associations remain unchanged.

Saving changes updates the managed Collection but does not change its deployed public contents. The user can deploy the Collection to make its saved state available through every associated Event Page that has been published. Deploying a Collection does not publish any associated Event Page.

## General Expectations

The Collection editing experience should allow the user to:

- Identify the Collection.
- View and edit its name.
- View and edit its description.
- View the Media Items belonging to it.
- Manage the Collection's Media Item membership.
- Save changes to the shared Collection with a clear understanding that every associated Event references the modified Collection.
- Deploy the saved Collection when its changes should become available through associated published Event Pages.

A Collection remains independent of any particular Event, even when it is associated with one or more Events.

## Future Considerations

The following details may be explored in subsequent envisioning work:

- Searching and filtering Media Items within a Collection.
- Changing the order in which Media Items appear.
- Selecting multiple Media Items for addition or removal.
- Viewing Media Item details without leaving the Collection.
- Identifying Media Items that have not yet been uploaded to the Remote Server.

These items should not unnecessarily complicate the initial Collection editing experience.

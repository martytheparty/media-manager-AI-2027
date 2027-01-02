# 100 - Login

## Purpose

This walkthrough describes the normal login experience and the checks required before a user can work in Media Manager.

Media Manager is not intended to be a secure application against someone who can access the computer on which the administrator runs it. There is no remote, web-based, or online administration interface. The primary access boundary is access to that computer. Custom-key encryption may provide an additional measure of security when the user chooses to enable it.

## Starting a Session

At the beginning of each session, the user opens Media Manager and starts login. The application checks the saved SFTP connection to the remote location before allowing access to normal functionality.

If custom-key encryption was enabled when the connection was set up, the user must provide the custom encryption key during the session so the application can use the saved credentials, test the SFTP connection, and continue. Media Manager does not store or recover the key. If custom-key encryption was not enabled, the application can use default encryption and test the saved connection without asking for a key. See [`CREDENTIAL-STORAGE.md`](../TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md) for credential encryption behavior.

Entering a key does not by itself establish that the connection works. Media Manager tests the connection using the saved connection configuration and reports the result.

## Connection Test Succeeds

When the connection test succeeds, Media Manager reports the connection result and the synchronization status for that remote location. The user can then continue into the application.

The status should tell the user whether the local application and remote location are in sync, whether the remote location appears to be new, or whether they are out of sync. The rules for determining these states remain to be defined.

When the configured connection reaches a location with no existing Media Manager files, the application treats it as a new remote site. This supports creating a new site. The application may be used with multiple sites, although managing multiple sites is not an optimized workflow.

## Connection Test Fails

If the connection test fails, Media Manager explains that the connection could not be validated and does not allow the user to enter normal application functionality.

The user can review or replace the connection configuration and test it again. The user can also choose whether to configure an optional key. The application reports whether the connection test succeeds before allowing the user to continue.

## Key and Local Access

Custom-key encryption is optional and provides an additional measure of security for the saved credential information. Media Manager does not store or recover the custom key. If the user forgets it, the saved credentials cannot be used; the user must configure the remote server credentials again with a new key or with default encryption. If custom-key encryption is not enabled, the user can test the connection without entering a key.

The key does not change the basic security expectation for the application: access to the administrator's computer is the main access boundary. Media Manager has no remote administration surface.

## Synchronization Status

After a successful connection check, the user sees the current synchronization status for the connected remote location. The intended status categories are:

- **In sync:** the local application and remote location are synchronized.
- **New remote site:** the remote location has no existing Media Manager files and is treated as a newly created site.
- **Out of sync:** the local application and remote location differ in a way that requires attention.

The status is informational in this walkthrough. What actions are available for an out-of-sync location, and how synchronization is performed or repaired, need further definition.

## Open Questions

- How does the user initially enable or change custom-key encryption during connection setup? `101-LOGIN-SET-KEY.md` is planned to describe the key setup experience.
- What remote files or metadata identify a site as a Media Manager site, and how can the application distinguish a genuinely new location from a damaged or incomplete site?
- What evidence determines that local and remote data are in sync or out of sync?
- What does the user do when the status is out of sync, including whether login is blocked or offers a recovery workflow?
- How does the user switch among multiple remote sites, given that multiple-site management is not optimized?

## Guiding Principle

Every session begins by validating the configured remote connection. A configured key must be entered before that check; without a key, the user can test the connection directly. Successful validation reports the remote site's synchronization status before the user continues.

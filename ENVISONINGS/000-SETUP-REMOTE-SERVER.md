# 000 - Setup Remote Server

## Purpose

Media Manager requires access to a remote server to publish media for public viewing. Without a working remote server connection, the application cannot fulfill its primary purpose.

This walkthrough describes how a user establishes and tests the remote server connection.

The remote server is assumed to have already been obtained and configured by the user through their hosting provider. Media Manager does not provide hosting, provision servers, or create remote directories.

The configured server connection is essential to the application. This is not simply a first-launch setup step. The user must be able to access and test the connection whenever necessary.

## General Behavior

When a user attempts to access functionality that requires the remote server and no server connection has been configured, Media Manager guides the user through setting one up.

The user provides the connection information, saves the configuration, and explicitly tests the connection.

Media Manager does not assume that entering connection information means the server is accessible. The connection must be tested successfully before the application considers the setup complete.

The connection uses SFTP with normal username/password authentication.

## Accessing Remote Server Setup

If no remote server has been configured, Media Manager explains that a remote server connection is required.

The user is directed to the remote server setup screen.

The application should make it clear why the connection is needed: Media Manager uses the remote server to publish media so that it can be viewed and shared publicly.

The user should be able to return to this setup screen later to review or update the connection configuration.

## Remote Server Configuration

The setup screen collects the information required to connect to the user's existing SFTP server.

### Connection Information

The user provides:

- **Server address:** The hostname or address of the remote server.
- **Port:** The SFTP server port.
- **Username:** The username supplied by the hosting provider.
- **Password:** The password associated with the SFTP account.
- **Remote directory:** The existing directory on the remote server where Media Manager will place published media.

The authentication method is normal username/password authentication.

SFTP is the only protocol supported by this configuration. The user is not asked to select between FTP, FTPS, and SFTP.

### Remote Directory

The remote directory must already exist on the server.

Media Manager must not attempt to create the directory.

The user is responsible for supplying a directory that exists and that the configured SFTP account can access.

If the directory does not exist, or the account does not have the necessary access, the connection test must report the problem.

Media Manager should not silently substitute another directory or upload files somewhere other than the configured location.

## Saving the Configuration

The user can save the connection information.

Saving the configuration does not establish that the server is accessible. It only stores the information that Media Manager will use when connecting.

The user must explicitly run the connection test.

Sensitive connection information, particularly the password, must be stored securely. The password should not be displayed as ordinary readable text when the user revisits the configuration screen.

## Testing the Connection

The user initiates the test through an explicit **Test Connection** action.

The test verifies more than whether the server accepts a connection. It must establish that Media Manager can actually upload a file to the configured remote directory.

The test performs the following operations:

1. Connect to the configured server using SFTP.
2. Authenticate using the configured username and password.
3. Access the configured remote directory.
4. Upload a small temporary test file to that directory.
5. Verify that the test file exists in the expected remote location.
6. Remove the temporary test file.
7. Report the test results to the user.

The test file must be temporary and must not be left behind as ordinary published media.

If the upload succeeds but the verification or cleanup fails, the result must identify that failure rather than reporting an entirely successful test.

The test must not create the configured remote directory.

## Successful Connection Test

When all test operations succeed, Media Manager reports that the remote server connection is working.

The user should be able to see that:

- The server connection succeeded.
- Authentication succeeded.
- The configured remote directory was accessible.
- A test file was uploaded successfully.
- The test file was verified in the expected location.
- The temporary test file was removed.

The application can then treat the remote server configuration as successfully tested.

The user can continue to the application functionality that depends on the remote server.

## Failed Connection Test

If any part of the test fails, Media Manager reports the failure.

The message should identify the operation that failed and provide useful information about the problem.

Examples include:

- The server could not be reached.
- Authentication failed.
- The configured remote directory could not be accessed.
- The remote directory does not exist.
- The account does not have permission to upload files.
- The test file could not be verified.
- The temporary test file could not be removed.

Where possible, the application should distinguish between connection, authentication, directory-access, upload, verification, and cleanup failures.

The user should be able to review the configuration and run the test again.

A failed test must not be reported as a successful connection.

## Testing an Existing Configuration

The user must be able to test the remote server connection on demand, even after the initial setup has been completed.

For example, the user may want to verify the connection after changing hosting-provider settings or when an upload problem occurs.

The application should provide an explicit way to run the same connection test against the currently saved configuration.

A successful test confirms that the configured server is accessible and that Media Manager can upload to the configured remote directory at the time of the test.

A successful test does not guarantee that the server will remain available indefinitely.

## Changes to an Existing Configuration

The user may eventually need to change the server address, credentials, or remote directory.

The application should allow the user to return to the configuration screen.

A more complete workflow for correcting an existing configuration that has stopped working will be described in a separate envisioning walkthrough. This document establishes the initial setup and testing behavior without defining that recovery experience.

## User Experience Considerations

- The remote server is essential to Media Manager. The application should not treat its configuration as an optional convenience.
- The user should understand why the server connection is required.
- The user explicitly initiates connection tests.
- The application should not create remote directories.
- The application should test actual upload capability, not merely successful authentication.
- Error messages should identify the operation that failed.
- The user should be able to revisit the configuration and test the connection again.
- Hosting-provider setup and administration remain outside the scope of Media Manager.

## Future Considerations

The following items may be useful enhancements but are not requirements for the initial implementation:

- Displaying how many days have passed since the last successful connection test.
- Providing additional guidance when an existing configuration stops working.
- Remembering and verifying the SFTP server's host key.

These items should not delay the initial implementation of remote server setup and testing.

## Completion Criteria

This walkthrough is considered implemented when:

1. A user without a configured remote server is guided through the setup process when attempting to use functionality that requires the server.
2. The user can enter and save the SFTP connection information.
3. The user can explicitly test the saved configuration.
4. The test verifies SFTP connectivity and username/password authentication.
5. The test confirms access to the configured, existing remote directory.
6. The test uploads a temporary file and verifies that it exists in the expected remote location.
7. The test removes the temporary file when possible and reports cleanup failures.
8. The application clearly reports successful and unsuccessful test results.
9. The user can return to the configuration and run the test again.
10. Media Manager never attempts to create the configured remote directory.


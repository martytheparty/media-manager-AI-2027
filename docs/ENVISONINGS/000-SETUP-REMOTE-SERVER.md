# 000 - Setup Remote Server

## Purpose

Media Manager requires access to a remote server to upload Media Items for public access. Uploading media makes the files available on the remote server; publishing an Event Page is a separate operation. Without a working remote server connection, the application cannot upload Media Items.

This walkthrough describes how a user establishes and tests the remote server connection.

The remote server is assumed to have already been obtained and configured by the user through their hosting provider. Media Manager does not provide hosting, provision servers, or create remote directories.

The configured server connection is essential to the application. This is not simply a first-launch setup step. The user must be able to access and test the connection whenever necessary.

## General Behavior

The remote server must be configured and successfully tested before the user can use Media Manager. Until setup is complete, the only available application activity is configuring and testing the remote server; all other application functionality is blocked.

The user provides the connection information, saves the configuration, and explicitly tests the connection.

Media Manager does not assume that entering connection information means the server is accessible. The connection must be tested successfully before the application considers the setup complete.

The connection uses SFTP with normal username/password authentication. The user may optionally enable custom-key encryption and provide a custom encryption key when setting up the connection. The key is not stored by Media Manager and cannot be recovered. Credential encryption behavior is described in [`CREDENTIAL-STORAGE.md`](../TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md).

## Accessing Remote Server Setup

If no remote server has been configured and successfully tested, Media Manager explains that setup is required before the user can use the application.

The user is directed to the remote server setup screen.

The application should make it clear why the connection is needed: Media Manager uses the remote server to upload Media Items so they can be accessed by public Event Pages. Uploading Media Items does not publish an Event Page.

The user should be able to return to this setup screen later to review or update the connection configuration.

## Remote Server Configuration

The setup screen collects the information required to connect to the user's existing SFTP server.

### Connection Information

The user provides:

- **Server address:** The hostname or address of the remote server.
- **Port:** The SFTP server port.
- **Username:** The username supplied by the hosting provider.
- **Password:** The password associated with the SFTP account.
- **Remote directory:** The existing directory on the remote server where Media Manager will place uploaded Media Items.
- **Custom encryption key (optional):** The user may provide a key to enable custom-key encryption for saved credential information. The key is not stored by Media Manager.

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

If the user enables custom-key encryption, Media Manager uses the supplied key to encrypt and decrypt the saved credential payload and does not store the key. The user must provide the key during a session before Media Manager can use that payload. If the user forgets the key, Media Manager cannot recover it or use the saved credentials; the user must configure the remote server credentials again, with a new key or with default encryption. See [`CREDENTIAL-STORAGE.md`](../TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md) for the encryption behavior.

## Testing the Connection

The user initiates the test through an explicit **Test Connection** action.

The test verifies more than whether the server accepts a connection. It must establish that Media Manager can actually upload a file to the configured remote directory.

The test performs the following operations:

1. Connect to the configured server using SFTP.
2. Authenticate using the configured username and password.
3. Access the configured remote directory.
4. Upload a small JSON test record named `sftp-connection-test.json` to that directory.
5. Verify that the test record exists in the expected remote location.
6. Report the test results to the user.

The test record is intentionally retained on the remote server. It is not an uploaded Media Item and must not be treated as part of the user's media collections.

If a test record from a previous successful test already exists, a subsequent successful test overwrites it with the new test record.

The test must not create the configured remote directory.

## Successful Connection Test

When all test operations succeed, Media Manager reports that the remote server connection is working.

The user should be able to see that:

- The server connection succeeded.
- Authentication succeeded.
- The configured remote directory was accessible.
- The test record was uploaded successfully.
- The test record was verified in the expected location.
- The test record remains on the remote server.

The application can then treat the remote server configuration as successfully tested.

The user can continue to use Media Manager.

## Failed Connection Test

If any part of the test fails, Media Manager reports the failure.

The message should identify the operation that failed and provide useful information about the problem.

Examples include:

- The server could not be reached.
- Authentication failed.
- The configured remote directory could not be accessed.
- The remote directory does not exist.
- The account does not have permission to upload files.
- The test record could not be uploaded.
- The test record could not be verified.

Where possible, the application should distinguish between connection, authentication, directory-access, upload, and verification failures.

A failed test must not be reported as a successful connection.

If a test fails before a new test record is successfully uploaded, an existing test record must not be removed. The application should report the failure without treating the presence of an older record as proof that the current test succeeded.

The user should be able to review the configuration and run the test again. If custom-key encryption is enabled, the user must provide the key during the session for the application to use the saved credentials. If the key has been forgotten, the user must configure the remote server credentials again because Media Manager cannot recover the key.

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
- The test record is retained on the remote server and overwritten by a subsequent successful test.
- The test record is not an uploaded Media Item.
- Error messages should identify the operation that failed.
- The user should be able to revisit the configuration and test the connection again.
- Custom-key encryption is optional. When enabled, its key is not stored or recoverable by Media Manager.
- Forgetting the custom encryption key requires the user to configure the remote server credentials again.
- Hosting-provider setup and administration remain outside the scope of Media Manager.

## Future Considerations

The following items may be useful enhancements but are not requirements for the initial implementation:

- Displaying how many days have passed since the last successful connection test.
- Providing additional guidance when an existing configuration stops working.
- Remembering and verifying the SFTP server's host key.

These items should not delay the initial implementation of remote server setup and testing.

## Completion Criteria

This walkthrough is considered implemented when:

1. A user without a configured and successfully tested remote server is guided through setup and cannot use normal application functionality until setup is complete.
2. The user can enter and save the SFTP connection information.
3. The user can explicitly test the saved configuration.
4. The test verifies SFTP connectivity and username/password authentication.
5. The test confirms access to the configured, existing remote directory.
6. The test uploads `sftp-connection-test.json` and verifies that it exists in the expected remote location.
7. The test record remains on the remote server after a successful test.
8. A subsequent successful test overwrites the existing test record rather than creating another record or removing it.
9. The application clearly reports successful and unsuccessful test results.
10. The user can return to the configuration and run the test again.
11. Media Manager never attempts to create the configured remote directory.
12. The user can set up the connection with default encryption or with optional custom-key encryption.
13. When custom-key encryption is enabled, Media Manager uses the supplied key to encrypt and decrypt the saved credential payload without storing or recovering the key.
14. If the user forgets a configured key, the user must set up the connection again.

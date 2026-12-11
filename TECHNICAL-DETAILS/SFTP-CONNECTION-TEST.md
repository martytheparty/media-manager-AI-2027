# SFTP Connection Test

## Purpose

Define the technical behavior required to test an SFTP server configuration.

The connection test verifies that the application can connect to the configured SFTP server, authenticate, access the configured remote directory, upload a JSON test record, and confirm that the file exists in the expected location.

The test is performed only when explicitly requested by the user.

## Prerequisites

Before testing:

- An SFTP server address must be configured.
- A port must be configured.
- A username and password must be available.
- A remote directory must be configured.
- Credentials must be successfully decrypted using the active encryption mode described in `CREDENTIAL-STORAGE.md`.

If custom encryption-key mode is enabled, the user must have supplied the required key during the current application session.

If credentials cannot be decrypted, the connection test must not proceed.

## Connection and Authentication

The application must:

1. Establish an SFTP connection to the configured server and port.
2. Authenticate using the configured username and password.
3. Use normal username/password authentication.

A failure to establish the connection or authenticate must be reported as a failed test.

## Remote Directory Verification

After successfully connecting and authenticating, the application must verify that the configured remote directory exists and is accessible.

The application must not create the remote directory.

If the directory does not exist or cannot be accessed, the test must fail and report the problem.

## Test Record

The application must generate a small JSON document to serve as a persistent connection-test record.

The document must contain:

- `name`: A recognizable name identifying the document as an SFTP connection test.
- `createdAt`: The date and time the test document was generated.

Example:

```json
{
    "name": "SFTP Connection Test",
    "createdAt": "2026-12-10T20:38:00Z"
}
```

The timestamp must use ISO 8601 format and represent UTC time.

The remote filename must be predictable and consistent:

`sftp-connection-test.json`

Each successful test upload replaces the previous test record. This ensures that the remote directory contains a single record representing the latest successful upload rather than accumulating test files.

## Upload Test

After creating the JSON document, the application must upload it to the configured remote directory.

The upload must use the configured SFTP connection.

The application must use the expected remote filename and location when uploading and verifying the record.

If an upload fails, the application must report the failure. It must not report a successful test.

An existing test record should remain untouched if the new test fails before the upload replaces it.

## Upload Verification

After uploading, the application must verify that the test record exists in the expected remote directory.

The test must not be considered successful merely because the upload operation returned without an error.

The existence of the uploaded file must be explicitly checked.

If the file cannot be found, the upload test must fail.

## Retaining the Test Record

The uploaded JSON document must remain on the remote server.

The application must not delete it after verification.

The record provides a useful diagnostic reference when investigating SFTP connectivity or configuration problems.

The timestamp inside the document identifies when the latest successful test record was generated.

A failed test must not be treated as evidence that the previous successful record is invalid. If a new upload fails before replacing the existing record, the previous record should remain available.

## Disconnection

The application must close the SFTP connection after the test completes, whether the test succeeds or fails.

Connection cleanup must be handled even when an intermediate operation fails.

## Error Handling and Results

The application must identify the operation that failed and provide a useful result.

Possible failure points include:

- Unable to establish an SFTP connection.
- Authentication failure.
- Remote directory does not exist.
- Remote directory is inaccessible.
- Unable to create the JSON test record.
- Upload failure.
- Uploaded file could not be verified.
- Unable to close the SFTP connection.

Sensitive information must not be included in error messages or diagnostic output. This includes passwords, encryption keys, and decrypted credential contents.

The test result should distinguish between:

- Connection failure.
- Authentication failure.
- Directory access failure.
- Record creation failure.
- Upload failure.
- Verification failure.
- Complete success.

## Relationship to Other Documentation

- `000-SETUP-REMOTE-SERVER.md` describes the user experience for configuring and testing the remote server.
- `CREDENTIAL-STORAGE.md` defines how SFTP credentials are encrypted, stored, and retrieved.
- This document defines the technical operations performed during an SFTP connection test.

## Future Considerations

A future enhancement may track how long it has been since the server was last successfully checked.

That information may help the application communicate the freshness of the connection status. It is not part of the current connection-test requirements.

## Completion Criteria

The SFTP connection test is successful only when the application has:

1. Established an SFTP connection.
2. Authenticated successfully.
3. Verified access to the configured remote directory.
4. Created the JSON connection-test record.
5. Uploaded the record to the expected remote location.
6. Confirmed that the uploaded record exists.
7. Closed the SFTP connection.

The uploaded record must remain on the remote server.

All failures must be reported accurately, without claiming success when any required operation has failed.
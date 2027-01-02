# Credential Storage

## Purpose

This document describes how Media Manager stores sensitive configuration information, including remote server credentials.

The application stores credential information as a single encrypted JSON payload. The entire JSON object is serialized and encrypted rather than encrypting individual properties separately.

The design supports two encryption modes:

- Default encryption key.
- User-provided encryption key.

The user-provided key is required only when the application is configured to use custom-key mode.

## Core Design

Media Manager receives a JSON object from the user interface containing the configuration values.

The application does not remove individual properties before encryption. The entire object is serialized, encrypted, and stored as one encrypted string.

The process is:

1. Receive the JSON object from the UI.
2. Serialize the entire object using `JSON.stringify()`.
3. Encrypt the resulting string using the active encryption key.
4. Save the encrypted result.

When the application needs to retrieve the configuration:

1. Read the encrypted string.
2. Obtain the appropriate encryption key.
3. Decrypt the string.
4. Parse the resulting JSON using `JSON.parse()`.
5. Return the original configuration object.

The JSON object should be treated as a complete payload. Properties should not be selectively removed or modified simply because they contain sensitive information.

## Encryption Modes

Media Manager determines which encryption mode to use by checking for the existence of a file named:

`key.enc`

The contents of this file are irrelevant. Its existence alone determines the encryption mode.

### Default Encryption Mode

When `key.enc` does not exist:

- Media Manager uses its built-in default encryption key.
- The user does not need to provide an encryption key.
- The application can decrypt the stored credential payload without additional user interaction.

The default key is managed internally by the application.

### Custom Encryption Mode

When `key.enc` exists:

- Media Manager requires the user to provide the custom encryption key.
- The contents of `key.enc` are not read or interpreted.
- The supplied key is used to encrypt and decrypt the JSON payload.
- The application cannot perform SFTP operations until the user has supplied the key successfully.

The existence of `key.enc` is the only indicator that custom-key mode is enabled.

The application must not silently fall back to the default key when custom-key mode is enabled.

## Key Management During a Session

When custom-key mode is enabled, the user must provide the encryption key before performing any SFTP-related operations.

Once provided, Media Manager retains the key in memory for the remainder of the application session.

The user should not have to enter the key again for each individual SFTP operation.

The key is not persisted separately by the application. The application uses the in-memory value while the session remains active.

When the application session ends, the in-memory key is no longer available. The user must provide it again during the next session.

## JSON Payload

The JSON payload contains the configuration values supplied by the user interface.

The entire object is serialized and encrypted as received.

For example, a configuration object might look conceptually like this:

```json
{
    "host": "sftp.example.com",
    "port": 22,
    "username": "media-user",
    "password": "example-password",
    "remoteDirectory": "/public/media",
    "key": "example-key-value"
}
```

This example is illustrative. The actual payload structure may contain additional properties.

The `key` property is retained as part of the JSON payload.

It is not necessary to remove this property before serialization or encryption.

**Important distinction:** The encryption key used to encrypt or decrypt the payload is obtained independently of the encrypted payload. The application must have access to the appropriate key before attempting to decrypt the JSON.

The `key` property inside the JSON is simply part of the data being encrypted. It is not used to retrieve the encryption key needed to decrypt that same payload.

## Reading and Writing Credentials

All credential storage should use the same serialization and encryption process.

The application should not have separate encryption implementations for different configuration properties.

### Writing Credentials

When the user saves configuration information:

1. The UI provides the complete JSON object.
2. The application determines the active encryption mode.
3. The application obtains the appropriate encryption key.
4. The application serializes the entire JSON object.
5. The application encrypts the serialized string.
6. The application saves the encrypted result.

### Reading Credentials

When the application needs the saved configuration:

1. The application checks whether `key.enc` exists.
2. If it exists, the application requires the custom key to have been supplied during the current session.
3. If it does not exist, the application uses the default key.
4. The application reads the encrypted payload.
5. The application decrypts the payload.
6. The application parses the resulting JSON.
7. The original configuration object is made available to the application.

If decryption or JSON parsing fails, the application must report the failure. It must not silently substitute default configuration values or overwrite the existing encrypted payload.

## Security Requirements

- The credential payload must be encrypted before being written to disk.
- The complete JSON object must be encrypted as one payload.
- The application must not store the plaintext password in an ordinary configuration file.
- The custom encryption key must remain in memory for the active session and must not be written to a separate persistent key file.
- The application must not silently fall back to the default key when custom-key mode is enabled.
- Credentials and encryption keys must not appear in application logs, diagnostic output, or error messages.
- Decrypted credentials should only be exposed to application code that needs them.
- Existing encrypted credentials must not be overwritten when a decryption attempt fails.

### Default Key Security

The default encryption key is included with the application.

This provides basic protection against someone casually opening the credential file and reading its contents. However, because the key is available within the application, someone who can inspect the application may be able to recover it.

Custom-key mode provides a stronger protection boundary because the user must supply the key separately.

The application should not represent default-key encryption as equivalent to encryption protected by a user-supplied secret.

## Error Handling

The application must distinguish between the following conditions:

- Custom key required but not yet supplied.
- User supplied an incorrect key.
- Encrypted payload could not be decrypted.
- Decrypted content is not valid JSON.
- Credential file does not exist.
- Credential file could not be read.
- Encrypted payload could not be saved.

An incorrect key must not result in the application silently replacing the existing credentials.

The user should receive an understandable error message without exposing the password, encryption key, or decrypted payload.

## Technical Decisions Still to Be Defined

This document establishes the credential-storage behavior and overall encryption model. The following implementation details remain open for a separate technical decision:

- Encryption algorithm and mode.
- Key derivation method for user-provided keys.
- Initialization vector or nonce generation and storage.
- Authentication and integrity verification.
- Exact file location and naming for the encrypted credential payload.
- Atomic file-writing behavior and recovery from interrupted writes.
- Password and key input handling in the user interface.
- How custom-key mode is initially enabled or disabled.

These decisions should be documented before implementation rather than left to individual implementation choices.

## Guiding Principle

Treat the complete credential configuration as one encrypted data object.

Keep the encryption and decryption process consistent, avoid unnecessary manipulation of individual JSON properties, and never require information from the encrypted payload to obtain the key needed to decrypt it.

### Lost or Forgotten Encryption Key

If the user loses or forgets their custom encryption key, Media Manager cannot recover the encrypted credentials.

There is no password reset, recovery key, or automatic fallback to the default encryption key.

The user must provide the original encryption key to decrypt the existing credential payload.

If the original key cannot be recovered, the existing credentials are permanently inaccessible. The user will need to configure the remote server credentials again and save a new encrypted payload using a new key.

Media Manager must clearly communicate this limitation when the user enables custom-key mode.

**The user is responsible for retaining their custom encryption key.**
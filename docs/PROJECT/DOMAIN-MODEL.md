# Domain Model

## Purpose

This document defines the vocabulary, concepts, and relationships used throughout the Media Manager project.

Its purpose is to establish a shared understanding of the application domain for both human developers and AI coding assistants.

Consistent terminology is important. The same concept should have the same meaning throughout project documentation, specifications, source code, user interfaces, and tests.

This document describes the conceptual domain of the application. It does not define database schemas, programming interfaces, or implementation details.

## Guiding Principles

- Use established domain terms consistently throughout the project.
- Give each term a clear and unambiguous definition.
- Define relationships between concepts, not just individual concepts.
- Distinguish concepts that may appear similar but have different responsibilities.
- Do not invent definitions or relationships when they have not been established.
- Identify unresolved questions rather than silently making assumptions.
- Update this document as the understanding of the application evolves.

The domain model should describe the application domain, not be dictated by the current implementation.

## 1. Vocabulary

This section defines terms used throughout the project.

Definitions should describe what a concept means within Media Manager, rather than simply providing a generic dictionary definition.

The project distinguishes local management from operations that make content available outside Media Manager. Manage is the general term for working with Media, Collections, and Events within the application. The three distinct external operations are Media Upload, Collection Deploy, and Event Publish. The word Publish is reserved exclusively for Events. Use Share when referring generally to making something available to the public.

### Media and Organization

| Term | Definition |
|---|---|
| Media | A photograph or video managed by the application. |
| Media Item | One individual photograph or video. |
| Collection | A named grouping of Media Items. |
| Event | An occasion associated with one or more Collections. |
| Manage | The general activity of working with Media, Collections, and Events within Media Manager, including creating, viewing, editing, organizing, and maintaining them. Manage does not imply Media Upload, Collection Deploy, or Event Publish. |
| Import | The process of bringing locally available media into Media Manager so that it can be managed by the application. |
| Media Upload | The process of transferring Media Items to the Remote Server. |
| Collection Deploy | The process of making a saved Collection's current contents available through its associated published Event Pages. |
| Event Page | The page associated with an Event that can be made available to the public. |
| Event Publish | The process of making an Event Page available to the public. The term Publish is reserved exclusively for Events. |
| Share | Making something available to the public. Sharing describes public availability; it does not identify a particular transfer or deployment operation. |
| Gallery | A public-facing presentation of media associated with an Event. |

### SFTP and Remote Server

| Term | Definition |
|---|---|
| Remote Server | The server used by the application to store uploaded media and make deployed media available to public Event Pages. |
| SFTP | Secure File Transfer Protocol. The protocol used by Media Manager to communicate with the Remote Server and transfer files. |
| SFTP Connection | An authenticated connection between Media Manager and the Remote Server using SFTP. |
| SFTP Connection Test | A user-requested operation that verifies the application's ability to connect to the Remote Server, authenticate, access the configured Remote Directory, upload a test record, and verify that the record exists. |
| Port | The network port used to establish the SFTP connection to the Remote Server. |
| User Name | The account name supplied to the Remote Server for authentication. |
| Remote Directory | An existing directory on the Remote Server where Media Manager places uploaded files. The application does not create this directory. |
| Credentials | The authentication information required to access the Remote Server. The current authentication method uses a User Name and Password. |
| Password | The secret associated with the User Name and used to authenticate with the Remote Server. |

### Credential Data and Encryption

| Term | Definition |
|---|---|
| Credential Data Object | The complete JSON object containing the saved Remote Server connection information and related properties. |
| Credential Data | The information contained within the Credential Data Object. |
| Encrypted Credential Data | The serialized and encrypted representation of the Credential Data Object that is stored by the application. |
| SFTP Credentials | The User Name and Password used to authenticate with the Remote Server. |
| Encryption Key | The secret value used by the application to encrypt and decrypt the Credential Data Object. It is separate from the Credential Data Object itself. |
| Key | An ambiguous term that must be qualified by context. It may refer to an Encryption Key or to the `key` property inside the Credential Data Object. These are not interchangeable. |
| Encrypted | Describes data that has been transformed using an encryption process and cannot be recovered without the appropriate decryption key. In this project, the term primarily refers to Encrypted Credential Data. |

### Management, Sharing, and Availability

Manage describes work performed within Media Manager on Media, Collections, and Events. It is distinct from operations that transfer or make content available outside the application.

Media Upload, Collection Deploy, and Event Publish are separate operations.

Uploading Media Items transfers the files to the Remote Server. Deploying a Collection makes its saved contents available through associated Event Pages that have been published. Publishing an Event makes its Event Page available to the public.

Share is the general term for making something available to the public. It describes public availability, not a fourth technical operation. Use Media Upload, Collection Deploy, or Event Publish when referring to the specific operation that makes the relevant content available.

Manage, Share, Media Upload, Collection Deploy, and Event Publish have distinct meanings and should not be treated as interchangeable.

## 2. Concepts and Relationships

This section describes how the concepts in the vocabulary relate to one another.

The relationships defined here should help developers understand the responsibilities and boundaries of each concept.

### Media and Organization

- A Collection contains references to Media Items.
- A Media Item may belong to multiple Collections.
- An Event may be associated with multiple Collections.
- A Collection may be associated with multiple Events.
- Collections exist independently of Events.
- Creating a Collection does not automatically associate it with an Event.
- Associating a Collection with an Event does not create another Collection or duplicate its Media Items.
- Events reference Collections rather than owning separate copies of their contents.
- An Event cannot be deleted while it has any associated Collections. Its Collection associations must be removed before the Event can be deleted.

The relationship between Events and Collections is many-to-many.

### Management, Media Upload, Collection Deploy, and Event Publish

- Media, Collections, and Events are managed within Media Manager.
- Managing an item does not by itself perform Media Upload, Collection Deploy, or Event Publish.
- Media Items can be imported without being uploaded.
- Media Items can be uploaded independently of Event Publish.
- A Media Item needs to be uploaded only once, regardless of how many Collections or Events reference it.
- Uploaded Media Items can be referenced by multiple Collections and Events.
- Publishing an Event does not automatically upload its Media Items.
- Uploading Media Items does not automatically publish an Event.
- An Event can be published independently of whether all associated Media Items have been uploaded.
- Deploying a Collection does not publish an Event, and publishing an Event does not deploy its associated Collections.
- Changes to a Collection's saved contents become available for public sharing through associated published Event Pages when that Collection is deployed.

### SFTP and Remote Server

- Media Manager communicates with the Remote Server using SFTP.
- An SFTP Connection requires a server address, Port, User Name, Password, and Remote Directory configuration.
- The SFTP Connection Test verifies that the configured connection and Remote Directory can be used.
- The Remote Directory must already exist on the Remote Server.
- The application must not create the Remote Directory.

### Credential Data and Encryption

- The Credential Data Object contains the information needed to establish an SFTP Connection.
- The Credential Data Object is serialized as JSON before encryption.
- The entire serialized Credential Data Object is encrypted and stored as a single value.
- The Encryption Key is required to decrypt the stored Credential Data Object.
- The Encryption Key is not obtained from the encrypted Credential Data Object.
- The `key` property inside the Credential Data Object is ordinary data. It is not the Encryption Key used to decrypt the object.
- The application supports a built-in default Encryption Key and an optional user-supplied Encryption Key.
- When custom-key mode is active, the user-supplied Encryption Key must be available before the Credential Data Object can be decrypted.
- Successful decryption and JSON parsing reconstruct the original Credential Data Object, including its `key` property.

## 3. Rules and Distinctions

This section documents important distinctions and domain rules that should remain consistent throughout the application.

### Manage, Import, and Media Upload

Manage describes working with Media, Collections, and Events within Media Manager. Import brings locally available media into Media Manager so that it can be managed. Media Upload transfers Media Items to the Remote Server.

Managing or importing media does not imply that the media has been uploaded.

A successful import does not imply that the media has been uploaded.

### Media Upload and Event Publish

Media Upload and Event Publish are separate operations.

Media Upload transfers Media Items to the Remote Server. Event Publish makes an Event's Event Page available to the public.

Neither operation automatically performs the other.

Media Items can be uploaded independently and referenced by multiple Collections and Events. Events can be published independently of the upload status of all associated media.

### Collection Deploy

Collection Deploy applies to a Collection. It makes the Collection's saved state available through every associated Event Page that has been published. Saving a Collection edit alone does not change the deployed public contents. Deploying a Collection does not publish an associated Event.

### Collections and Events

A Collection and an Event are different concepts.

A Collection groups Media Items. An Event describes an occasion associated with one or more Collections.

Collections exist independently of Events and can be associated with multiple Events.

An Event can reference multiple Collections, and a Collection can be referenced by multiple Events.

Associating a Collection with an Event does not duplicate the Collection or its Media Items.

An Event cannot be deleted while any Collections are associated with it. The associations must be removed before deletion. Removing an Event's association with a Collection does not delete the Collection or its Media Items.

### Management and Remote Server

Media, Collections, and Events are managed within Media Manager. The Remote Server is the destination for uploaded media and supports making deployed media available through public Event Pages; it is not the primary workspace for managing these domain objects.

The primary purpose of Media Manager is to make sharing large collections of photographs and videos practical. Remote storage is a supporting capability, not the application's central purpose.

### Credentials and Connection Configuration

SFTP Credentials and connection configuration are related but distinct.

SFTP Credentials provide the authentication information needed to access the Remote Server. Connection configuration identifies where and how to connect, including the server address, Port, and Remote Directory.

The User Name and Password are currently the authentication credentials. The other connection settings are not secrets merely because they are stored alongside the credentials.

### Credential Data Object and Encryption Key

The Credential Data Object and the Encryption Key are separate concepts.

The Credential Data Object is the complete JSON object containing the saved connection information and related properties.

The Encryption Key is used by the encryption and decryption process. It must be available independently of the encrypted Credential Data Object.

The `key` property inside the Credential Data Object is simply part of the JSON object. It must remain part of the object when the entire Credential Data Object is serialized and encrypted.

An AI coding assistant must not assume that the JSON `key` property is the Encryption Key or remove it from the object during encryption or decryption.

### Encrypted and Decrypted Credential Data

Encrypted Credential Data is the stored representation of the Credential Data Object.

Decrypted Credential Data is the original JSON object recovered using the appropriate Encryption Key.

The application must not treat encrypted data as usable connection configuration until it has been successfully decrypted and parsed.

A decryption failure must not cause the application to silently fall back to another Encryption Key or overwrite the existing Encrypted Credential Data.

## 4. Ambiguous Terminology

Some terms are commonly used to describe different things. Within this project, use the qualified terminology whenever ambiguity is possible.

| Ambiguous Term | Preferred Term | Meaning |
|---|---|---|
| Manage | Manage Media, Collections, and Events | Work with these items within Media Manager. This does not imply any of the three external operations. |
| Publish | Event Publish | Make an Event's Event Page available to the public. Publish is reserved exclusively for Events. |
| Share | Share | Make something available to the public; use the specific operation name when referring to Media Upload, Collection Deploy, or Event Publish. |
| Upload | Media Upload | Transfer Media Items to the Remote Server. |
| Deploy | Collection Deploy | Make a Collection's saved state available through associated published Event Pages. |
| Key | Encryption Key | The secret used to encrypt and decrypt the Credential Data Object. |
| `key` | Credential Data Object `key` property | An ordinary property in the JSON Credential Data Object. |
| Credentials | SFTP Credentials | The User Name and Password used for Remote Server authentication. |
| Port | SFTP Port | The network port used for the SFTP connection. |
| Directory | Remote Directory | The existing destination directory on the Remote Server. |
| Test | SFTP Connection Test | The complete user-requested connection, authentication, directory access, upload, and verification operation. |
| Encrypted | Encrypted Credential Data | The stored encrypted representation of the Credential Data Object. |

When writing code or documentation, prefer the more specific term when it prevents confusion. Use Manage for work performed within Media Manager. Do not use Manage to imply an external operation, and do not use Publish to mean Upload, Deploy, or generic public availability.

## 5. Unresolved Questions

This section records domain questions that have not yet been answered.

Unresolved questions should remain visible until a decision is made. AI coding assistants must not treat an unanswered question as permission to invent a permanent domain rule.

Initial questions:

- What information should be displayed for each Collection?
- Should Collection names have to be unique?
- How does the user add Media Items to a Collection?
- Can a Gallery present multiple Collections?
- How should an Event Page present Media Items that have not yet been uploaded?
- What happens when a Collection is deleted?
- Should the application support additional SFTP authentication methods beyond User Name and Password?
- Should the application eventually track when the Remote Server was last successfully tested?

These questions are starting points, not a complete list.

## 6. Maintaining the Domain Model

This document should evolve alongside the project's understanding of its domain.

When new concepts or relationships are introduced:

1. Check whether an existing term already describes the concept.
2. Prefer an existing term when its meaning is appropriate.
3. Add a new term when a genuinely different concept is needed.
4. Define its relationships to existing concepts.
5. Record unresolved questions where the domain is not yet understood.
6. Update the document when a definition or relationship changes.

Changes to established domain terminology should be deliberate. Do not silently introduce competing names for the same concept.

When an implementation proposal conflicts with this document, identify the conflict rather than silently changing the meaning of the domain.

## Guiding Principle

**The domain model defines the language and concepts of Media Manager. The implementation should reflect that model, not redefine it.**

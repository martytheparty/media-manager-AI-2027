# 2026-12-20 Project Consistency Audit

## 1. Executive Summary

Several actions from the prior audit have corrected the underlying documentation: the SFTP test record is now consistently retained, Event/Collection cardinality is explicitly many-to-many, and the updated walkthrough filenames and headings match. The credential-storage duplicate also remains removed. Two issues still need attention. The Envisionings index continues to list walkthroughs that are not present and assigns the same numeric range to two different areas. In addition, Event walkthroughs still describe publication status in terms of media publication, while the domain model now distinguishes media upload from Event Page publication. A new ambiguity exists in the Event-copy workflow, which says Collections are copied while the domain model describes Events as referencing shared Collections. The audit covers documentation only; no application implementation is present to verify these workflows against.

## 2. Audit Scope

Reviewed the current root project guidance and README; project vision and domain model; Envisionings README and all current walkthroughs; SFTP connection test and credential storage specifications; coding standards; AI rules; issue review index; audit report instructions; current file list; and previous audit reports in `DEVELOPMENT/AI`.

No application source code, UI implementation, API, persistence layer, configuration, or tests were present in the current file list. Those areas were not audited. No tests were run. Findings therefore describe documentation consistency and do not establish implementation behavior.

## 3. Findings

### CA-001 — SFTP test-record lifecycle is aligned

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** `ENVISONINGS/000-SETUP-REMOTE-SERVER.md`, “Testing the Connection,” now specifies upload and verification of `sftp-connection-test.json`, retention after success, and replacement by a subsequent successful test. `TECHNICAL-DETAILS/SFTP-CONNECTION-TEST.md`, “Test Record” and “Retaining the Test Record,” specifies the same persistent filename and behavior.
- **Resolution verified:** The previous conflict between temporary cleanup and persistent retention is no longer present in these documents.

### CA-002 — Event and Collection cardinality is now consistently defined

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Concepts and Relationships,” states that Events and Collections have a many-to-many relationship and Media Items may belong to multiple Collections. `ENVISONINGS/310-LIST-COLLECTIONS.md` confirms that Collections can be associated with multiple Events, while `ENVISONINGS/301-MANAGING-EVENTS.md` describes Events containing multiple Collections. The earlier conflicting cardinality questions have been removed.
- **Resolution verified:** The reviewed domain model and walkthroughs now agree on the cardinalities. Other Collection questions, such as deletion behavior, remain open and are not treated as contradictions.

### CA-003 — Envisionings index remains stale and contains an overlapping range

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/README.md`, “Walkthrough Documents,” still lists `100-LOGIN` and `101-LOGIN-SET-KEY`, while the current Event and Collection walkthroughs are `300-CREATE-FIRST-EVENT.md`, `301-MANAGING-EVENTS.md`, `302-EDIT-EVENT.md`, and `310-LIST-COLLECTIONS.md`. The organization table assigns range `500–599` to both “Event publishing” and “Media uploads.”
- **Inconsistency:** The index does not enumerate the current walkthroughs, and its range table assigns one range to two distinct areas without explaining whether they intentionally share it.
- **Why it matters:** Readers cannot reliably use the index to locate current walkthroughs or determine where future publication and upload documents belong.
- **Recommended resolution:** Update the walkthrough list and clarify the intended, non-conflicting range allocation, or explicitly document why a shared range is intended.

### CA-004 — Duplicate credential specification remains removed

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** The current file list contains `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md` only; `TECHNCAL-DETAILS/CREDENTIAL-STORAGE.md` is absent. The technical details directory contains the credential and SFTP test documents together.
- **Resolution verified:** There is one credential-storage specification in the current working tree.

### CA-005 — Walkthrough headings and filenames are aligned

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** Current walkthrough filenames and top-level headings match for `300-CREATE-FIRST-EVENT.md`, `301-MANAGING-EVENTS.md`, `302-EDIT-EVENT.md`, and `310-LIST-COLLECTIONS.md`.
- **Resolution verified:** The mismatched identifiers and title forms reported previously have been corrected.

### CA-006 — Operational workflows still conflate media upload with Event Page publication

- **Significance:** Medium
- **Status:** Reclassified
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Publication and Availability” and “Media Upload and Page Publication,” explicitly distinguishes uploading Media Items to the Remote Server from publishing an Event Page. It states that these are separate operations and an Event Page may be published independently of whether all associated media has been uploaded. In contrast, `ENVISONINGS/301-MANAGING-EVENTS.md` defines Event publication status by how much of its media has been published (lines 33–55) and describes publishing the Event’s media (lines 110–122). `ENVISONINGS/302-EDIT-EVENT.md` repeats media-based Published/Partially Published/Unpublished definitions (lines 89–101). `ENVISONINGS/000-SETUP-REMOTE-SERVER.md` continues to describe the server’s purpose as publishing media and placing “published media” in its remote directory.
- **Inconsistency:** The domain model has changed the underlying concepts, but these workflows still use media-publication status and language where the domain model now defines media upload and Event Page publication as distinct. The setup walkthrough also describes the remote server as serving the former concept.
- **Why it matters:** A user or implementer may treat remote media transfer and public Event Page availability as the same operation, or derive Event status from media-upload progress despite the domain model separating them.
- **Recommended resolution:** Revise the operational walkthrough terminology and status definitions to reflect the domain model. If both Event Page publication status and media-upload status are needed, define them separately. Broad project-vision references to publishing/sharing can remain aspirational unless they cause ambiguity in a detailed workflow.

### CA-007 — Event-copy behavior for shared Collections is ambiguous

- **Significance:** Medium
- **Status:** New
- **Evidence:** `ENVISONINGS/301-MANAGING-EVENTS.md`, “Copying an Event,” says that the new Event “includes copies of the original Event’s Collections and their associations with Media Items,” while `PROJECT/DOMAIN-MODEL.md`, “Media and Organization,” says Collections can be associated with multiple Events and that Events reference Collections rather than owning separate copies of their contents. `ENVISONINGS/310-LIST-COLLECTIONS.md` likewise says multiple Events reference the same Collection and contents.
- **Inconsistency:** “Copies of the original Event’s Collections” could mean creating duplicate Collection entities or copying only the Event-to-Collection associations. The domain model permits reuse of the same Collection, but the copy workflow does not say which behavior is intended.
- **Why it matters:** The two interpretations lead to different outcomes when either Event’s Collection associations or Collection contents are later changed.
- **Recommended resolution:** Clarify whether copying an Event links the existing Collections to the new Event or creates new Collections with copied Media Item associations. Keep the chosen behavior consistent with the domain model.

## 4. Significance

No Critical or High findings were identified in this documentation-only audit. CA-003 and CA-006 are Medium because they affect navigation and central workflow semantics. CA-007 is Medium because Event-copy behavior could lead to materially different collection reuse and maintenance outcomes. CA-001, CA-002, CA-004, and CA-005 are retained as resolved audit history.

## 5. Recommendations

- Refresh the Envisionings document list and resolve the overlapping 500–599 range assignment.
- Bring the detailed setup and Event-management walkthroughs into line with the domain model’s distinction between Media Upload and Event Page Publication.
- Clarify the intended Collection behavior when an Event is copied.
- Preserve the confirmed resolutions for the SFTP lifecycle, cardinality rules, duplicate credential document, and walkthrough headings.

These are recommendations for human review, not approved requirements or development tasks.

## 6. Outstanding Issues

- Are the “Event publishing” and “Media uploads” walkthrough ranges intentionally shared, or should they be separate?
- Should Event management display Event Page publication status, media-upload status, or both?
- When copying an Event, should it reuse the same Collections or create new Collections that reference the same Media Items?
- Does the setup walkthrough’s remote-server description need to focus on Media Upload rather than publishing media?

## 7. Comparison with Previous Audits

Compared with the 2026-12-15 audit:

- **Resolved:** CA-001 (SFTP test-record lifecycle), CA-002 (Event/Collection cardinality), CA-004 (duplicate credential document), and CA-005 (walkthrough heading/file-name consistency) were rechecked and are resolved in the current documentation.
- **Unresolved:** CA-003 (Envisionings index) remains. The current index still lists old login walkthroughs and now assigns 500–599 to two areas.
- **Reclassified:** CA-006 remains relevant, but the issue has changed. The domain model now separates Media Upload from Event Page Publication; the Event-management and setup walkthroughs have not been fully aligned to that distinction.
- **New:** CA-007 records ambiguity in Event-copy behavior under the newly explicit shared-Collection model.

## 8. Suggested Action Items

These items are suggestions for human review and approval before work begins.

- **ID:** ACT-001 | **Finding:** CA-003 | **Suggested action:** Update the Envisionings walkthrough list to include current files and clarify whether Event publishing and Media uploads should use distinct numeric ranges. | **Priority:** Medium
- **ID:** ACT-002 | **Finding:** CA-006 | **Suggested action:** Align the setup and Event-management walkthrough terminology and status rules with the separate Media Upload and Event Page Publication concepts in the domain model. | **Priority:** Medium
- **ID:** ACT-003 | **Finding:** CA-007 | **Suggested action:** Decide whether copying an Event reuses existing Collections or creates new Collections, then specify the behavior in the Event walkthrough and domain documentation as needed. | **Priority:** Medium

# 2026-12-21 Project Consistency Audit

## 1. Executive Summary

The latest documentation changes resolve the Event-copy ambiguity and remove the overlapping walkthrough range. The SFTP test-record lifecycle and Event/Collection cardinality remain consistent, and the credential-storage duplicate and heading/file-name issues remain resolved. Two findings remain: the Envisionings index still lists obsolete login walkthroughs and omits current Event/Collection walkthroughs; and the distinction between Media Upload and Event Page Publication has been applied to the managing-events walkthrough but not to the edit-event and remote-server setup walkthroughs. No source code or application implementation was present for comparison.

## 2. Audit Scope

Reviewed the current root project guidance and README; project vision and domain model; Envisionings index and all current walkthroughs; SFTP connection test and credential storage specifications; coding standards; AI rules; issue review index; audit report instructions; current file list; and the December 15 and December 20 audit reports.

No application source code, UI implementation, API, persistence layer, configuration, or tests were present in the current file list. Those areas were not audited. No tests were run. The findings assess documentation consistency only.

## 3. Findings

### CA-001 — SFTP test-record lifecycle is aligned

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** `ENVISONINGS/000-SETUP-REMOTE-SERVER.md`, “Testing the Connection,” specifies upload and verification of `sftp-connection-test.json`, retention after success, and replacement by a subsequent successful test. `TECHNICAL-DETAILS/SFTP-CONNECTION-TEST.md`, “Test Record” and “Retaining the Test Record,” specifies the same behavior.
- **Resolution verified:** The setup and technical documents agree that the record is retained and overwritten by a later successful test.

### CA-002 — Event and Collection cardinality is consistently defined

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Media and Organization,” states the Event/Collection relationship is many-to-many and that Media Items can belong to multiple Collections. `ENVISONINGS/310-LIST-COLLECTIONS.md` and `ENVISONINGS/301-MANAGING-EVENTS.md` describe matching relationships.
- **Resolution verified:** The reviewed model and walkthroughs agree on these cardinalities; the former conflicting cardinality questions are absent.

### CA-003 — Envisionings walkthrough list is still stale

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/README.md`, “Walkthrough Documents,” continues to list `100-LOGIN` and `101-LOGIN-SET-KEY`. The current walkthrough files are `000-SETUP-REMOTE-SERVER.md`, `300-CREATE-FIRST-EVENT.md`, `301-MANAGING-EVENTS.md`, `302-EDIT-EVENT.md`, and `310-LIST-COLLECTIONS.md`. The organization table now assigns distinct ranges to Event publishing (500–599), Media uploads (600–699), and public media viewing (700–799), so the former overlapping-range problem is resolved.
- **Inconsistency:** The table of walkthrough documents does not enumerate the current files and presents old login documents as the available walkthrough list.
- **Why it matters:** Readers cannot use the index to find the current walkthroughs or get an accurate view of documented workflows.
- **Recommended resolution:** Update the walkthrough list to match current files and their intended range assignments. If the login entries are planned future documents, label them as planned rather than listing them as current files.

### CA-004 — Duplicate credential specification remains removed

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** The current technical details directory contains `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md` and `TECHNICAL-DETAILS/SFTP-CONNECTION-TEST.md`; the duplicate credential document under `TECHNCAL-DETAILS` is absent.
- **Resolution verified:** There is one credential-storage specification in the current file set.

### CA-005 — Walkthrough headings match their filenames

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** The top-level headings and identifiers of `300-CREATE-FIRST-EVENT.md`, `301-MANAGING-EVENTS.md`, `302-EDIT-EVENT.md`, and `310-LIST-COLLECTIONS.md` match their current filenames.
- **Resolution verified:** The previously reported identifier and title drift is no longer present.

### CA-006 — Media Upload and Event Page Publication terminology is only partly reconciled

- **Significance:** Medium
- **Status:** Reclassified
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Publication and Availability,” defines Media Upload and Event Page Publication as separate operations. `ENVISONINGS/301-MANAGING-EVENTS.md` now follows that distinction: it defines Event Page Publication Status separately from media upload status and explicitly says page publication does not upload media. However, `ENVISONINGS/302-EDIT-EVENT.md`, “Publication Status,” still defines Event status as none/some/all of the Event’s media being published. `ENVISONINGS/000-SETUP-REMOTE-SERVER.md` still says the remote server is used to “publish media” and that the remote directory is where “published media” is placed.
- **Inconsistency:** The domain model and managing-events walkthrough use distinct concepts, while the edit-event and setup walkthroughs retain the older, ambiguous media-publication language.
- **Why it matters:** The setup walkthrough can imply that uploading media is the same as publishing it. The edit-event walkthrough also presents a media-publication status that conflicts with the domain model and the updated status rules in the managing-events walkthrough.
- **Recommended resolution:** Update the edit-event status description to use Event Page Publication Status, consistent with `301-MANAGING-EVENTS.md`. Clarify the remote-server setup language to describe uploading media to the server and keep Event Page Publication as a separate operation.

### CA-007 — Event-copy Collection behavior is now explicit

- **Significance:** Informational
- **Status:** Resolved
- **Evidence:** `ENVISONINGS/301-MANAGING-EVENTS.md`, “Copying an Event,” now states that the new Event uses the same existing Collections, that Collections and Media Items are not duplicated, and that changes to shared Collections are reflected in every associated Event. It also states that the new Event has its own Event Page publication status and is not automatically published.
- **Resolution verified:** This agrees with `PROJECT/DOMAIN-MODEL.md` and `ENVISONINGS/310-LIST-COLLECTIONS.md`, which state that Collections can be shared across Events and are referenced rather than copied.

## 4. Significance

No Critical or High findings were identified in this documentation-only audit. CA-003 is Medium because the stale index makes the current documentation difficult to discover. CA-006 is Medium because it leaves conflicting descriptions of a central workflow. CA-001, CA-002, CA-004, CA-005, and CA-007 are retained as resolved audit history.

## 5. Recommendations

- Update the Envisionings walkthrough list to reflect current files and distinguish current documents from planned ones.
- Align the edit-event and remote-server setup walkthroughs with the Media Upload and Event Page Publication definitions in the domain model and updated managing-events walkthrough.
- Preserve the verified resolutions for test-record behavior, relationship cardinality, credential-document location, walkthrough headings, and Event-copy behavior.

These are recommendations for human review, not approved requirements or development tasks.

## 6. Outstanding Issues

- Are `100-LOGIN` and `101-LOGIN-SET-KEY` planned future walkthroughs, or should those entries be removed from the current document list?
- Should the remote-server setup walkthrough describe the SFTP server only as the destination for Media Upload, with Event Page Publication handled separately?

## 7. Comparison with Previous Audits

Compared with the 2026-12-20 audit:

- **Resolved:** CA-007 (Event-copy Collection behavior) is now explicit and agrees with the shared-Collection domain model.
- **Unresolved:** CA-003 (Envisionings walkthrough list) remains stale. Its former overlapping numeric range issue is resolved: the range table now assigns Event publishing, Media uploads, and public media viewing separate ranges.
- **Reclassified:** CA-006 is partly addressed. `301-MANAGING-EVENTS.md` now distinguishes page publication from media upload, but `302-EDIT-EVENT.md` and `000-SETUP-REMOTE-SERVER.md` retain conflicting or ambiguous wording.
- **Still resolved:** CA-001, CA-002, CA-004, and CA-005 were rechecked and remain resolved.
- **New:** No new confirmed inconsistency was identified in this audit.

## 8. Suggested Action Items

These items are suggestions for human review and approval before work begins.

- **ID:** ACT-001 | **Finding:** CA-003 | **Suggested action:** Update `ENVISONINGS/README.md` to list current walkthroughs and identify login entries as planned if they are not yet available. | **Priority:** Medium
- **ID:** ACT-002 | **Finding:** CA-006 | **Suggested action:** Align `302-EDIT-EVENT.md` and `000-SETUP-REMOTE-SERVER.md` with the separate Media Upload and Event Page Publication concepts. | **Priority:** Medium

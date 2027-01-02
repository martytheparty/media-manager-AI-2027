# 2026-12-15 Project Consistency Audit

## 1. Executive Summary

The documentation remains in an early planning state. Project vision, development principles, coding standards, and AI operating guidance are broadly aligned around human-directed development and incremental implementation. The current review confirms several previously reported cross-document issues remain: the SFTP test has incompatible artifact lifecycle requirements; Event/Collection relationships and publication status depend on unresolved rules; and the Envisionings index and document headings do not match the walkthroughs present. The duplicate credential specification under the misspelled directory is no longer present in the working tree, resolving that earlier concern. No application source was found, so this audit cannot assess whether any envisioned behavior is implemented.

## 2. Audit Scope

Reviewed the root `AGENTS.md` and `README.md`; `PROJECT/PROJECT_VISION.md` and `PROJECT/DOMAIN-MODEL.md`; all current files under `ENVISONINGS`; `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md` and `TECHNICAL-DETAILS/SFTP-CONNECTION-TEST.md`; `DEVELOPMENT/CODING_STANDARDS.md`; `DEVELOPMENT/AI/AI_RULES.md`; the issue review index; and the updated audit report instructions. Inspected current directory contents and repository status for duplicate files and available audit history.

No application source code, UI implementation, API, persistence layer, configuration, or tests were present in the current file set. Those areas were not audited. The prior dated audit report is not present in the workspace now, so the comparison below uses the findings from the preceding audit in this conversation, not an on-disk report. No tests were run because this was a documentation audit.

## 3. Findings

### CA-001 — Conflicting SFTP test-file lifecycle

- **Significance:** High
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/000-SETUP-REMOTE-SERVER.md`, “Testing the Connection” and completion criteria, requires a temporary test file to be removed. `TECHNICAL-DETAILS/SFTP-CONNECTION-TEST.md`, “Test Record” and “Retaining the Test Record,” requires a persistent `sftp-connection-test.json` record that remains on the server.
- **Inconsistency:** The setup walkthrough requires cleanup, while the technical specification requires retention of the uploaded record.
- **Why it matters:** Both behaviors cannot be satisfied by the same test operation as currently described. This affects repeat tests and what the user should expect in the remote directory.
- **Recommended resolution:** Decide whether the artifact is temporary or a persistent diagnostic record, then align both documents and their success/failure criteria.

### CA-002 — Event and Collection cardinality remains inconsistently defined

- **Significance:** High
- **Status:** Unresolved
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Concepts and Relationships,” asserts that an Event may be associated with one or more Collections and a Media Item may belong to multiple Collections, but “Unresolved Questions” asks whether an Event can contain multiple Collections and whether a Media Item can belong to multiple Collections. `ENVISONINGS/101-MANAGING-EVENTS.md` describes multiple Collections per Event; `ENVISONINGS/110-LIST-COLLECTION.md` still asks whether a Collection can be associated with multiple Events.
- **Inconsistency:** Some cardinalities are presented as established while also listed as unanswered. The rules around reusing a Collection across Events remain open.
- **Why it matters:** These relationships affect data modeling, event editing, collection reuse, and deletion behavior.
- **Recommended resolution:** Decide and document Event-to-Collection and Media Item-to-Collection cardinalities. Until then, clearly mark assertions as provisional and avoid treating them as settled requirements.

### CA-003 — Envisionings index is stale

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/README.md`, “Organization,” assigns 100–199 to Login and authentication; its “Walkthrough Documents” table lists `100-LOGIN` and `101-LOGIN-SET-KEY`. Current files `100-CREATE-FIRST-EVENT.md`, `101-MANAGING-EVENTS.md`, `102-EDIT-EVENT.md`, and `110-LIST-COLLECTION.md` describe Event and Collection workflows, and the table omits them.
- **Inconsistency:** The index and range descriptions do not represent the current walkthrough files.
- **Why it matters:** Readers can be misdirected about existing documentation and where future walkthroughs belong.
- **Recommended resolution:** Confirm the intended numbering scheme and update the index and range descriptions to match the current files.

### CA-004 — Duplicate credential specification under misspelled directory is gone

- **Significance:** Medium
- **Status:** Resolved
- **Evidence:** The previous audit found both `TECHNCAL-DETAILS/CREDENTIAL-STORAGE.md` and `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md`. The current file listing contains only `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md`; repository status shows the misspelled-path file deleted.
- **Resolution verified:** There is one credential-storage document in the current working tree, beside the SFTP test specification. The deletion is still a working-tree change; this report does not imply it has been committed.

### CA-005 — Walkthrough headings do not consistently identify their filenames

- **Significance:** Low
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/102-EDIT-EVENT.md` begins with `# 101-EDITING-AN-EVENT`, so its heading uses a different identifier from its filename. `ENVISONINGS/110-LIST-COLLECTION.md` begins with `# 110-LIST-COLLECTIONS`, differing in singular/plural form from the filename. `ENVISONINGS/101-MANAGING-EVENTS.md` matches its filename.
- **Inconsistency:** The document title and path do not consistently use the same identifier and name.
- **Why it matters:** Inconsistent titles make documents harder to identify and cite, especially when the directory index is already stale.
- **Recommended resolution:** Select a consistent convention for headings and filenames and align the affected document titles and index entries.

### CA-006 — Publication status depends on undefined publication rules

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/101-MANAGING-EVENTS.md` and `ENVISONINGS/102-EDIT-EVENT.md` define Published as all media “intended for publication” being published and describe partial publication in terms of some media being published. They also mention publishing selected Collections or Media Items. `PROJECT/DOMAIN-MODEL.md` leaves open whether publication applies to a whole Collection or individual Media Items.
- **Inconsistency:** Status definitions rely on an undefined set of intended media and unresolved publication granularity.
- **Why it matters:** Different implementations could calculate an Event’s status differently or show misleading status to the user.
- **Recommended resolution:** Define what is publishable and how publication intent is represented, then specify status calculation using the chosen unit.

## 4. Significance

CA-001 and CA-002 are High because they concern behavior and domain rules that could lead to incompatible implementation choices or rework. CA-003 and CA-006 are Medium because they affect discoverability and the meaning of publication status. CA-005 is Low. CA-004 is retained as Resolved for audit history. No Critical finding was identified within the documentation-only scope.

## 5. Recommendations

- Resolve the SFTP artifact lifecycle conflict before implementing the connection test.
- Clarify the Event/Collection and Media Item/Collection relationships before treating the current statements as settled domain rules.
- Confirm publication granularity and define the basis for Event publication status.
- Refresh the Envisionings index and align walkthrough titles with filenames after the numbering convention is confirmed.
- Keep `TECHNICAL-DETAILS/CREDENTIAL-STORAGE.md` as the single credential-storage source of truth, subject to the human developer’s file-management decision.

These are recommendations for review, not approved requirements or development tasks.

## 6. Outstanding Issues

- Should the SFTP connection test leave a persistent JSON record or remove a temporary test file?
- Can a Collection be associated with multiple Events? Can a Media Item belong to multiple Collections?
- Is publication performed for an entire Collection, selected Media Items, or both? How is the set of media intended for publication determined?
- What walkthrough numbering scheme and title convention should the Envisionings index follow?
- How should a saved password be represented in the configuration UI when it must not be displayed as ordinary readable text? Credential storage requires the complete object to be serialized and encrypted, but the UI behavior is not specified.

## 7. Comparison with Previous Audits

The preceding audit identified CA-001 through CA-006. Current verification shows:

- **Unresolved:** CA-001, CA-002, CA-003, CA-005, and CA-006 remain present.
- **Resolved:** CA-004 is resolved in the current working tree because the duplicate document under `TECHNCAL-DETAILS` is absent. Its removal is uncommitted according to repository status.
- **Recurring:** None identified.
- **New:** No additional confirmed cross-document inconsistency was added in this review.

The previous report file itself is not present in the workspace, which limits direct report-to-report comparison. The above comparison uses the previous audit findings preserved in the conversation and verifies the affected project files again.

## 8. Suggested Action Items

These items are suggestions for human review and approval before work begins.

- **ID:** ACT-001 | **Finding:** CA-001 | **Suggested action:** Choose whether the connection-test file is temporary or persistent, then reconcile the setup walkthrough and technical specification. | **Priority:** High | RESPONSE - FIXED (PLEASE RETEST)
- **ID:** ACT-002 | **Finding:** CA-002 | **Suggested action:** Decide and document Event-to-Collection and Media Item-to-Collection cardinalities; mark unresolved relationships provisional until decided. | **Priority:** High | RESPONSE - ADDRESSED (PLEASE RETEST)
- **ID:** ACT-003 | **Finding:** CA-006 | **Suggested action:** Define publication granularity and intended-media rules, then make the Event status definitions calculable. | **Priority:** Medium | RESPONSE - ADDRESSED BY REMOVING THE CONCEPT OF PUBLISHING FROM MEDIA 
- **ID:** ACT-004 | **Finding:** CA-003 | **Suggested action:** Confirm the walkthrough number ranges and update the Envisionings index to list the actual walkthroughs. | **Priority:** Medium | RESPONSE - FIXED (PLEASE RETEST)
- **ID:** ACT-005 | **Finding:** CA-005 | **Suggested action:** Align walkthrough headings with filenames under the chosen naming convention. | **Priority:** Low | RESPONSE - FIXED (PLEASE RETEST)
- **ID:** ACT-006 | **Finding:** CA-004 | **Suggested action:** Confirm the deletion of the duplicate credential file as intentional and keep one canonical credential-storage document. | **Priority:** Low | RESPONSE - CONFIRMED (NO RETEST REQUIRED)

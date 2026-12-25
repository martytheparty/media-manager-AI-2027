# 2026-12-22 Project Consistency Audit

## 1. Executive Summary

The new `311-EDIT-COLLECTION.md` is broadly consistent with the domain model and `310-LIST-COLLECTIONS.md`: Collections are independent of Events, can be shared, and group references to Media Items. The current Envisionings index still omits both current Collection walkthroughs (`310` and `311`) and retains obsolete login entries as a planned list. The new walkthrough also leaves an important consequence of shared Collections unclear: changing a Collection's Media Item membership affects the contents visible through every Event that references it. Existing inconsistencies around Event Page publication terminology remain in the setup and edit-event walkthroughs.

This is a documentation-only audit. No application source code or tests were available for comparison, and no tests were run.

## 2. Audit Scope

Reviewed the root README and agent guidance; project vision and domain model; all current Envisioning walkthroughs and index; SFTP connection-test and credential-storage specifications; coding standards, AI rules, issue-review guidance, audit-report guidance; and the December 15, December 20, and December 21 audit reports.

The working tree contains an uncommitted change to `ENVISONINGS/README.md` and the untracked `ENVISONINGS/311-EDIT-COLLECTION.md`. Both were treated as current audit inputs. No source code, UI implementation, API, persistence layer, configuration, or tests were present in the reviewed file set.

## 3. Findings

### CA-001 — Envisionings index omits current walkthroughs

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `ENVISONINGS/README.md`, “Walkthrough Documents,” lists `000`, `300`, `301`, and `302` as current, but omits `310-LIST-COLLECTIONS.md` and the newly added `311-EDIT-COLLECTION.md`. Its planned list still names `100-LOGIN.md` and `101-LOGIN-SET-KEY.md`, which are absent from the directory.
- **Inconsistency:** The index does not accurately enumerate the current walkthrough files or establish whether the login items remain planned.
- **Why it matters:** Readers cannot use the index as a reliable map of the current walkthrough set.
- **Recommended resolution:** Bring the current list in line with the files and confirm whether the absent login documents remain planned.

### CA-002 — Collection membership edits have unclear effects on Events

- **Significance:** Medium
- **Status:** New
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Media and Organization,” says Events reference shared Collections. `ENVISONINGS/311-EDIT-COLLECTION.md`, “Managing Media Items,” says adding/removing an item changes the Collection's contents; “Saving Changes” says these changes should not affect unrelated Events.
- **Inconsistency:** The walkthrough does not state that membership changes are visible in every Event associated with the Collection. The phrase “without affecting unrelated Collections or Events” can be read as assuring that Event content is unaffected, although the domain model says Events share the Collection and its contents.
- **Why it matters:** A user editing a shared Collection may not expect its media membership to change across multiple Event experiences.
- **Recommended resolution:** Clarify that Collection membership changes affect all Events referencing that Collection, while leaving unrelated Collections and Event-to-Collection associations unchanged. Whether public Event Pages update immediately or require republication remains unspecified and should not be inferred here.

### CA-003 — Collection membership workflow remains underspecified

- **Significance:** Low
- **Status:** Reclassified
- **Evidence:** `ENVISONINGS/311-EDIT-COLLECTION.md` establishes that users can add and remove Media Items, but does not describe how they find/select items, confirm removals, or save those membership changes. `ENVISONINGS/310-LIST-COLLECTIONS.md` and `PROJECT/DOMAIN-MODEL.md` still list how users add Media Items to Collections as an open question.
- **Inconsistency:** The new walkthrough establishes the capability but leaves its interaction unresolved, while the older documents retain the question in broad form.
- **Why it matters:** The user outcome is clear at a high level, but the workflow is not yet sufficiently described for detailed requirements or acceptance criteria.
- **Recommended resolution:** Keep the interaction details open until the intended workflow is envisioned. Then update or remove the corresponding open questions consistently.

### CA-004 — Setup and edit-event walkthroughs retain media-publication wording

- **Significance:** Medium
- **Status:** Unresolved
- **Evidence:** `PROJECT/DOMAIN-MODEL.md`, “Publication and Availability,” separates Media Upload from Event Page Publication. `ENVISONINGS/000-SETUP-REMOTE-SERVER.md` still calls the server a means to “publish media” and describes the remote directory as a location for “published media.” `ENVISONINGS/302-EDIT-EVENT.md`, “Publication Status,” still defines statuses by how much Event media has been published. `301-MANAGING-EVENTS.md` uses the separate Event Page Publication Status concept.
- **Inconsistency:** Detailed workflows continue to conflate uploading Media Items with publishing an Event Page, and the two Event walkthroughs describe different status semantics.
- **Why it matters:** Users and implementers may treat upload progress and public page availability as the same status or operation.
- **Recommended resolution:** Align the setup language with Media Upload and the edit-event status with Event Page Publication Status, consistent with the domain model and managing-events walkthrough.

### CA-005 — Event deletion behavior conflicts across walkthroughs

- **Significance:** Medium
- **Status:** New
- **Evidence:** `ENVISONINGS/301-MANAGING-EVENTS.md`, “Deleting an Event,” says an Event cannot be deleted while it contains Collections. `ENVISONINGS/302-EDIT-EVENT.md`, “Managing Collections,” describes managing Event associations but does not specify this deletion constraint. The domain model defines many-to-many associations but does not establish deletion behavior.
- **Inconsistency:** The deletion restriction is stated in one workflow without domain-level support or corresponding explanation in the edit-event workflow. The existing model does not clarify whether this is a deliberate user-protection rule or an implementation constraint.
- **Why it matters:** Deletion and association behavior affect whether Collections remain usable by other Events and how a user can remove an Event.
- **Recommended resolution:** Confirm the intended deletion rule and document it consistently. This is an unresolved product decision, not a basis for inferring implementation behavior.

## 4. Significance

No Critical or High findings were identified. CA-001, CA-002, CA-004, and CA-005 are Medium because they affect navigation, shared-content expectations, or central workflow meaning. CA-003 is Low because it concerns an intentionally incomplete envisioning workflow.

## 5. Recommendations

- Update the Envisionings index to include all current walkthroughs and accurately label any planned files.
- Explain how shared Collection membership edits appear in associated Events.
- Keep unresolved interaction details visible until the Collection editing workflow is further envisioned.
- Align remote-server and Event-editing language with the domain model's distinction between Media Upload and Event Page Publication.
- Decide and document the Event deletion rule across relevant domain and walkthrough documents.

These recommendations are for human review and do not establish approved product requirements.

## 6. Outstanding Issues

- Should membership changes in a shared Collection immediately affect associated public Event Pages, or require Event Page republication?
- What exact workflow should users follow to add or remove Media Items from a Collection?
- Should an Event with associated Collections be undeletable until associations are removed, or should deletion be allowed while preserving the Collections?
- Are `100-LOGIN.md` and `101-LOGIN-SET-KEY.md` still planned walkthroughs?

## 7. Comparison with Previous Audits

Compared with the 2026-12-21 audit:

- **Unresolved:** The stale Envisionings index finding remains; the new `311` walkthrough and the existing `310` walkthrough are still omitted from its current list.
- **Unresolved:** Media Upload and Event Page Publication wording remains misaligned in `000-SETUP-REMOTE-SERVER.md` and `302-EDIT-EVENT.md`.
- **Still resolved:** SFTP test-record lifecycle, Event/Collection cardinality, credential-document location, walkthrough headings for the previously checked files, and Event-copy Collection reuse remain consistent in the reviewed documents.
- **New:** The new Collection editing walkthrough raises shared-membership visibility and workflow-detail questions. The Event deletion restriction is also not established by the domain model.

## 8. Suggested Action Items

These items are suggestions for human review and approval before work begins.

- **ID:** ACT-001 | **Finding:** CA-001 | **Suggested action:** Reconcile the Envisionings index with the current walkthrough files and confirm the status of the login entries. | **Priority:** Medium
- **ID:** ACT-002 | **Finding:** CA-002 | **Suggested action:** Clarify how edits to a shared Collection's Media Item membership affect associated Events and public pages. | **Priority:** Medium
- **ID:** ACT-003 | **Finding:** CA-004 | **Suggested action:** Align setup and edit-event publication terminology with the domain model. | **Priority:** Medium
- **ID:** ACT-004 | **Finding:** CA-005 | **Suggested action:** Confirm and document the intended Event deletion behavior. | **Priority:** Medium

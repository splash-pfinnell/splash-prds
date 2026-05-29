# PRD: Bulk Flag Tool — Trust & Safety Admin

**Status:** Draft  
**Author:** pfinnell  
**Date:** 2026-05-29  
**Stakeholders:** Trust & Safety, Engineering, Compliance  

---

## Problem

Trust & Safety analysts currently flag users one at a time by navigating to each individual user's admin page and applying a flag manually. When an investigation surfaces a cluster of bad actors — through a filtered query, a coordinated abuse pattern, or a linked-account review — this becomes a slow, error-prone, and operationally expensive process. There is no way to act on a set of users as a unit.

---

## Goal

Give Trust & Safety analysts the ability to apply any existing flag type to multiple users at once, directly from a filtered query result in the admin tool, with the same permissions and account restrictions that a single-user flag would trigger.

---

## Success Metrics

| Metric | Target |
|---|---|
| Time to flag a cohort of 50+ users | < 2 minutes (vs. ~1 hr today) |
| Analyst error rate (wrong flag / wrong user) | Reduced by ≥ 80% vs. manual process |
| T&S ticket resolution time for multi-user cases | Measurable reduction within 60 days of launch |

---

## Scope

### In scope
- Select multiple users from any filtered admin list view
- Apply an existing flag from the full fraud-flags list (`/fraud-flags`) to the selected set
- Trigger the same downstream permission restrictions the flag carries (e.g., withdrawal freeze, contest entry restrictions) — no special-casing, same behavior as single-user flagging
- Require a mandatory reason/note field per batch action for audit trail
- Surface a confirmation modal with user count, flag type, and downstream effects before executing
- Write a structured audit log entry per bulk action (actor, timestamp, flag type, user IDs, reason)
- Show per-user success/failure results after execution (some users may already be flagged or have conflicting state)

### Out of scope (v1)
- CSV upload of user IDs
- Bulk flag removal / unflagging
- Scheduling a bulk flag for a future time
- Notification to flagged users
- Cross-flag bulk actions (applying multiple different flags in one operation)

---

## User Stories

**As a T&S analyst**, I want to select all users returned by a filter query and apply a flag in one action, so that I can respond to a fraud cluster without spending hours clicking through individual profiles.

**As a T&S analyst**, I want to see a confirmation screen listing how many users I'm about to flag and what restrictions will be applied, so that I don't accidentally flag the wrong cohort.

**As a T&S analyst**, I want every bulk flag action to record who did it, when, why, and to whom, so that there is a clear audit trail for compliance and legal review.

**As a T&S lead**, I want to see per-user outcomes after a bulk action (flagged successfully / already flagged / error), so that I know if any users need manual follow-up.

---

## Functional Requirements

### 1. Multi-select in list views

- Any admin list view that displays users (search results, filtered query results) must support multi-select via checkbox.
- A "Select all on this page" and "Select all N results" affordance is required when a filter is active.
- Selected count is shown persistently in a sticky action bar at the bottom of the screen.

### 2. Flag selection

- Clicking "Flag selected users" in the action bar opens a modal.
- The modal presents a searchable dropdown of all active flag types pulled from `/fraud-flags`.
- Selecting a flag type shows a plain-language description of the downstream restrictions it carries.
- A required free-text "Reason / case reference" field (max 500 chars) must be completed before proceeding.

### 3. Confirmation step

- Before execution, a confirmation screen shows:
  - Flag type and its restrictions
  - Number of users selected
  - Analyst name and timestamp
  - A warning if any selected users are already flagged with the same flag
- Two buttons: **Confirm & Apply** and **Cancel**.

### 4. Execution and results

- Flags are applied transactionally per user. A failure for one user must not roll back others.
- After execution, a results summary shows:
  - Users flagged successfully (count + expandable list)
  - Users skipped — already had this flag
  - Users failed — with error reason
- The results screen is exportable as CSV for case documentation.

### 5. Audit log

- Every bulk flag action creates an audit record containing:
  - `actor_id`, `actor_email`
  - `flag_type`
  - `reason` (free text entered by analyst)
  - `user_ids[]` (full list)
  - `outcomes[]` (per-user result)
  - `created_at`
- Audit records are accessible from the existing admin audit log view.
- Each user in the batch also has the flag event written to their individual flag history, matching the existing single-user flag history format. The entry is annotated with a "Bulk action" badge and a link to the parent batch audit record.

---

## Permissions & Access Control

- Only admin users with the `trust_safety` role may access bulk flagging.
- The existing per-flag permission model is unchanged — if a flag requires elevated permissions to apply to a single user, those same checks apply in bulk.
- Bulk flag actions are rate-limited: max 100 users per action, max 5 bulk actions per analyst per hour (tunable via config).

---

## UX Flow

```
List view (filtered results)
  └─ Analyst checks users OR clicks "Select all N results"
       └─ Sticky action bar appears: "X users selected · [Flag selected users]"
            └─ Modal: choose flag type + enter reason
                 └─ Confirmation screen: review and confirm
                      └─ Execution: progress indicator
                           └─ Results summary (success / skipped / failed)
                                └─ Option to export results CSV
```

---

## Edge Cases

| Scenario | Behavior |
|---|---|
| User already has the selected flag | Skipped, counted separately in results |
| User account is deleted/suspended | Flagging proceeds; restriction application may partially fail — surfaced in results |
| Analyst loses connection mid-action | Backend applies flags already processed; results shown on reconnect |
| Zero users match "select all" | Confirm button disabled; inline message shown |
| Flag type is deprecated between selection and confirm | Error on confirm; analyst prompted to choose a different flag |

---

## Decisions Log

| # | Question | Decision |
|---|---|---|
| 1 | Four-eyes approval for high-severity flags? | **No** — T&S agents are trusted actors; no secondary approval required. |
| 2 | Audit log retention for bulk flag actions? | **Yes** — bulk flag audit logs are required. Retention policy to be confirmed with Compliance. |
| 3 | Undo window before restrictions propagate? | **No** — restrictions apply immediately on confirmation. |
| 4 | Bulk flag history on individual user profiles? | **Yes** — bulk flag events must appear inline in each user's existing flag history view, indistinguishable in format from single-user flag events but annotated with a "Bulk action" badge and a link to the batch audit record. |

---

## Known Issues

### JWT Enforcement Gap

Fraud flag enforcement across all Splash backend services is JWT-based, not real-time. The `FraudFlagGuard` in `shared-backend` reads `user.fraudFlag` directly from the decoded Cognito JWT — it does not call `identity-service` on each request. This means that when a user is bulk-flagged, their existing JWT still carries the old (unflagged) value until it expires — typically up to 1 hour.

**Practical effect:** A user who is bulk-flagged during an active session can continue to enter contests, submit props slips, and take other flag-restricted actions until their token expires or they re-authenticate. This gap also exists for single-user flagging today but is not addressed by this feature.

**Potential resolution (out of scope for v1):** Call Cognito `AdminUserGlobalSignOut` for each bulk-flagged user at time of flagging to force immediate re-authentication. This would close the window entirely but is a separate workstream.

---

## Dependencies

- `/fraud-flags` API must expose flag metadata (description, downstream restrictions) in a machine-readable format.
- Admin list views require a multi-select UI refactor if not already present.
- Audit log service must support bulk-action record type.

---

## Timeline (rough)

| Phase | Work | Target |
|---|---|---|
| Discovery | Flag API audit, list view multi-select assessment | Week 1–2 |
| Design | UX mocks, confirmation flow, results screen | Week 2–3 |
| Build | Backend bulk flag endpoint, frontend integration | Week 4–7 |
| QA + UAT | T&S analyst testing on staging | Week 8 |
| Launch | Rollout to T&S team | Week 9 |

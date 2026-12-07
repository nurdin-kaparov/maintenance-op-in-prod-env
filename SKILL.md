---
name: maintenance-op-in-prod-env
description: "Guides developers using agentic coding tools and the coding agents themselves to design, test, and hand off bounded Production maintenance operations for existing records or files that normal Development workflows cannot safely reproduce."
---

# Maintenance Operations in Production Environments

This skill is for developers using agentic coding applications and the AI coding agents that assist them. Use it when an agent is asked to assess, design, implement, review, or guide a bounded maintenance operation for existing Production records or files—especially when Development cannot reproduce the live record history or a file-format gap in the deployed Production algorithm. Examples include Replit Agent, Cursor, Claude Code, GitHub Copilot coding agent, and similar tools; the workflow is platform-neutral.

This skill is principally about preparing reviewed code for an authorized Production run—not authoring or editing code directly in Production. It covers one-time Production data repairs and controlled compatibility work, such as mapping an existing file or data shape into a structure already supported by Production. Targets may be a record, source file, or strictly bounded cohort; they must never be an unbounded database or file sweep. Create, register, and test the operation in the Development codebase; deploy that reviewed code; then let an authorized administrator preview and explicitly run it against the Production environment. Republishing makes the operation available there; it does not change data or run the operation.

The guidance is platform-neutral: production may be called “live” or another name, and projects differ in how they deploy code, separate data, and authorize operators. Discover the target project's actual controls before acting.

## Why agentic coding developers use this skill

Agentic coding applications usually work from a checked-out codebase, Development services, and available test fixtures. Those inputs may not contain Production's live records or history, and the deployed Production algorithm may not yet handle a format found in an existing file. Editing a Development fixture cannot repair a live record; changing the normal application path may affect every future record; and copying private Production data into an agent's workspace is not a safe substitute.

This skill gives the developer and coding agent a controlled path through that gap: determine whether the issue belongs in normal code, a schema migration, or a bounded maintenance operation; create and test the operation in Development; then let the Production service generate a read-only preview from its own data for an authorized administrator. The agent can prepare the implementation and explain its limits without needing raw Production rows, credentials, or a direct database console.

## Role of the coding agent

When this skill applies, the agent should:

1. Inspect the target project's actual environment boundaries, operation catalog, access controls, schema, and existing repair conventions before proposing code.
2. Decide whether the problem is a reusable application defect, a bounded repair to existing data/files, or a schema change that needs the normal migration path.
3. Implement a versioned, narrowly scoped operation in Development with a read-only preview, explicit eligibility checks, tests, and safe failure handling.
4. State which Production-only assumptions could not be reproduced locally, and ensure the Production preview validates those assumptions against current records without copying private data into Development or the agent prompt.
5. Prepare a handoff that identifies the operation/version, intended scope, evidence, tests run and not run, expected before/after result, and verification/recovery plan.

The agent may author code, run Development tests, and help interpret a sanitized result. It must not infer permission from a user request to edit code, passing tests, deployment, or its own recommendation. Only an authorized human operator can approve the Production preview and explicitly run the operation through the protected interface.

## Decide whether a maintenance operation is appropriate

- Fix a reusable defect in the normal application flow when future records should benefit.
- Use a maintenance operation for a clearly bounded correction to existing records that needs explicit operator review and an audit trail.
- Prefer the normal application module when it already supports the correction.
- Separate data repair from publication, account/permission changes, notifications, and schema changes. Include those only when explicitly requested, shown in preview, authorized, and safely supported.
- Before bulk actions, establish stable selection rules, a maximum scope, and a stop condition for unexpected data.

## When a Production-specific operation is the right tool

Use this pattern when a Production-specific code action is needed for existing data or files that the ordinary workflow cannot safely handle—for example, a bounded set of legacy rows, an existing artifact whose format is not handled by the currently deployed Production algorithm, or a known historical inconsistency that Development cannot reproduce from its own dataset.

- Do not connect a Development tool to Production or copy unredacted production data into Development just to make the correction.
- Do not use a maintenance operation to avoid fixing a reusable application defect. Correct the normal code path and deploy it so future records are handled correctly; use a separate, narrowly scoped operation only for affected historical records that still need repair.
- A one-time adapter may process an already-existing PDF or other artifact when its feature/layout is not handled by the current Production algorithm, provided it maps verified source content into the existing Production schema and its supported working-data format. If all future files need that capability, add it to the normal application algorithm and deploy it; use a maintenance operation only for the bounded backlog if needed.
- Do not use a maintenance operation for a schema change or an unbounded data migration. If the required output does not fit the current Production schema, use the approved schema migration and release path first.

Do not run Production DDL through this pattern. Schema changes belong to the project's approved migration and release process.

## Agent workflow: create in Development, hand off Production execution

1. **Define the record-level change.** Identify the target table or record type, stable record IDs or strict eligibility rule, current version/state, and exact columns allowed to change. Set a maximum scope and a stop condition; do not use an open-ended query that could silently grow.
2. **Create and register the operation in Development.** Add the reviewed operation to the version-controlled application code and its authorized operator catalog. Include a side-effect-free preview, server-side access checks, environment binding, a versioned handler, and a durable execution result. Do not paste ad hoc SQL or edit production files directly.
3. **Test before release.** In Development, test the handler and preview with representative synthetic or sanitized fixtures, including stale records, ineligible rows, concurrency, duplicate requests, and failure recovery. If the exact Production condition cannot be reproduced, encode it as an explicit runtime eligibility check and make the Production preview show the exact current records and proposed values.
4. **Deploy the reviewed code.** Use the project's normal release or Publish flow to put the same reviewed operation version in the Production service. Deployment registers/enables the action; it must not trigger the record update automatically.
5. **Hand off to the operator.** Summarize the intended scope, operation version, Development tests, unverified Production assumptions, preview expectations, and recovery checks. Keep credentials and private record contents out of the handoff. Stop before execution; do not ask the agent to inspect or mutate Production through an unrestricted console.
6. **Preview against Production.** An authorized operator opens the Production Maintenance Operations UI or approved command. The Production service reads actual target rows without writing and displays stable IDs, before/after values, total count, unchanged fields, and remaining human approvals.
7. **Confirm and execute explicitly.** The authorized operator reviews the preview and confirms the Production target. The server re-reads eligibility, refuses if the reviewed scope drifted, and updates only approved rows and columns using the project's transaction, lock, and idempotency controls.
8. **Verify the Production result.** The operator checks durable run history and the exact affected records. If the request times out or the outcome is uncertain, inspect history and Production data before any retry. The agent may help diagnose a sanitized result but must not retry an uncertain run.

## Separate code authoring from Production execution

A human developer can use an agentic coding application to inspect the schema, write the predefined operation, add tests, and prepare the preview in Development. The authorized administrator does not need to write SQL, understand database connection strings, or operate a database console. After the reviewed code is deployed, the administrator uses the protected module to inspect the target, read the before/after preview, confirm Production, and verify the result in history.

The developer/agent and Production operator have different responsibilities: the agent prepares and explains the change; the administrator decides whether the preview matches the approved request and explicitly runs it. An agent must not treat code generation, a passing test, or publishing as permission to change Production data. Do not ask a nontechnical user to paste generated SQL or scripts into a Production console. If a project has no protected module, use a reviewed, access-controlled runbook operated by a trained administrator as a temporary fallback; do not lower the safety checks.

The agent handoff should distinguish tests completed in Development from checks that only the Production preview can establish. Share only the minimum sanitized evidence needed for review; the Production service should read and display private target values for the authorized operator rather than exporting them into the agent's context.

## Why this avoids unnecessary system-wide changes

When Development does not contain the live rows or their exact history, editing Development data cannot repair the Production records. A Maintenance Operation lets the team develop and test one controlled code path in Development, then run that same reviewed logic against only the eligible Production rows. This can repair isolated historical data without changing the schema, rewriting the broader dataset, or changing normal application behavior for every user. The preview, explicit operator confirmation, narrow field allowlist, and audit record make the exception reviewable.

This is targeted repair, not a substitute for systematic correction. If the same defect affects future records or repeatedly appears, fix the normal application path and use a Maintenance Operation only for the bounded backlog of existing Production records.

### Example: correct one confirmed profile name, not every name

Suppose a user confirms that their full name was entered in the given-name field and that the intended given and family names are known. A global rule such as “split every `first_name` at the first space” is unsafe: given names and family names can both contain spaces, some people use one name, and name order and transliteration differ. A name that looks unusual in a row is not proof that it is wrong.

Use the normal profile-editing workflow if it can make the correction. Only use a Maintenance Operation if that workflow cannot safely repair a confirmed historical case or a strictly bounded set. Pin the exact profile IDs, preview current values and the confirmed correction, update only the intended fields, and preserve any approval or public-identity snapshot rules. Do not silently overwrite an approved identity.

A generic conditional SQL shape for a verified single-row correction is:

```sql
UPDATE profile_records
   SET first_name = $1,
       last_name = $2
 WHERE id = $3
   AND first_name = $4
   AND last_name IS NULL
RETURNING id;
```

Run it only inside the operation's reviewed transaction and audit flow, with values from the verified request. The before-values in the `WHERE` clause make it stop if the row changed after preview. The statement alone is not a complete profile workflow when approval snapshots or notifications exist. Never run a bulk name-splitting update over all users.

## Production-specific file and format compatibility

For file or format compatibility work, the same boundary applies: use the operation to convert a known existing artifact into the schema Production already supports, not to quietly introduce a new database structure or replace the ongoing parser for all future uploads. Preview the source identity, detected feature, proposed structure, and per-file outcome before execution.

## Inspect the target project first

Locate and understand:

- The authorized operator UI or command, server-side access checks, and environment selection.
- How production is identified from trusted server configuration and connected to production data.
- How maintenance actions are registered, versioned, previewed, executed, and retired.
- Relevant record versions, immutable sources, approval states, and publication boundaries.
- Transaction and locking guarantees, idempotency, external side effects, and durable run history.
- The history display and retention policy, including how an operator rechecks uncertain outcomes.
- The project's deployment, schema migration, backup/recovery, and release verification procedures.

Read project instructions and tests. Treat this as a discovery checklist, not a claim that every project has these capabilities. Do not copy example code as a drop-in implementation.

## Module placement and access

Build the Maintenance Operations experience as a dedicated module inside the protected Admin or Operations portal. Give it a stable, explicit navigation label such as **Maintenance Operations** so authorized operators can find it when needed. Do not place it in a public page, participant workspace, ordinary settings form, or hidden developer/debug route.

- Keep the active operation catalog, selected-operation details, preview/confirmation, and execution history in this dedicated workspace. Keep the runnable catalog separate from history so completed one-time actions can leave the active list without erasing their record.
- Apply least-privilege access to the navigation item, page route, and every server API endpoint. Hiding a menu item or guarding only the frontend is not authorization.
- Show which environment is connected near the top of the module and again in the preview and confirmation. Derive it from trusted server configuration; do not let the operator choose a label that can point to a different database.
- Present predefined, reviewed operations and their read-only code/effects. Do not provide a free-form SQL, shell, or JavaScript console.
- Store operation definitions in version-controlled application code and deploy them through the normal release path. The portal is the controlled operator interface, not a place to author or edit production code.

For example, a conference system can provide a Coordinator-only **Admin Portal → Maintenance Operations** module. Adapt the portal name and role to the target project, while keeping server-side permission checks on every route and operation endpoint.

## Recommended screen, execution, and administrator verification

Use a simple three-part page flow: **Operations → Review and run → Execution history**.

1. **Operations list:** Show each action's plain-language title, purpose, operation version, one-time/repeatable status, risk, and the trusted environment badge. For file or batch compatibility work, show the scope rule and eligible item count before selection.
2. **Review panel:** Show what the code will read and write, the expected Production table/schema version, source evidence, exact records/files or bounded selection, before/after representation, skipped items, preserved data, and whether a human review step remains. Keep the code and effect description read-only.
3. **Read-only preview:** Require the operator to run preview first. Display the environment, preview time, code hash, affected count, and concrete proposed result. Do not enable execution if code, environment, source version, schema assumptions, or target selection changed after the preview.
4. **Administrator verification:** A named, authorized administrator reviews the scope and preview, checks that it matches the approved request, and deliberately confirms the Production target (for example, by typing `RUN Production`). For high-impact or larger batches, require a second authorized reviewer to approve the preview before the executor can run it. The server must recheck role, environment, operation version, and eligibility.
5. **Execution result:** Immediately show succeeded, failed, running, or outcome unconfirmed; the actor, environment, start/finish time, run/request ID, affected/skipped counts, and a concise result. For uncertain results, block a new run and offer history recheck rather than a retry.
6. **Persistent history:** Keep history in its own section, newest first, with filters for operation, environment, status, time, and actor as volume grows. Retain the run result and exact code snapshot even after a successful one-time action leaves the active catalog. Never silently delete history when retiring an action.

## Safe error report for an Agent handoff

Give an administrator a **Copy safe diagnostic report** action when a preview or execution fails. The report should help locate the failing code path without exposing paper contents, private files, credentials, or raw exception text. Include:

- Operation title and stable ID, version, and code hash.
- Environment, run/request ID, timestamp, and final state (`failed` or `outcome unconfirmed`).
- Safe stage and category (for example, validation, storage read, database transaction, audit/history), plus an allowlisted error code when available.
- Affected/skipped item counts and the user-safe summary already shown in the UI.
- A concise instruction to inspect matching code and logs, determine whether data may have changed, and propose a code fix. If the result is uncertain, do not retry until durable history and target data are checked.

Do not include raw stack traces, SQL text, row values, manuscript/PDF content, email addresses, signed URLs, storage paths, secrets, or provider responses. Let the administrator copy and choose where to share the report; do not automatically transmit it to an AI service. Agent diagnosis does not authorize the Agent to execute the Production operation.

```text
Maintenance Operation diagnostic
Operation: <title> (<stable ID>) · version <version>
Environment: Production
Run/request ID: <ID> · code hash: <hash>
Started: <timestamp> · status: <failed | outcome unconfirmed>
Stage/category: <safe stage> / <safe category>
Error code: <allowlisted code or none>
Scope: <count and redacted target reference>
Safe summary: <same non-sensitive explanation shown in the module>
Next: Inspect the matching operation and logs. Check the durable run and target data before any retry.
```

## Production readiness and operator experience

Before execution:

1. **Confirm the deployed operation.** Verify the production service contains the intended operation version. Publishing code deploys the operation; it does not, by itself, authorize or execute a data change.
2. **Confirm the target.** Identify production from trusted server configuration, not a browser guess, stale preview, or user-editable environment label. Show the target and consequence clearly.
3. **Bound the records.** Pin intended records with stable identifiers. Check source/version, status, approval state, publication state, or revision where relevant. Set a reasonable maximum and stop if the selection exceeds it.
4. **Preview without writes.** Show the number and identity of affected records, the relevant before/after values, what stays unchanged, and any approvals that remain. Preview must not send messages or modify data.
5. **Review recovery readiness.** Follow the project's backup and restore policy in proportion to the risk. Define how to verify or compensate for the operation; do not assume a code rollback restores changed data.
6. **Confirm deliberately.** Require explicit confirmation proportionate to the risk, such as re-authentication or typing a phrase that names Production. Verify authorization and confirmation again on the server.

Provide the operation in the authorized operator area with its purpose, risk, target, preview, confirmation, result, and history. Never treat a hidden button as authorization or provide an arbitrary SQL/code field.

## Execute and record safely

- Re-read and validate eligibility at execution time. If records or assumptions changed after preview, refuse or require a fresh preview; never silently expand or retarget the action.
- Use the project's concurrency controls so an intervening save cannot be overwritten.
- Keep the update narrowly scoped, using stable record identifiers and an explicit list of fields.
- Where supported, commit the data changes and successful audit record atomically. Roll both back if either write fails.
- Use durable idempotency keys for duplicate submissions. Enforce one-time restrictions server-side when applicable.
- Keep email, remote API, and object-storage effects separate from database transactions. Use the project's outbox/reconciliation pattern, or stop for manual reconciliation when delivery is uncertain.
- Do not run production record mutations from application startup, a deployment hook, or an unrelated schema migration.

## Sample code: preview and update one Production record

The following TypeScript/PostgreSQL pattern is illustrative, not a ready-to-run operation. Replace the placeholder record/value and helper functions with the target project's reviewed types and operation framework. The record ID and allowed fields belong to the version-controlled operation or a strict server-side selector—not arbitrary browser input.

First, preview the exact current row without writing:

```ts
const OPERATION_ID = "repair-one-approved-record";
const TARGET_ID = "<fixed-record-id-from-reviewed-request>";
const EXPECTED_STATE = "needs_repair";
const APPROVED_VALUE = "<value-verified-against-authoritative-source>";

async function preview(db: DatabasePool) {
  await assertProductionDatabase(db); // trusted server config + DB identity; never request.body

  const { rows } = await db.query<RecordRow>(
    `SELECT id, revision, state, display_value
       FROM app_records
      WHERE id = $1`,
    [TARGET_ID],
  );
  const row = rows[0];
  if (!row || row.state !== EXPECTED_STATE) {
    return { eligible: false, reason: "The expected record/state was not found." };
  }

  const beforeHash = stableHash(row);
  const previewToken = await issueSignedPreview({
    operationId: OPERATION_ID,
    environment: "Production",
    codeHash: OPERATION_CODE_HASH,
    recordId: row.id,
    revision: row.revision,
    beforeHash,
  });

  return {
    eligible: true,
    environment: "Production",
    recordId: row.id,
    before: row.display_value,
    after: APPROVED_VALUE,
    previewToken,
  };
}
```

After the administrator reviews that preview and confirms Production, lock the row, verify it still matches the signed preview, update only the approved field, and save the run result in the same transaction where supported:

```ts
async function execute(db: DatabasePool, claim: ExecutionClaim) {
  if (claim.environment !== "Production") throw new Error("Production confirmation required.");
  const reviewed = await verifySignedPreview(claim.previewToken, {
    operationId: OPERATION_ID,
    environment: "Production",
    codeHash: OPERATION_CODE_HASH,
  });
  if (reviewed.recordId !== TARGET_ID) throw new Error("The preview targets a different record.");

  const client = await db.connect();
  let inTransaction = false;
  try {
    await assertProductionDatabase(client);
    await client.query("BEGIN");
    inTransaction = true;

    const { rows } = await client.query<RecordRow>(
      `SELECT id, revision, state, display_value
         FROM app_records
        WHERE id = $1
        FOR UPDATE`,
      [TARGET_ID],
    );
    const current = rows[0];
    if (!current ||
        current.revision !== reviewed.revision ||
        stableHash(current) !== reviewed.beforeHash ||
        current.state !== EXPECTED_STATE) {
      throw new Error("The record changed after preview. Review a fresh preview.");
    }

    const saved = await client.query<RecordRow>(
      `UPDATE app_records
          SET display_value = $1,
              revision = revision + 1,
              updated_at = now()
        WHERE id = $2
          AND revision = $3
          AND state = $4
        RETURNING id, revision, state, display_value`,
      [APPROVED_VALUE, current.id, current.revision, EXPECTED_STATE],
    );
    if (saved.rowCount !== 1) throw new Error("The reviewed record was not updated.");

    await writeMaintenanceRunResult(client, {
      claim, operationId: OPERATION_ID, environment: "Production",
      outcome: "succeeded", affectedCount: 1,
    });
    await client.query("COMMIT");
    inTransaction = false;
    return saved.rows[0];
  } catch (error) {
    if (inTransaction) await client.query("ROLLBACK").catch(() => undefined);
    // If COMMIT's response was lost, reconcile the durable run before any retry.
    throw error;
  } finally {
    client.release();
  }
}
```

`assertProductionDatabase`, `issueSignedPreview`, `verifySignedPreview`, `stableHash`, and `writeMaintenanceRunResult` stand for project-specific safeguards and helpers; implement and test them rather than copying these names as if they already exist. The preview token must be short-lived and bind the operation ID/version/code hash, trusted environment, stable target, revision, and before-hash. Use parameterized values, never interpolate user input into SQL identifiers or statements.

Record who ran what, the operation version, environment, target scope, time, and a safe outcome. Exclude credentials, signed URLs, private document contents, raw exceptions, and stack traces.

## Recover without blind retries

- Distinguish confirmed failure from an uncertain result caused by a lost response or commit acknowledgement.
- Before retrying an uncertain run, read its durable execution record and verify production data through the approved read-only path.
- Never assume that a missing success message means no change happened.
- If the operation cannot determine whether an external side effect completed, stop for reconciliation instead of repeating it.
- Keep history available after an action leaves the active catalog, subject to retention and privacy policy. State accurately if the UI shows only recent runs.

## Catalog, history, and retirement

The action catalog answers “what can an operator run now?” Execution history answers “what was attempted, by whom, and with what outcome?” Keep them separate.

A successful one-time action may leave the active list; a repeatable action may remain. Neither behavior should erase history. Define completion scope by environment where needed. Keep an immutable snapshot or reference to the exact operation version that ran.

Retire obsolete actions from the active catalog while preserving run history and the code/version evidence needed to interpret it. Resolve active or uncertain executions before removing code required for recovery. Do not reuse identifiers in ways that make old runs ambiguous or re-enable completed work unexpectedly.

## Verification checklist

Test the whole production lifecycle, not only the happy-path update:

- Authorized operator versus unauthorized user; production target versus development/staging mismatch.
- Correct deployed operation version and no automatic execution on publish or service startup.
- Eligible, stale, already-completed, missing-source, and empty selections.
- Preview makes no writes and accurately shows scope, before/after values, and preserved data.
- Changed scope, tampered operation version, invalid confirmation, and duplicate request fail safely.
- Concurrent updates cannot overwrite newer edits or run conflicting actions twice.
- Data and audit writes roll back together where transactions are available.
- Uncertain outcomes remain blocked until history and production data are rechecked.
- Human review and publication approvals remain pending unless explicitly and safely included.
- Results and history match the intended change, without exposing private content.
- File/format compatibility operations map only to the currently supported Production schema; schema changes are separately migrated and released.
- Agent handoff reports include only allowlisted diagnostics, and an uncertain run remains blocked until reconciled.

Run the narrow tests and the target project's release checks. Verify production only through authorized methods; never weaken or bypass authentication for a shippable build.

## Anonymized conference-system examples

These examples show reusable patterns without exposing paper titles, authors, or internal source paths. Recheck the target project's current source evidence, record model, operation version, and preview before applying any pattern.

### Restore missing structured content for one manuscript

A one-time operation verifies a specific source document and the manuscript's current review state, then restores a small set of structured table records to that manuscript's working record. It leaves the author's confirmation pending, preserves the source document and unrelated approvals, and does not publish content. The repair is limited to that record rather than changing table detection for every submission.

### Repair verified paragraph boundaries

A targeted operation joins only source-verified paragraph splits in one approved manuscript and its current published representation. It rechecks the source and content versions, preserves wording and approvals, and leaves the PDF, publication version, and date unchanged. It avoids rerunning the whole preparation workflow for an already reviewed paper.

### Update citations for a defined proceedings volume

A bounded operation verifies the current volume membership and expected citation format, then changes only the active recommended-citation field for papers in that volume. It refuses if membership or format assumptions have drifted and does not regenerate all papers or rewrite stored HTML.

### Render a source-verified list correctly

A targeted operation uses markers verified in the submitted source document to render selected items as a list in one manuscript's working and published content. It preserves the exact wording, source file, approvals, and publication metadata; no new review or email is triggered.

These patterns work when the error is in existing, specifically identified Production records. If the same issue should affect future records, fix the normal application behavior instead of repeating a maintenance operation.

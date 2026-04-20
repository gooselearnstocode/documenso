# Document Delete — Security Review

## Summary

Document deletion is centralized in `deleteDocument`, with the main UI calling `envelope.delete`, which delegates to that service for `DOCUMENT` envelopes. The most notable issue is webhook idempotency: repeat owner or team-member deletes on an already soft-deleted envelope still enqueue `DOCUMENT_CANCELLED` webhooks though the delete handler returns without mutating the row.

## Findings

### Finding 1: Webhook fires when owner delete is a no-op

**Severity:** Medium

**Location:** [packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):89–102 and 139–141

**Description:** `handleDocumentOwnerDelete` returns early when `envelope.deletedAt` is set, so no new audit log or envelope change occurs. The caller still runs `triggerWebhook(DOCUMENT_CANCELLED)` every time, so integrations can see duplicate cancellation signals for one logical delete.

**Recommendation:** Emit the webhook only when the handler actually deleted or soft-deleted (e.g. return a flag from `handleDocumentOwnerDelete` or move `triggerWebhook` next to the successful transaction branches).

### Finding 2: Recipient “hide” errors are swallowed

**Severity:** Low

**Location:** [packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):107–119

**Description:** The recipient `documentDeletedAt` update uses `.catch(() => {})`, so Prisma errors yield success to the client while the hide may not persist.

**Recommendation:** Propagate or log failures instead of ignoring them unless this is an intentional best-effort path.

### Finding 3: Webhook and email outside the DB transaction

**Severity:** Low

**Location:** [packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):154–174, 178–200, 97–102, 211–248

**Description:** Deletes and audit logs are transactional, but webhooks and mail run after commit. A webhook failure can surface after the envelope is already gone; partial email sends are not rolled back.

**Recommendation:** Treat side effects as at-least-once in docs, or use an outbox keyed to the transaction for retries and clearer failure modes.

## Flow diagram

```
EnvelopeDeleteDialog --trpc.envelope.delete--> delete-envelope.ts --deleteDocument-->
document.delete / bulk delete ------------------------------^

deleteDocument --> [auth: owner | team member | recipient]
                 --> handleDocumentOwnerDelete --> DB txn (audit + soft/hard delete)
                 --> triggerWebhook(DOCUMENT_CANCELLED)
                 --> optional cancel emails
                 --> optional recipient documentDeletedAt update
```

## Positive controls observed

- **Authorization** before destructive work: owner, team member on `envelope.teamId`, or recipient email match ([packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):70–87).
- **`DOCUMENT_DELETED` audit** created in the same transaction as envelope soft or hard delete ([packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):154–174, 178–199).
- **Hard delete** constrained with `status: { not: COMPLETED }` ([packages/lib/server-only/document/delete-document.ts](packages/lib/server-only/document/delete-document.ts):192–198).
- **Webhooks** filtered by team membership via `buildTeamWhereQuery(userId, teamId)` ([packages/lib/server-only/webhooks/get-all-webhooks-by-event-trigger.ts](packages/lib/server-only/webhooks/get-all-webhooks-by-event-trigger.ts):18–28).
- **UI path** uses `envelope.delete`, which still ends in `deleteDocument` ([packages/trpc/server/envelope-router/delete-envelope.ts](packages/trpc/server/envelope-router/delete-envelope.ts):46–56); bulk paths pre-filter with `getMultipleEnvelopeWhereInput` ([packages/trpc/server/envelope-router/bulk-delete-envelopes.ts](packages/trpc/server/envelope-router/bulk-delete-envelopes.ts):29–62).

---
name: first-background-worker
description: Choose where to run a slow export or report and plan a restart test for lost requests and incorrect results.
---

# First Background Worker

A report needs 90 seconds. The HTTP request ends after 10. What happens if the customer closes the tab and never comes back to retry?

## When to Use This Skill

- A report outlasts the request that starts it.
- The team has a database but no background worker.
- An export works in development until the app restarts.

## What This Skill Does

1. Check whether the job needs to survive the caller.
2. Choose a place to save the request and a process to finish it.
3. Give the developer one test that can disprove the design.

## How to Use

Work from the facts in the conversation. Ask only for missing facts that change the decision. Keep this a plan unless the user separately approves changes or a test run. Use synthetic examples. Never ask for customer records or credentials.

**If someone already tried to submit the job**, stop before proposing a retry. Suggest a read-only status check with the original request ID and owner. If the status is uncertain, report that uncertainty. A second submission can hide a lost request.

### Basic Usage

```text
Use the first-background-worker skill. Our November report takes 90 seconds and the route
times out in 10. The report must finish after the tab closes. We have no
queue. The API and a separate process can use the same PostgreSQL primary
but have no shared disk. Read the orders when the worker runs. Plan only.
```

Work down this list and stop at the first fit.

- Keep a queue that already meets the deadline and durability requirements.
- Keep short work in the request if cancellation is safe. If the tab can own the work and closing it can cancel the result, consider a Web Worker for browser-safe code and data.
- On one machine with a private, persistent local directory writable by both processes, a SQLite queue can work. A temporary directory on a serverless instance fails this check.
- Across machines, use a durable store both processes can reach. If the app already has PostgreSQL, the request row can be the queue. If the processes have no storage in common, identify what must persist before choosing a service.

### Advanced Usage

```text
Use the first-background-worker skill for its November example.
If the chooser is installed, check the plan once. Show the path and the
restart test. Do not install anything, open files or run the report.
```

If the user wants a second check and OpenCode V2 already offers `primitive_choose_worker`, call it once with the agreed facts. Use labels only. The example below assumes sensitive orders and a query that needs database access. Do not reuse these answers for a different job.

```json
{
  "existingQueueMeetsDeadline": false,
  "mayRunInRequest": false,
  "mayRunInBrowser": false,
  "sharedPrivateDisk": false,
  "calculation": "other",
  "jobSize": "unknown",
  "data": "sensitive"
}
```

Expect `database_queue`. If the only change is a suitable queue, `existingQueueMeetsDeadline` becomes `true` and the result is `existing_queue`. If the tool is absent, use the decision above. No installation is needed. A recommendation grants no permission to upload data or start a job.

## Example

**User** asks how to prove that a November report survives a restart.

**Output**

```text
Use the existing PostgreSQL primary and a separate worker.
Before returning 202, commit the owner, request ID and report month as
one pending row. Enforce uniqueness on (owner, request ID). Treat a
different month under that same key as a conflict.

In a disposable database, give shop-a two November orders worth 100
and 150 cents and one December order worth 500 cents. Give shop-b
one November order worth 800 cents. Pause the worker.
Save the November report once as shop-a/report-1. Close the client
and stop the API. Start the worker without passing it a request ID.
It must discover the row itself.

Restart the API. Read shop-a/report-1 before any retry. Expect one
finished report for two orders totalling 250 cents. Check that shop-b
cannot read it. A total of 750 includes December. A total of 1,050
includes the other shop. A report that appears only after a second
POST fails the restart test.
```

**Inspired by:** [Primitive Systems' first worker examples](https://github.com/primitivesystemsdev/examples/blob/26e55150799d4cc28ff22d24e3ad23490a224fd5/examples/first-worker-package/README.md#choose-a-worker-in-opencode).

## Tips

- Ask whether the report should reflect orders at request time or pickup time. For a fixed snapshot, save the approved inputs or an immutable reference.
- Count both completed records and attempts. A unique result can hide repeated execution. Check external effects separately.

## Common Use Cases

- CSV exports that should finish after sign-out.
- Month-end reports that read live orders.
- Invoices that must keep their original approved amounts.

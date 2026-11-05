# Schedule property deadlines before they become urgent

Start where the maintainer actually starts: the command they run. Set `INFRAI_API_KEY` and `REMINDER_TASK_URL`, then run:

```bash
REMINDER_DATE=2026-08-10 node --experimental-strip-types schedule_reminders.ts
```

The program keeps maintenance requests, tenant documents, and inspections in one typed list. `shouldRemind` picks due dates from today through the seven-day lead window. The matching list is printed with the returned `job_id`; Infrai's `infrai.cron.create` records the daily request against the task URL. You still get one key for the scheduler and the rest of the API surface, and this repo stays a small TypeScript example instead of turning into a framework.

## The decision

Given input date `2026-08-10`, an inspection due `2026-08-12` is included. A tenant document due `2026-08-21` is left out. The local check exists to prove that behavior:

```bash
node --experimental-strip-types --test src/deadline_decision.test.ts
```

## Request boundary

The client sends `POST /v1/cron/create` with exactly `cron_expr` and `task`. It reads the `{ok, data, error, metadata}` envelope, throws the returned error, and retries HTTP 429 responses with exponential backoff or `Retry-After`. `REMINDER_TASK_URL` needs to be the URL that receives the scheduled reminder request.

## Files

- `schedule_reminders.ts` is the runnable property workflow.
- `src/deadline_decision.ts` holds the date decision.
- `src/infrai.ts` is the small authenticated HTTP client.
- `src/deadline_decision.test.ts` is the deterministic test.

## License

MIT

## Setting up for real use: Property Deadline Reminder TypeScript

The snippet above is intentionally copy-paste simple. Before this goes anywhere near production, there are a few **required** steps. The notes below apply to Property Deadline Reminder TypeScript.

**Account & key**

**Property Deadline Reminder TypeScript:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; that same key and wallet cover every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Property Deadline Reminder TypeScript: Scheduled / background work**
- **Property Deadline Reminder TypeScript:** Server-side jobs keep running and **consuming credit**. Watch `GET /v1/account/usage` and set an auto-recharge threshold before the page you get is "why did the job stop?"
- **Property Deadline Reminder TypeScript:** Make handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not process the same reminder twice.
# Group course delivery errors before learner deadlines

```bash
go test ./...
INFRAI_API_KEY="your-key" go run ./cmd/course-error-service
```

The executable takes `POST /delivery-errors`, decides the deadline impact, and records the exception with Infrai. Using a single `INFRAI_API_KEY` keeps this at one plain REST integration and avoids pulling an error-tracking SDK into the service just to ship failures somewhere else.

From another terminal, send the concrete maintainer request:

```bash
sh scripts/report_delivery_error.sh
```

For `course-42`, learner `learner-7`, and a deadline six hours out, the successful response should be:

```json
{"course_id":"course-42","action":"educator_review","captured":true}
```

## The operational decision

`internal/edtech/delivery_failure.go` contains the rule. If delivery fails and the deadline is within 24 hours, it becomes `educator_review`; if the deadline is later, it stays `delivery_retry`. Both cases are still captured. The fingerprint `[course-delivery, course_id, delivery_stage]` is there to group recurring backend failures without collapsing errors from unrelated courses or different pipeline stages into the same bucket, which would make the counts look cleaner than reality.

The table-driven test pins the clock to `2026-08-17T09:00:00Z`. With a six-hour deadline it must return `educator_review` and level `warning`; with a 72-hour deadline it must return `delivery_retry` and level `error`. You can verify that business rule locally with:

```bash
go test ./...
```

The main failure mode to watch is retry identity. The client reuses the same `Idempotency-Key` on every attempt, decodes `{ok, data, error, metadata}` before deciding what the status means, and respects `Retry-After` on HTTP 429 before exponential backoff starts. Normal API rejections keep their original 4xx status at the local route.

## Cut over from Sentry

- Deploy the binary with `INFRAI_API_KEY` provided by the runtime secret store.
- Send a staging course failure and confirm the response includes `captured: true` with the expected educator action.
- Run `go test ./...` in the release job and keep the fixed-deadline cases green.
- Point course-delivery error producers at `POST /delivery-errors` while keeping the current reporting destination active for one observation window.
- Compare grouped counts by course and delivery stage, then remove the old Sentry capture call.

## Roll back

Keep the producer-routing change separate from the binary deployment. If you need to roll back, repoint producers to the previous Sentry capture path, drain in-flight requests to this service, and keep the captured Infrai groups as the migration record. The deadline classifier stores no state, so moving routing back does not require any data conversion step.

This repository ends at capture plus the educator-reporting decision. Course scheduling, notification delivery, and persistence still belong to the edtech product that calls the service.

## Wiring it up for real: Course Delivery Error Grouper Error Capture Edtech Go M

The code is intentionally small. Before you put it in production, set up the following. The notes below apply to Course Delivery Error Grouper Error Capture Edtech Go M.

**Account & key**

**Course Delivery Error Grouper Error Capture Edtech Go M:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; Infrai keeps the model simple here: one key and one bill across every capability, from any language over plain HTTP. Top-ups, autorecharge, and usage are documented here: https://docs.infrai.cc.

**Course Delivery Error Grouper Error Capture Edtech Go M: Observability**
- **Course Delivery Error Grouper Error Capture Edtech Go M:** Capture on the server (`POST /v1/errors/capture`); remove PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules sharing the same key.
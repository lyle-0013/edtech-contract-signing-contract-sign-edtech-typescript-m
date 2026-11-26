# Signed course contracts for a small edtech service

I built this as a migration slice from a DocuSign or in-house signer. The service accepts one course contract, signs its generated PDF on the server, stores that same signed document, and returns a short-lived download link. Infrai keeps both capabilities behind one key and one base URL, so the signing and storage paths stay in one small client.

## The decision in code

`POST /contracts` receives `courseId`, `learnerId`, `learnerDeadline`, `educatorEmail`, and `html`. zod rejects malformed bodies before any remote call. The response reports `open` or `overdue`, then includes the signed document link. The report line is deliberately plain: an educator can scan it without learning a new data model.

The API key is `INFRAI_API_KEY`. Signing also needs `INFRAI_CERT_PEM` and `INFRAI_KEY_PEM`. The pre-provisioned `edtech-contracts` bucket receives the signed PDF, and the service asks for a 900-second GET link. The same bucket and object key are used for storage and retrieval.

## Run the focused check

Install dependencies, then run:

```sh
npm test
```

The test sends a learner deadline before `2026-10-25T12:00:00.000Z` and expects `overdue` plus the exact educator report line `ts-101 / learner-7: overdue`.

## Run the service

```sh
INFRAI_API_KEY=... INFRAI_CERT_PEM=... INFRAI_KEY_PEM=... npm start
```

The `edtech-contracts` bucket must already exist. Send JSON to `http://localhost:3000/contracts`; the service returns HTTP 201 and the signed document link when the request is accepted.

## Cutover and rollback

1. Run the focused test and send one real course contract to the new endpoint.
2. Compare the educator report line and downloaded PDF with the incumbent output.
3. Route one course cohort to this service while keeping the incumbent contract record available.
4. Cut over the remaining cohorts after the signed link and deadline report are observed.

Rollback is a routing change: stop sending new contracts here, send them back to the incumbent, and keep the already-issued links available for their 15-minute lifetime. The service has no learner or course database; the caller remains the source of those records.

## What I kept out

There is no queue or reporting database in this example. It shows one observable workflow and leaves enrollment policy to the application that owns it. The Infrai call pattern is plain HTTP: decode the envelope before deciding how to report a rejection, and retry a rate response with backoff.

## License

MIT

## Going to production: Edtech Contract Signing Contract Sign Edtech Typescript M

Above is the happy path. The production checklist: The details below apply to Edtech Contract Signing Contract Sign Edtech Typescript M.

**Account & key**

**Edtech Contract Signing Contract Sign Edtech Typescript M:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Edtech Contract Signing Contract Sign Edtech Typescript M: Storage**
- **Edtech Contract Signing Contract Sign Edtech Typescript M:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Edtech Contract Signing Contract Sign Edtech Typescript M:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Edtech Contract Signing Contract Sign Edtech Typescript M: PDF**
- **Edtech Contract Signing Contract Sign Edtech Typescript M:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

# Backend

Filey uses Supabase Postgres, private Storage, and Deno Edge Functions for a shared file-browser demo. Every installation sends a shared API key; the backend selects the existing demo owner with `DEMO_USER_ID`. The API manages folders and file metadata; file bytes travel directly between the client and Storage through signed URLs.

Run commands from the Filey repository root. As of October 20, 2026, the backend is deployed to the dedicated [Filey Supabase project](https://supabase.com/dashboard/project/bgcdtyjffxtcrciyfewp) in `us-east-1`. Local and hosted backend checks passed; iOS device integration remains unverified.

## Hosted environment

| Setting | Value |
| --- | --- |
| Project reference | `bgcdtyjffxtcrciyfewp` |
| Supabase origin | `https://bgcdtyjffxtcrciyfewp.supabase.co` |
| Application API | `https://bgcdtyjffxtcrciyfewp.supabase.co/functions/v1/api/v1` |
| Functions | `api`, `cleanup-uploads` |
| Database migrations | `202610200001` through `202610200005` |
| Cleanup schedule | `filey-cleanup`, hourly at minute 0 (UTC) |

The demo account and nested sample folders, PNG, and PDF are provisioned. Public signup is disabled. Clients do not sign in or refresh sessions. The bucket enforces the API's 20,000,000-byte file limit. Deployment credentials are kept in the repository's Git-ignored `.env.hosted` and `.env.hosted-functions` files on the development machine; never publish their contents or include server credentials in the iOS target.

## Design and storage

| Component | Purpose |
| --- | --- |
| Existing Auth user record | Stable database owner only; no client sign-in |
| `api` Edge Function | Versioned HTTP routes, authorization, validation, and upload coordination |
| `folders` | Owner, parent folder, display name, and creation time |
| `files` | File metadata, immutable Storage key, upload state, and cleanup timestamps |
| `idempotency_requests` | Folder-creation payloads and resource IDs for safe retries |
| Private `files` bucket | Original photo and PDF bytes |
| `cleanup-uploads` Edge Function | Removes objects belonging to cancelled or expired uploads |
| `filey-cleanup` cron job | Invokes cleanup hourly using a credential stored in Vault |

A null `parent_id` represents the root. Parent relationships enforce matching ownership. Display names can repeat; UUIDs identify resources. Storage keys use `owner_id/file_id/original`, so names and folder hierarchy are independent of byte storage.

Application tables have row-level security enabled and direct `anon`/`authenticated` access revoked. The API uses the server credential and explicitly scopes reads and mutations to `DEMO_USER_ID`. Listings and public file reads return only ready files. `list_demo_items` is service-role-only. The private Storage bucket has no broad client policies; signed URLs grant access to individual objects.

The source is organized under `supabase/functions/api`, `supabase/functions/_shared`, `supabase/functions/cleanup-uploads`, and `supabase/migrations`. The full HTTP schema is in [`docs/openapi.yaml`](https://github.com/samyanez94/Filey/blob/main/docs/openapi.yaml). Shared-key source, client-plan updates, and error-handling cleanup are published in commit [`2c3c72e`](https://github.com/samyanez94/Filey/commit/2c3c72ebd47acc6fbd1fa73c613877fb6e3d3d65). Commit `2c3c72e`, including stream-error and non-JSON throttling fixes, is deployed to both hosted functions (version 6) and verified. This wiki is the backend setup and design reference.

## Shared API key

Filey follows Chirpy's shared-demo approach. Configure a random key of at least 32 characters as backend `FILEY_API_KEY` and app `FileyAPIKey`. Generate it with `openssl rand -hex 32`. Every application request includes:

```http
X-Filey-API-Key: <shared-demo-key>
Content-Type: application/json
```

No Supabase publishable key, bearer token, SDK, email/password, session restoration, or token refresh is needed by the iOS client. Missing or incorrect keys return 401 `unauthenticated`. The key grants access to the shared demo, not a personal account; embedded app credentials are extractable. Keep the Supabase service-role key and cleanup secret server-only. Do not send the Filey key with signed Storage transfers.

To rotate the key, replace `FILEY_API_KEY` in the private tooling/function env files, run `supabase secrets set --env-file .env.hosted-functions --project-ref bgcdtyjffxtcrciyfewp`, and update/rebuild the app. Old keys stop working; previously issued signed Storage URLs retain their own expiry. Restart the local runner after changing its key.

Both functions use `verify_jwt = false`: `api` validates `X-Filey-API-Key`, while `cleanup-uploads` requires a separate server-only bearer secret. A user JWT alone no longer grants application access. The existing Auth user is retained only to preserve database foreign keys and existing files. New owner provisioning generates a random unused password; clients never receive it.

## Run the backend locally

You need Docker Desktop, Supabase CLI, and Deno 2. Development was verified with CLI **2.115.0** and Deno **2.9.5**. The handlers use Fetch APIs without third-party runtime dependencies.

```sh
supabase start
cp .env.example .env.local
supabase status -o env
```

Copy the appropriate local keys from `supabase status` into `.env.local`. Do not overwrite an existing configured env file. The file is Git-ignored.

| Variable | Local value or purpose |
| --- | --- |
| `SUPABASE_URL` | `http://127.0.0.1:56321` |
| `PUBLIC_SUPABASE_URL` | Same host-accessible origin, used in signed URLs |
| `SUPABASE_ANON_KEY` | Integration tests only, for direct-access rejection checks |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only local service-role key or secret key |
| `DEMO_EMAIL` | Operator-only owner provisioning lookup |
| `FILEY_API_KEY` | Shared demo key, at least 32 random characters |
| `DEMO_USER_ID` | Account UUID printed by the provisioning command below |
| `CLEANUP_SECRET` | Random server-only credential of at least 32 characters |
| `FUNCTIONS_ORIGIN` | Omit normally; set only for the local Deno fallback |

Generate independent API and cleanup credentials with `openssl rand -hex 32`. Never paste real credentials into the wiki or commit them.

Provision the account:

```sh
deno run --env-file=.env.local --allow-env --allow-net scripts/seed-demo.ts --account
```

Copy the printed UUID into `DEMO_USER_ID`, then serve the functions in another terminal:

```sh
supabase functions serve --env-file .env.local
```

The CLI supplies its own internal `SUPABASE_*` values. Warnings about skipping those names from the env file are expected. `PUBLIC_SUPABASE_URL` keeps signed URLs accessible to the host client.

Seed sample content:

```sh
deno task seed
```

The seed creates two nested folders, a PNG, and a one-page PDF through the application API. Repeating it reuses the seeded resources. The local API origin is port **56321**, Postgres is **56322**, and Studio is **56323** when enabled.

For existing local databases, apply new migrations with `supabase migration up --local`. `supabase db reset` destroys local database data; it also requires re-provisioning the demo account and updating its configured UUID. Sample file seeding is an explicit script, not an automatic `db reset` step.

### Edge Runtime fallback

The installed CLI encountered `Module not found "file:///root/index.ts"` while starting its Edge Runtime. The same handlers can run in a host Deno process against real local Supabase services:

```sh
supabase start --exclude edge-runtime,studio,postgres-meta,realtime,imgproxy
deno run --env-file=.env.local --allow-env --allow-net scripts/serve-local.ts
```

Set `FUNCTIONS_ORIGIN=http://127.0.0.1:56325` in `.env.local` for seeding and integration tests. Application endpoints then use port **56325**; Auth and Storage remain on **56321**. The fallback has no hot reload, and this reduced stack does not start Studio. Remove the override when returning to the standard Edge Runtime.

## API reference

Paths below are relative to:

```text
Local:   http://127.0.0.1:56321/functions/v1/api/v1
Hosted:  https://<project-ref>.supabase.co/functions/v1/api/v1
Fallback:http://127.0.0.1:56325/functions/v1/api/v1
```

| Method | Path | Result |
| --- | --- | --- |
| `GET` | `/items` | Page of folders and ready files |
| `POST` | `/folders` | Created folder; **201**, or **200** on replay |
| `GET` | `/folders/{folderID}` | Folder metadata |
| `GET` | `/files/{fileID}` | Ready file metadata |
| `PUT` | `/uploads/{fileID}` | Begin or recover an upload; **201** or **200** |
| `GET` | `/uploads/{fileID}` | Upload state and expected metadata |
| `POST` | `/uploads/{fileID}/complete` | Verify and publish a file; **200** |
| `DELETE` | `/uploads/{fileID}` | Cancel an incomplete upload; **204**, empty body |
| `POST` | `/files/{fileID}/download-url` | Temporary signed download URL |

IDs are UUIDs. Timestamps are ISO 8601 UTC strings. JSON input rejects unknown fields and is limited to 8 KiB. File bytes are sent separately to Storage.

### Browse and pagination

`GET /items` lists root contents. Supply `parent_id=<folderUUID>` for a folder, with optional `limit` and `cursor`. The default limit is **50**, with a range of **1–100**.

```json
{
  "items": [
    {
      "id": "10000000-0000-4000-8000-000000000010",
      "kind": "folder",
      "parent_id": null,
      "name": "Interview Notes",
      "created_at": "2026-10-20T14:00:00Z"
    }
  ],
  "next_cursor": null
}
```

Folders contain `id`, `kind`, `parent_id`, `name`, and `created_at`. Files add `content_type` and `byte_count`. Only ready files appear in browsing and file-metadata responses.

Order is folders first, then lowercase name, then UUID. Send the opaque `next_cursor` unchanged with the same parent. Null marks the end. Pagination is not a snapshot: new items inserted before the current position appear after refreshing from the first page.

### Create a folder

Send an `Idempotency-Key` UUID header and JSON:

```json
{ "parent_id": null, "name": "Interview Notes" }
```

Names are trimmed and must contain **1–255 Unicode code points**. Slashes, backslashes, control characters, `.` and `..` are rejected. Omitted or null `parent_id` means root. Duplicate names are allowed.

Reusing the same key and normalized payload returns the original folder. Reusing the key with different inputs returns **409 `idempotency_conflict`**. Concurrent retries create one folder.

### Upload a file

Accepted MIME types are `image/jpeg`, `image/png`, `image/heic`, `image/heif`, and `application/pdf`. Files must contain **1–20,000,000 bytes**. Standard foreground uploads restart from the beginning after interruption; resumable uploads are outside the MVP.

**1. Prepare the upload.** Generate and persist a file UUID on the client, then send `PUT /uploads/{fileID}`:

```json
{
  "parent_id": null,
  "name": "Resume.pdf",
  "content_type": "application/pdf",
  "byte_count": 245760
}
```

The response includes `file_id`, `status`, expected metadata, and an `upload_target` when pending. If a previous transfer already stored the bytes, the server verifies and finalizes that object and returns `status: "ready"` with its `file` instead. Skip the byte-transfer step in that case; a size or MIME mismatch returns 422. A pending response includes this target:

```json
{
  "url": "<signed-storage-url>",
  "method": "PUT",
  "headers": {
    "Content-Type": "application/pdf",
    "x-upsert": "false",
    "Cache-Control": "max-age=3600"
  },
  "body_encoding": "raw",
  "expires_at": "<provider-expiry>"
}
```

**2. Transfer the bytes.** Send the raw local file body to the target URL using its returned method and headers. Do not Base64-encode it or embed it in JSON. The signed URL grants access to that Storage object; no privileged key is sent by the client. Overwriting is disabled.

**3. Complete the upload.** Call `POST /uploads/{fileID}/complete` without a body. The server checks object existence, byte count, and MIME metadata before marking it ready and returning the file record. Only then should the client show upload success.

MIME validation checks Storage metadata, not file contents or malware. Native preview parsers still need to handle corrupt or unsupported content.

### Upload state and retry behavior

Backend states are `pending`, `ready`, `cancelled`, and `expired`. Client progress states such as queued or transferring are device-owned.

| Situation | Behavior |
| --- | --- |
| Begin response or completion is lost | Repeat PUT with the same file UUID and metadata; existing bytes are verified and finalized without reuploading |
| Same UUID, different metadata | **409 `upload_conflict`** |
| Storage response is lost or says the object already exists | Attempt complete before uploading again |
| Object is not available at completion | **409 `upload_incomplete`**, retryable |
| Bytes are present but completion fails transiently | Retry complete without reuploading |
| Completion response is lost | Inspect upload status or repeat complete |
| Upload is already ready | Begin returns its file without a new target; repeated complete returns the same file |
| Signed target expires | Repeat begin for a fresh target if still pending |
| Size or MIME metadata differs | **422 `upload_validation_failed`**; upload is cancelled and scheduled for cleanup |
| User cancels | Stop the local transfer, then DELETE the upload; repeated cancellation succeeds |
| Completion wins a cancellation race | Cancellation returns **409 `already_completed`** |
| Upload was cancelled or expired | It cannot restart under the same UUID; create a new upload ID |

Postgres serializes completion, cancellation, and expiry transitions. Database metadata and Storage bytes are not one transaction; pending records and idempotent finalization handle that boundary.

### Preview and download

`POST /files/{fileID}/download-url` has no body and returns:

```json
{
  "url": "<signed-storage-url>",
  "expires_at": "<timestamp>",
  "content_type": "application/pdf",
  "byte_count": 245760
}
```

The URL permits a GET for **15 minutes**. Preview and offline download share this endpoint. Save the file ID, not the signed URL; request a new URL when retrying after expiry. Responses use `Cache-Control: no-store`.

Preview caching, download progress, the offline file index, and removing local copies belong to the iOS client. Removing a download does not delete the remote file. Remote deletion is not part of the MVP.

### Errors

API errors include an `X-Request-ID` header and this body:

```json
{
  "error": {
    "code": "file_too_large",
    "message": "The maximum file size is 20 MB.",
    "retryable": false
  },
  "request_id": "<uuid>"
}
```

| Status | Codes or meaning |
| --- | --- |
| 400 | `invalid_request`, `invalid_name`, `invalid_cursor` |
| 401 | `unauthenticated` — missing or invalid shared API key |
| 404 | `not_found` — unavailable resource or unmatched route/method |
| 409 | `idempotency_conflict`, `upload_conflict`, `upload_incomplete`, `already_completed`, `upload_cancelled`, `upload_expired` |
| 413 | `file_too_large`, `request_too_large` |
| 415 | `unsupported_type` — unsupported MIME or expected JSON content type |
| 422 | `upload_validation_failed` |
| 429 | `rate_limited`, with `Retry-After` |
| 500 | `internal_error` |
| 503 | `temporarily_unavailable` |

Resources outside the configured demo owner's scope return 404. On 401, check the configured API key; there is no session to refresh. Use bounded backoff for transient failures. Gateway responses and direct Storage errors may differ from this JSON envelope. The MVP does not implement a custom per-user upload quota; 429 reflects upstream throttling.

## Try the API

Set `FILEY_API_KEY` to the shared demo key. Do not use the service-role key. These examples need `curl` and `uuidgen`:

```sh
FILEY_API=http://127.0.0.1:56321/functions/v1/api/v1
# Use port 56325 above for the local Deno fallback.

curl --fail-with-body "$FILEY_API/items?limit=50" \
  -H "X-Filey-API-Key: $FILEY_API_KEY"

curl --fail-with-body -X POST "$FILEY_API/folders" \
  -H "X-Filey-API-Key: $FILEY_API_KEY" \
  -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"parent_id":null,"name":"Interview Notes"}'
```

Preserve the idempotency key when retrying a particular folder request; generating a new key creates another folder.

## Cleanup and operations

Install the hourly schedule after the cleanup function is running:

```sh
CLEANUP_API_URL=http://host.docker.internal:56321 \
  deno run --env-file=.env.local --allow-env --allow-net scripts/configure-cleanup.ts
```

Use port **56325** for the Deno fallback. On hosted Supabase, omit `CLEANUP_API_URL` to use the project origin. The job is named `filey-cleanup`; its credential is stored in Vault as `filey_cleanup_secret`. The cleanup function accepts only POST with `Authorization: Bearer <CLEANUP_SECRET>` and is not a client endpoint.

Pending uploads expire after **24 hours without activity**. Cleanup waits until issued upload capabilities expire, plus a **15-minute grace period**. Before signing, issuance reserves a conservative three-hour window to cover a successful Storage call whose response is lost; the returned target reports its actual provider expiry.

Cancellation does not revoke an already issued signed URL. Terminal database records remain as tombstones, and cleanup periodically rechecks them to remove late writes. It deletes bytes through the Storage API and never transitions cancelled or expired files back to ready. Each cleanup batch atomically claims up to 100 entries with a 15-minute lease, so overlapping workers do not immediately select the same records. Failed removals become eligible after the lease; later batches can advance past them. Successful entries are rechecked after an hour.

Inspect `cron.job_run_details`, `net._http_response`, and Edge Function logs. A successful cron statement means the HTTP request was queued; inspect the HTTP result too. API logs contain request IDs, route, method, status, and duration, without credentials, signed URLs, or file contents.

### Reset the demo

Stop client traffic first. Reset removes the demo's remote files, folders, and idempotency records, while preserving its Auth account. It refuses while upload capabilities may still be active and requires the exact target host:

```sh
deno task reset --confirm-project 127.0.0.1:56321
deno task seed
```

## Run the backend tests

```sh
deno task check
deno task test
deno task test:integration
deno fmt --check deno.json scripts supabase/functions supabase/tests/*.ts
deno lint scripts supabase/functions supabase/tests

docker exec -i supabase_db_Filey psql -U postgres -d postgres \
  -v ON_ERROR_STOP=1 < supabase/tests/database.sql
```

Integration tests require the configured demo account and a running local backend. They reject non-local targets, create isolated fixtures, and remove those fixtures afterward. SQL assertions run inside a transaction and roll back.

Local verification passed **eleven unit tests**, **ten integration scenarios**, database assertions, type checking, and lint. Scenarios cover authentication, permission bypass attempts, duplicate-name pagination, idempotency, signed uploads without overwrite, completion recovery (including begin retries after bytes arrived), validation, cancellation races, and late-upload cleanup. Database assertions also verify cleanup leases allow subsequent batches to progress. Regression coverage includes interrupted upstream response streams and non-JSON rate-limit responses; tooling also handles empty cancellation responses and bounds HTTP requests with timeouts. Repeated seeding succeeded, and a cleanup invocation from Postgres returned HTTP 200. Local handler integration used the Deno fallback.

Hosted Edge Runtime verification after deploying commit `2c3c72e` on October 20, 2026 passed shared-key authorization and rejected missing/invalid keys and bearer-only access, nested folder browsing and cursor pagination, signed PNG/PDF upload and completion, signed downloads with byte-count and file-signature checks, completion replay, pending-file invisibility, incomplete-upload rejection, cancellation, and direct-write rejection. Cleanup accepted its server credential and rejected anonymous callers. Database assertions passed transactionally. The installed cron command was executed from Postgres and returned HTTP 200 with zero cleanup failures. All five migrations are present, and both functions report ACTIVE. Upstream disconnect and non-JSON rate-limit scenarios were tested with local regression tests rather than induced on the hosted service. iOS preview rendering and device integration remain unverified.

## Deploy the backend

Use a dedicated Supabase development project and keep public signup disabled. Client session settings are not part of the Filey API contract.

CLI 2.115.0 applied API and Auth settings with `supabase config push`, but its Storage update failed with a paid vector-bucket feature error. The hosted deployment instead applied only `{"fileSizeLimit":20971520}` using [PATCH project Storage config](https://supabase.com/docs/reference/api/v1-update-storage-config). This global ceiling is slightly above the bucket/API limit of 20,000,000 bytes. No paid Storage features are required.

```sh
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
```

The Git-ignored `.env.hosted` is for operator tooling, not the iOS app. Keep these variables:

| Variable | Purpose |
| --- | --- |
| `SUPABASE_URL` | Hosted project origin for scripts |
| `SUPABASE_SERVICE_ROLE_KEY` | Server credential for provisioning, reset, and cleanup configuration |
| `SUPABASE_DB_PASSWORD` | CLI database operations; explicitly load/export it when using the CLI |
| `FILEY_API_KEY` | Shared-key application requests and seeding |
| `DEMO_USER_ID` | Existing demo owner UUID, also used by reset tooling |
| `CLEANUP_SECRET` | Configures the scheduled cleanup credential |
| `DEMO_EMAIL` | Operator-only provisioning lookup; not used by ordinary API requests |

`DEMO_PASSWORD` and `SUPABASE_ANON_KEY` are not needed by hosted tooling. `PUBLIC_SUPABASE_URL` is also omitted from `.env.hosted`: tooling uses `SUPABASE_URL` directly. The local `.env.local` still uses an anon/public key for integration permission checks and a public URL override for Docker networking.

For a new project, provision the owner record with `scripts/seed-demo.ts --account`, and record its UUID. The script generates an unused random password; no demo password belongs in the client configuration.

The iOS app needs only the application API base URL (`SUPABASE_URL` plus `/functions/v1/api/v1`) and the shared `FILEY_API_KEY`. Never bundle the operator env file with the app.

Keep a separate private `.env.hosted-functions` file containing only `DEMO_USER_ID`, `FILEY_API_KEY`, `CLEANUP_SECRET`, and `PUBLIC_SUPABASE_URL` for the hosted project. `PUBLIC_SUPABASE_URL` remains explicitly configured in this function-secrets file for signed URLs, independently of the tooling file. Supabase supplies its reserved URL and key variables inside the functions; do not upload local `SUPABASE_*` values or the local `FUNCTIONS_ORIGIN` override.

```sh
supabase secrets set --env-file path/to/hosted-function-secrets.env
supabase functions deploy api cleanup-uploads --use-api
```

Apply migrations before deploying. With the hosted tooling env file, seed through the API and configure the cleanup schedule:

```sh
deno run --env-file=path/to/hosted-tooling.env --allow-env --allow-net scripts/seed-demo.ts
deno run --env-file=path/to/hosted-tooling.env --allow-env --allow-net scripts/configure-cleanup.ts
```

Verify shared-key access, upload and preview/download of a photo and PDF, and the cleanup HTTP result. Automated integration tests intentionally accept local targets only.

## MVP boundaries

The backend supports one shared account, nested folders, folder creation, photo/PDF uploads, and signed downloads. Sharing, multiple-user UI, rename/move, remote deletion, search, batch import, resumable uploads, and offline synchronization are outside this version. Offline access and transfer progress remain client responsibilities.

### Upgrade from session authentication

Apply migration `202610200005_shared_api_key.sql`, configure `FILEY_API_KEY`, and deploy the functions together during a quiet window. The migration preserves all content, revokes direct table reads and the old client listing RPC, and adds a service-only listing with explicit owner filtering. Old bearer-only clients receive 401 after deployment. Existing demo owner IDs and Storage paths remain unchanged. No data reset is required.

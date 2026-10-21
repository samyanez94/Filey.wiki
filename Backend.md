# Backend

Filey uses Supabase Postgres, private Storage, and two Deno Edge Functions. All clients
share one demo owner selected by `DEMO_USER_ID`. The API handles metadata; file bytes
travel directly between the app and Storage using signed URLs.

Run commands from the repository root. The hosted API is:

```text
https://bgcdtyjffxtcrciyfewp.supabase.co/functions/v1/api/v1
```

## Design and storage

| Component | Purpose |
| --- | --- |
| `folders` | Names and parent relationships; a null parent represents root |
| `files` | File metadata, Storage key, lifecycle state, and cleanup timestamps |
| `idempotency_requests` | Folder creation retries without duplicate resources |
| Private `files` bucket | Photo and PDF bytes |
| `api` | Shared-key validation and application routes |
| `cleanup-uploads` | Removes bytes for cancelled, expired, and deleted files |

UUIDs identify items; display names can repeat. Storage keys use
`owner_id/file_id/original`, independently of display names and folder hierarchy.
Direct client access to application tables is revoked. Only the server uses privileged
credentials, and all application operations are scoped to the configured demo owner.

## Shared API key

Application requests require `X-Filey-API-Key`. Generate a dedicated key with
`openssl rand -hex 32`; configure it as backend `FILEY_API_KEY` and app `FileyAPIKey`
([app setup](Development#run-the-app)). Missing or incorrect keys return `401`.

This is access to a shared demo, not individual user authentication. There is no
client login, token refresh, or Supabase SDK requirement. Keep env files private and
server credentials out of the app. Signed Storage requests use their supplied URL
and headers, without the Filey key.

Both functions disable gateway JWT verification: `api` checks the shared key, while
`cleanup-uploads` checks a separate server-only bearer secret. To rotate the shared
key, update function secrets, tooling env files, and the app plist, then rebuild.

## Run the backend locally

You need Docker, the Supabase CLI, and Deno 2.

```sh
supabase start
cp .env.example .env.local
supabase status -o env
```

Copy the local service-role and anon keys into `.env.local`. Generate separate
`FILEY_API_KEY` and `CLEANUP_SECRET` values of at least 32 characters. Keep the local
URL settings from the example. The anon key is used only by integration permission
tests; `DEMO_EMAIL` is used only to provision the database owner.
Do not overwrite an existing configured env file.

```sh
deno run --env-file=.env.local --allow-env --allow-net scripts/seed-demo.ts --account
```

Copy the printed UUID into `DEMO_USER_ID`, then start the functions in another terminal:

```sh
supabase functions serve --env-file .env.local
```

Seed the demo after the functions are running:

```sh
deno task seed
```

The seed contains six folders and eleven real PDF/JPEG files. It validates bundled
assets before uploading and reuses stable IDs. It does not erase user content or
restore deleted seed files; deleted upload IDs cannot be reused. See the
[asset guide](https://github.com/samyanez94/Filey/blob/main/scripts/seed-assets/README.md)
for the manifest and photo credits.

For an existing local database, apply new migrations with `supabase migration up --local`.
Avoid `db reset` unless you intend to erase local data and reprovision the owner.

If the CLI Edge Runtime fails to start, use `scripts/serve-local.ts` with
`deno run --env-file=.env.local --allow-env --allow-net scripts/serve-local.ts`.
Set `FUNCTIONS_ORIGIN=http://127.0.0.1:56325` in `.env.local` for tooling and use
that port in the app's API base. Auth and Storage remain on port `56321`.

## API reference

Paths are relative to `/functions/v1/api/v1` on the Supabase origin.
The [OpenAPI specification](https://github.com/samyanez94/Filey/blob/main/docs/openapi.yaml)
is the full request/response contract.

| Method | Path | Result |
| --- | --- | --- |
| `GET` | `/items` | Page of folders and ready files |
| `POST` | `/folders` | Create folder; `201`, or `200` on retry |
| `GET` | `/folders/{id}` | Folder metadata |
| `GET` | `/files/{id}` | Ready file metadata |
| `DELETE` | `/files/{id}` | Delete a ready file; `204` |
| `PUT` | `/uploads/{id}` | Begin or recover an upload |
| `GET` | `/uploads/{id}` | Upload state |
| `POST` | `/uploads/{id}/complete` | Verify and publish an upload |
| `DELETE` | `/uploads/{id}` | Cancel an unfinished upload; `204` |
| `POST` | `/files/{id}/download-url` | Signed download URL, valid for 15 minutes |

### Browsing and folder creation

`GET /items` lists root contents. Add `parent_id` for a folder and return `next_cursor`
as `cursor` to continue. Pages default to 50 items, with a maximum of 100. Results
sort folders first, then lowercase name and UUID. Pagination is not a snapshot;
refresh to see new items before the current cursor.

Creating a folder takes `{ "parent_id": null, "name": "Documents" }` and an
`Idempotency-Key` UUID header. Reuse the same key and payload on retry. Names contain
1–255 Unicode code points after trimming; separators, control characters, `.` and
`..` are rejected. Duplicate display names are allowed.

### Uploads and previews

1. Generate a file UUID and call `PUT /uploads/{id}` with `parent_id`, `name`,
   `content_type`, and `byte_count`.
2. Send raw file bytes to the returned `upload_target`, using its method and headers.
3. Call `POST /uploads/{id}/complete`. Only ready files appear in listings.

Reuse the UUID and metadata on retry. If bytes already arrived, begin can verify
and finalize them, returning a ready file without another transfer. Cancelled,
expired, and deleted IDs cannot restart. Files must contain 1–20,000,000 bytes;
the backend accepts JPEG, PNG, HEIC, HEIF, and PDF MIME types. Completion checks
stored size and MIME metadata, not the contents of the file.

Previews request a fresh download URL, then download directly from Storage. Signed
URLs expire; file UUIDs are the stable identifiers. Local preview files and export
are the client's responsibility.

### Deletion and cleanup

Deleting a ready file marks it `deleted` immediately. Listing, metadata, and new
download URL requests no longer expose it. Repeated deletion returns `204`; unknown
IDs return `404`, and unfinished uploads return `409`. There is no folder deletion
or restore endpoint.

The hourly cleanup job removes stored bytes after outstanding upload URLs expire,
plus a 15-minute grace period. Pending uploads expire after 24 hours without activity.
Failed cleanup attempts remain retryable. Database deletion records prevent upload
ID reuse; downloaded copies are unaffected, and existing signed download URLs may
work until expiry or storage cleanup. See [file deletion details](https://github.com/samyanez94/Filey/blob/main/docs/file-deletion.md).

### Errors

Application errors return `{ error: { code, message, retryable }, request_id }`
and an `X-Request-ID` header. Common statuses are `400` for input, `401` for the key,
`404` for unavailable resources, `409` for lifecycle conflicts, and `503` for upstream
failures. Storage and gateway errors may use a different format. The OpenAPI spec
lists all codes.

## Tests

```sh
deno task check
deno task test
deno task test:integration
supabase db query --local --file supabase/tests/database.sql
```

Unit tests use fake transport. Integration tests require a configured, running local
stack and reject hosted targets. SQL assertions roll back their fixtures.

## Deployment

Apply migrations before deploying both functions:

```sh
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
supabase secrets set --env-file .env.hosted-functions
supabase functions deploy api cleanup-uploads --use-api
```

Keep `.env.hosted-functions` private. It contains `DEMO_USER_ID`, `FILEY_API_KEY`,
`CLEANUP_SECRET`, and `PUBLIC_SUPABASE_URL` (the hosted origin). Supabase supplies
its reserved URL and server-key variables inside deployed functions.

Operator tooling uses a separate private `.env.hosted` with `SUPABASE_URL`,
`SUPABASE_SERVICE_ROLE_KEY`, `FILEY_API_KEY`, `DEMO_USER_ID`, `CLEANUP_SECRET`, and
`DEMO_EMAIL` for owner provisioning. Database CLI operations may also need
`SUPABASE_DB_PASSWORD`, loaded explicitly into the shell. None of these files
belongs in the app bundle. For a new project, provision the owner with the account
command above using `.env.hosted`, then set its UUID in tooling and function secrets.

Seed a fresh hosted demo and install the hourly cleanup schedule:

```sh
deno run --env-file=.env.hosted --allow-env --allow-net --allow-read=scripts/seed-assets scripts/seed-demo.ts
deno run --env-file=.env.hosted --allow-env --allow-net scripts/configure-cleanup.ts
```

For local scheduled cleanup, run the second command with `.env.local` and
`CLEANUP_API_URL=http://host.docker.internal:56321` (port `56325` for the Deno fallback).
The schedule stores its credential in Vault. Check Edge Function logs and the
scheduled HTTP result when diagnosing cleanup; a queued cron request alone does
not confirm that the worker succeeded.

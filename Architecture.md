# Architecture

Filey uses SwiftUI and Observation for the app, an injected URLSession client for
API calls, and Supabase Postgres and private Storage behind Edge Functions.

## Request flow

```mermaid
flowchart TD
    View["FolderView"] --> Model["FolderViewModel"]
    Model --> Client["FileyClient + URLSession"]
    Client --> API["api Edge Function"]
    API --> DB["Postgres metadata and lifecycle"]
    API --> Signed["Signed Storage URLs"]
    Signed --> Client
    Client --> Storage["Private Storage: upload bytes"]
    Model --> Preview["PreviewDownloader: download bytes"]
    Preview --> Storage
    Preview --> QuickLook["Temporary file → Quick Look"]
```

`FileyApp` creates a client using `AppConfiguration`. `ContentView` owns a
`NavigationStack` and supplies the same service to root and nested folder screens.
Each `FolderView` owns its own observable `FolderViewModel` through `@State`.

## Screen state

| Piece | Responsibility |
| --- | --- |
| `FolderView` | Toolbar, pickers, alerts, and Quick Look presentation |
| `FolderContentsView` | List, navigation links, swipe actions, and pagination footer |
| `FileItemRow` | File/folder appearance and inline activity indicator |
| `FolderViewModel` | Listing, pagination, preview selection, import/upload, deletion, and folder creation |
| `FolderLocation` | Navigation destination: folder UUID and name; nil UUID means root |

The screen model runs on the main actor. Listing state is separate from preview,
upload, creation, and deletion state. Returning to an already loaded folder does
not fetch it again. Explicit refresh starts at the first page and replaces listing
state; a failed refresh shows the loading error screen.

A visible pagination footer requests the next cursor. The model prevents overlapping
page requests, deduplicates items by UUID, and rejects a repeated cursor. Request IDs
keep old loads from replacing newer results. Successfully deleted IDs are excluded
from later responses so an in-flight page cannot restore a deleted row.

Folder creation preserves the request ID for retries with the same trimmed name.
Changing the name creates a new request. Successful creation refreshes the listing;
failed creation keeps the draft and existing list.

## Networking and file handling

`FileyServicing` is the screen's API boundary. `FileyClient` adds
`X-Filey-API-Key`, encodes request bodies, decodes responses, and preserves HTTP
status/request IDs in errors. It uses a separate request for signed Storage transfers,
without the Filey key. Tests inject fake services or a URLSession with `MockURLProtocol`.

`PDFImporter` coordinates access to a selected file and copies it into temporary
storage. `PhotoImporter` creates an orientation-correct JPEG. Both stage work with
`@concurrent` so file preparation runs off the main actor. `PendingUpload` carries
the stable UUID, metadata, and local URL through upload retries.

Uploads begin through the API, send raw bytes directly to Storage, then call the
completion endpoint. A retry can recover an upload that already reached Storage.
The model retains failed uploads in memory and removes the staged copy after success.

For previews, the model obtains a fresh signed URL and asks `PreviewDownloader` to
download it, check the byte count, and give the local copy a suitable extension.
Quick Look handles presentation and system sharing. Dismissing or replacing the
preview removes its temporary copy; late or cancelled preview results are discarded.

## Code and tests

- [Features/Browser](https://github.com/samyanez94/Filey/tree/main/Filey/Features/Browser) — folder UI and state.
- [Import](https://github.com/samyanez94/Filey/tree/main/Filey/Import) — PDF/photo preparation and staged uploads.
- [Networking](https://github.com/samyanez94/Filey/tree/main/Filey/Networking) — API client, download service, errors, and response models.
- [Models](https://github.com/samyanez94/Filey/tree/main/Filey/Models) — file items and pages.
- [FileyTests](https://github.com/samyanez94/Filey/tree/main/FileyTests) — Swift Testing and fake services.
- [supabase](https://github.com/samyanez94/Filey/tree/main/supabase) — backend functions, migrations, and tests.

See [Development](Development) for app checks and [Backend](Backend) for the server contract.

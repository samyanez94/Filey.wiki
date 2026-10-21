# App Overview

Filey opens one shared demo drive. Everyone uses the same folders and files, with
no signup or login screen. The seed includes six folders and eleven real files:
seven PDFs and four photos, including nested folders and an empty Inbox.

## Features

| Feature | How it works |
| --- | --- |
| Browse | Navigate root and nested folders; see filenames and file sizes |
| Pagination | Scroll to the bottom to load another page automatically |
| Refresh | Use the toolbar refresh button to reload a folder |
| Create folders | Choose **Add → New Folder**, enter a name, and create |
| Import PDFs | Choose **Add → Import PDF** and select one file from Files |
| Import photos | Choose **Add → Choose Photo** and select one image |
| Preview | Tap a file to download a temporary copy and open Quick Look |
| Share / export | Use the system actions built into Quick Look |
| Delete files | Swipe a file row, choose **Delete**, and confirm |

Loading and empty states live in the folder screen. Initial load failures offer
**Try Again**; pagination failures keep the existing rows and offer **Retry**.
Previews and deletion show progress in the affected file row, with alerts on failure.
The Add toolbar shows activity while preparing/uploading a file or creating a folder.

A successful upload or folder creation refreshes the folder. Failed uploads retain
the staged file and expose **Retry Upload**. Folder creation retries reuse the request
ID for the same name. Deletion removes a row only after the server confirms success.
Other devices see shared changes when they refresh.

## Current limits

- Requires **iOS 27 or later** according to the current project settings.
- Imports one file at a time, up to **20,000,000 bytes** after preparation.
- Photos become still JPEGs, at most **2,560 pixels** on the longest side. Original
  metadata and Live Photo motion are not preserved.
- Folder names are trimmed; the backend validates names and permits duplicates.
- Loaded lists and retry state are held in memory. There is no persistent offline
  library, transfer recovery after relaunch, or background/resumable upload support.
- Upload cancellation and byte-by-byte progress are not exposed in the app.
- Renaming, moving, folder deletion, search, and individual accounts are outside
  the current implementation. File deletion has no Trash or restore action.

The shared API key grants access to disposable demo content, not a personal account.
See [Development](Development) to run the app and [Backend](Backend) for the API.

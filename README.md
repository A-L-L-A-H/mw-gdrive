# mw-gdrive — Shared Google Drive Client

A standalone Go module that provides Google Drive API client with OAuth2 support for the MoonWitness fleet.

## What it does

Provides the shared Google Drive adapter used by `mw-echo` and `mw-lab`. It is a library, not a long-running service, so it has no port or HTTP health endpoint.

## Quick start

```bash
go build ./...
go test -count=1 ./...
```

## Verify

```bash
go build ./...
go test -count=1 ./...
```

## Features

- **OAuth2** — Refresh token flow for long-lived access (no user interaction after initial consent)
- **Upload/Download/Delete** — Full file operations with multipart upload support
- **Quota tracking** — Fetch account quota and usage
- **Root folder management** — Auto-create/find root folder
- **Thread-safe** — Concurrent access with cached access tokens

## Installation

```bash
go get github.com/A-L-L-A-H/mw-gdrive
```

## Usage

```go
package main

import (
	"context"
	"fmt"
	"github.com/A-L-L-A-H/mw-gdrive"
)

func main() {
	cfg := mw_gdrive.GDriveConfig{
		ClientID:     "your-client-id",
		ClientSecret: "your-client-secret",
		RefreshToken: "your-refresh-token",
		RootFolder:   "my-app-folder",
	}

	client := mw_gdrive.NewGDriveClient(cfg)

	ctx := context.Background()

	// Upload
	fileID, err := client.Upload(ctx, "hello.txt", "text/plain", []byte("hello world"))
	if err != nil {
		panic(err)
	}
	fmt.Println("Uploaded:", fileID)

	// Download
	reader, size, err := client.Download(ctx, fileID)
	if err != nil {
		panic(err)
	}
	defer reader.Close()
	// ... read from reader

	// Quota
	quota, err := client.FetchQuota(ctx)
	if err != nil {
		panic(err)
	}
	fmt.Printf("Quota: %d / %d bytes\n", quota.UsedBytes, quota.LimitBytes)
}
```

## OAuth2 Setup

1. Create a project in Google Cloud Console
2. Enable **Google Drive API**
3. Create **OAuth 2.0 Client ID** (Desktop app)
4. Configure **Consent Screen** with scope: `https://www.googleapis.com/auth/drive.file`
5. Run initial OAuth flow to get refresh token:

```bash
# Or use the provided helper in mw-echo:
# POST /api/providers/gdrive/oauth/start with {clientId, clientSecret, name}
```

## Configuration

| Field | Required | Description |
|-------|----------|-------------|
| `ClientID` | ✅ | OAuth 2.0 Client ID |
| `ClientSecret` | ✅ | OAuth 2.0 Client Secret |
| `RefreshToken` | ✅ | Long-lived refresh token |
| `RootFolder` | ❌ | Drive folder name (default: `mw-echo`) |
| `TokenURL` | ❌ | Custom token endpoint |
| `APIBase` | ❌ | Custom Drive API base |
| `UploadBase` | ❌ | Custom upload endpoint |

## Shared Across Fleet

This module is used by:
- **mw-echo** — 9Drive multi-account storage pool (primary LFS backend)
- **mw-lab** — Git LFS backend for Git Smart HTTP
- Future services can import without duplication

## Build

```bash
go build ./...
```

## Tests

```bash
go test -count=1 ./...
```

## Notes

Integration tests require real Google credentials via environment variables:
- `MW_GDRIVE_CLIENT_ID`
- `MW_GDRIVE_CLIENT_SECRET`
- `MW_GDRIVE_REFRESH_TOKEN`

Normal build and unit verification remain credential-free.
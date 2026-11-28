# Contributing to mw-gdrive

`mw-gdrive` is a shared Go library used by `mw-echo` and `mw-lab`.

## Quick start

Work on the canonical development branch policy recorded in the workspace manifest. Keep credentials out of the repository and run:

```bash
go build ./...
go test -count=1 ./...
```

## Commit convention

Use Conventional Commits. Keep each change atomic and limited to the files owned by the task.

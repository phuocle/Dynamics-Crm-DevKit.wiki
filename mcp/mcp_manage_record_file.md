## Summary

| Field | Value |
|---|---|
| Tool name | `manage_record_file` |
| MCP title | `Manage file and image columns` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRecordFileTool.cs` |
| Estimated token count | `~803 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Manage Dataverse File and Image column data. Actions: 'info' (read-only) | 'upload', 'download', 'delete' (upload/delete are mutations).
- Upload always uses the SDK block protocol (4 MB blocks) — works for any size up to the column limit
- Image columns: only gif/jpeg/tiff/bmp/png; download returns the thumbnail by default, use full_size=true for the full-sized image (requires CanStoreFullImage)
- execute_webapi BLOCKS file/image endpoints (/$value, block-protocol actions, chunked PATCH) — always use this tool instead

WHEN TO USE:
- Inspect a file/image column value (file id, name, size, column limits)
- Upload a file from a local path, an http(s) URL (auto-downloaded), or base64 (< 1 MB)
- Download a file or image to local disk (.devkit/manage_record_file/{entity}/{record}/)
- Clear a file/image column value without deleting the record

RELATED TOOLS:
- get_tables → find File/Image columns of a table
- manage_record / search_records → find record_id
- manage_column → create file/image columns or raise MaxSizeInKB
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'info', 'upload', 'download', 'delete'. |
| `entity_name` | `string` | No | `""` | Table Display or logical name (Display Name resolved first). Required. |
| `column_name` | `string` | No | `""` | File/Image column Display or logical name (Display Name resolved first). Required. |
| `record_id` | `string` | No | `""` | GUID of the record. Required. |
| `file_path` | `string` | No | `""` | upload: local file path or http(s) URL (auto-downloaded). Relative paths resolve against the workspace folder (auto-resolved from MCP roots or server cwd). |
| `content_base64` | `string` | No | `""` | upload alternative: base64 content, files < 1 MB only. Requires file_name. |
| `file_name` | `string` | No | `""` | upload: override file name. Required with content_base64; default = name from path/URL. |
| `full_size` | `boolean` | No | `false` | download: image columns only. true = full-sized image (requires CanStoreFullImage); false = thumbnail. Default false. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'info', 'upload', 'download', 'delete'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Table Display or logical name (Display Name resolved first). Required.",
      "type": "string",
      "default": ""
    },
    "column_name": {
      "description": "File/Image column Display or logical name (Display Name resolved first). Required.",
      "type": "string",
      "default": ""
    },
    "record_id": {
      "description": "GUID of the record. Required.",
      "type": "string",
      "default": ""
    },
    "file_path": {
      "description": "upload: local file path or http(s) URL (auto-downloaded). Relative paths resolve against the workspace folder (auto-resolved from MCP roots or server cwd).",
      "type": "string",
      "default": ""
    },
    "content_base64": {
      "description": "upload alternative: base64 content, files < 1 MB only. Requires file_name.",
      "type": "string",
      "default": ""
    },
    "file_name": {
      "description": "upload: override file name. Required with content_base64; default = name from path/URL.",
      "type": "string",
      "default": ""
    },
    "full_size": {
      "description": "download: image columns only. true = full-sized image (requires CanStoreFullImage); false = thumbnail. Default false.",
      "type": "boolean",
      "default": false
    }
  }
}
```

## Related MCP Resources

```text
This tool does not require any MCP resources.
```

## When To Use

- Inspect a file or image column value first with `info` — get the file id, name, size, column type, MaxSizeInKB, and (for images) CanStoreFullImage/IsPrimaryImage before uploading or downloading.
- Upload a document or image to a File/Image column from a local path, straight from an http(s) URL, or from base64 content for small files.
- Download a stored file or image to local disk — thumbnails by default for image columns, the full-sized image with `full_size=true` when the column stores it.
- Clear a file/image column value without touching the rest of the record (`delete` acts on the column value, never the record).
- Verify the sha256 of a downloaded file and where it was saved (`savedPath` under `.devkit/manage_record_file/`).

## Notes

- `upload` and `delete` are mutations; `delete` clears the column value only — the record itself is never deleted.
- Upload accepts exactly one source: `file_path` (local path or http(s) URL, auto-downloaded) or `content_base64` (< 1 MB, which requires `file_name`); passing both or neither is an error.
- Image columns accept only gif/jpeg/tiff/bmp/png extensions, and the column's `MaxSizeInKB` limit is enforced client-side (oversized uploads without CanStoreFullImage would fail on the platform with ProcessImageFailure 0x80072553).
- Downloads always go through the SDK block protocol; `full_size=true` on an image column without CanStoreFullImage returns an error telling you to download the thumbnail instead.
- Dry-run mode: upload/download/delete return a `[DryRun]` summary with `status: "not_executed"` (download also reports the computed sha256) without writing or transferring anything.
- Table and column names resolve Display Name first; a column that is not File/Image type returns an error with a hint to check `get_tables`.
- Use this tool instead of `execute_webapi` — file/image endpoints (/$value, block-protocol actions, chunked PATCH) are blocked there.

## Example

```json
{
  "action": "upload",
  "entity_name": "all_testfile",
  "column_name": "all_devkitfile",
  "record_id": "4ad27e1c-829f-f111-aaac-70a8a59cb6e9",
  "file_path": "docs/contract.pdf"
}
```

## Output

Success returns structured JSON (`ManageRecordFileResult`) with a `[Success]`-prefixed `summary` line plus `action`, `entityName`, `recordId`, `columnName`, `columnType`, and `maxSizeInKB`; `info` adds `hasValue`/`fileId`/`fileName`/`fileSizeInBytes` (or image url/timestamp), `upload` adds `blockCount` and the new `fileId`, and `download`/`delete` add `savedPath` and `sha256` (download) with `status` ("uploaded"/"downloaded"/"deleted"). Errors return `[Error]` text with a `[Hint]` (e.g. "Use get_tables(entity_name=...) to list File/Image columns") and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_record_file` to upload a PDF from disk to the file column of a quote record."
- "Use `manage_record_file` to download the full-sized logo image stored on that account record."
- "Check the image column value with `manage_record_file` and summarize what I should do next if it is empty."

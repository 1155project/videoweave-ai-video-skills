# Changelog

Versions follow `VERSION` in this folder. One number drives the Claude Code plugin, the marketplace
entry, the Desktop extension manifest, and the release tag.

## 1.11.0

- **Added** `mask_faces` MCP tool: hide all faces in a clip, or the faces at a position (`left`, `top-center`,
  `bottom-right`, or a row and column for a crowd), with a mosaic or a solid colour. Each mask follows its face and
  extends past it by `margin_px` (default 20). The unmasked original stays in the file's version history.
- **Changed** `restore_file_version` takes `confirm_unmask`: restoring a version that shows masked faces again is
  refused until the user has agreed.
- **Changed** the Desktop extension description now says 78 tools.

## 1.10.0

- **Added** `add_inset_video` MCP tool: show a second clip as a small picture in a corner of the main clip, with a
  choice of corner, size, timing and sound (main, inset or both). The result replaces the main clip; the second clip is
  left unchanged.

## 1.9.0

- **Added** `list_transitions` MCP tool: browse the 58 transitions by family (fades, wipes, slides, covers and reveals,
  shapes, diagonals, slices and winds, effects) or check one name, so an assistant no longer says only `none` and
  `fade` exist.
- **Changed** `transition_type` on `join_videos`, `finalize_video`, `create_project` and `update_project` accepts any
  transition (it was documented as none, fade or dissolve only); an unknown name is refused with the closest matches.
- **Fixed** `wibetr` is now `wipetr` (wipe from the top-right corner): ffmpeg rejected the old spelling, so jobs that
  used it failed. Added `fadefast` and `fadeslow`.
- **Changed** the Desktop extension description now says 76 tools.

## 1.8.1

- **Added** `credits_charged` in every edit tool's immediate response, `duration_seconds` on `get_track` items, and
  `output_duration_seconds` / `output_width` / `output_height` on completed jobs in `get_job_status`.
- **Added** `factor` and `clip_count` parameters to `estimate_credits`, so slow-motion, speed-up and join estimates
  equal the real charge.

## 1.8.0

- **Added** `list_file_versions` and `restore_file_version` MCP tools: every edit keeps the file it replaced, so a
  clip's earlier versions can be listed and any of them restored instantly (no credits, timeline updated).
- **Changed** `delete_file` / `bulk_delete_files` now remove a file together with all its earlier versions; the id of
  an earlier version is refused. Edit responses can carry a `storage_warning` and edits are refused (507) when the
  plan's storage limit is exceeded by more than 10%.
- **Changed** the Desktop extension description now says 75 tools.

## 1.7.1

- **Fixed** `videoweave-upload` sent both `Content-Length` and chunked transfer encoding, which strict storage
  endpoints reject with HTTP 400. It now sends `Content-Length` only.
- **Changed** the Desktop extension description now says 73 tools (the server added `cancel_job`).

## 1.7.0

New delivery model. Usage guidance now lives in the VideoWeave MCP server itself and is read through
the new `get_guide` tool, so it can no longer drift from the tools it describes.

- **Added** `get_guide` MCP tool (topic index, task guides, per-tool docs) and `instructions` in the
  server's `initialize` response.
- **Added** one small `videoweave` skill whose only job is to point the model at `get_guide`.
- **Added** Claude Code plugin + marketplace (`/plugin marketplace add`), which also connects the MCP
  server and prompts for the API key.
- **Changed** the Desktop extension (`.mcpb`) is now built in CI from `VERSION`, not packed by hand.
- **Removed** the ~70 per-tool skill files, the task guides, and the manifest from this folder (now
  served by the server). Clean cut: the public repo layout changes.

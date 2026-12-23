---
name: email-model-editor
description: Edit a native Reteno email or Saved Template while preserving its layout, copy, settings and links.
---

# Email Model Editor

HTTP 429, `statusCode=429` or `rate_limited` overrides all retries, including `write_unconfirmed`. Stop calls sharing that quota. Report `Retry-After` or `retryAfterSeconds` when supplied, acknowledged steps and pending checks. Resume an unconfirmed write only after the limit clears, with the original snapshot, payload and key. Never repeat a confirmed write to verify it.

Read `get_email_model` for the actual message or language-variant ID and keep snapshotId. Inspect native block IDs, types, settings and moduleId values. Fetch `get_email_model_schema` for the methods needed. Match copy exactly, including nonbreaking spaces. For localization, translate the requested text, buttons, menu labels and image descriptions outside shared modules. Preserve links, merge tags and unrequested preheader settings.

Keep a synced module bound for ordinary edits. To replace it with a localized library module, use `list_custom_blocks` to match the requested name or UID and take its numeric id. The library's synchronizable flag describes its capability. Read the target's saved markup with `get_email_content` to identify one complete module slot. Call `place_email_module` on the actual variant with its unique target_selector and position="replace". A replacement inherits the slot's sync setting. Supply sync_enabled only for a requested change. Enabling sync requires synchronizable=true. Require verified=true, the expected targetMessageId, moduleId and syncEnabled. Retry a partial placement with identical arguments. Then read `get_email_model` again for the next edit's snapshot and node IDs. Keep the existing binding and report an unresolved module if the localized match is ambiguous or missing.

Call `update_email_model` with the message ID, base_snapshot_id, a fresh idempotency_key and one ordered batch of operations for the requested changes. Use targeted text, link, asset, style and structural methods. Preserve unrelated markup and responsive settings. For supplied media use `stage_image_file` with a selected host attachment or `stage_image_attachment` for supplied bytes, finalize via `upload_image` and use the returned hosted URL.

Report a save only on applied or no_change. For write_unconfirmed, reuse the identical body and key when safe to resume. On button_render_mismatch, keep the button ID and saveStatus, inspect the saved fields and report any unresolved mismatch. Re-read after a conflict or before addressing newly inserted nodes. If the saved binding and native model disagree, stop the edit and report the conflict. For a confirmed HTML-only email, use the host's HTML editing workflow.

## Verify saved changes

For long or multilingual edits, after the last confirmed save per family, call `get_email_message_export` once with the base ID. Download the fresh family JSON and inspect it locally by variant ID. Avoid scanning `get_email_content` offsets for each language. Keep targeted reads for missing fields, revisions or module slots.

Check each changed variant’s saved HTML and CSS against the request, including responsive rules, text, links and module bindings. Check full width on desktop and mobile unless scoped. For edited buttons compare the label, complete URL and requested styles in the standard anchor, Outlook fallback and any wrapping link. Inspect both images from `get_email_message_preview_png` with that variant ID and mode="both". Keep signed URLs private. If files are inaccessible, report the remaining checks as pending.

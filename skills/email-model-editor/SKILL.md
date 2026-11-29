---
name: email-model-editor
description: Edit a native Reteno email or Saved Template while preserving its layout, copy, settings and links.
---

# Email Model Editor

Read `get_email_model` for the actual message or language-variant ID and keep snapshotId. Inspect native block IDs, types, settings and moduleId values. Fetch `get_email_model_schema` for the methods needed. Match copy exactly, including nonbreaking spaces. For localization, translate the requested text, buttons, menu labels and image descriptions outside shared modules. Preserve links, merge tags and unrequested preheader settings.

Keep a synced module bound for ordinary edits. To replace it with a localized library module, use `list_custom_blocks` to match the requested name or UID and take its numeric id. The library's synchronizable flag describes its capability. Read the target's saved markup with `get_email_content` to identify one complete module slot. Call `place_email_module` on the actual variant with its unique target_selector and position="replace". A replacement inherits the slot's sync setting. Supply sync_enabled only for a requested change. Enabling sync requires synchronizable=true. Require verified=true, the expected targetMessageId, moduleId and syncEnabled. Retry a partial placement with identical arguments. Then read `get_email_model` again for the next edit's snapshot and node IDs. Keep the existing binding and report an unresolved module if the localized match is ambiguous or missing.

Call `update_email_model` with the message ID, base_snapshot_id, a fresh idempotency_key and one ordered batch of operations for the requested changes. Use targeted text, link, asset, style and structural methods. Preserve unrelated markup and responsive settings. For supplied media use `stage_image_file` with a selected host attachment or `stage_image_attachment` for supplied bytes, finalize via `upload_image` and use the returned hosted URL.

Report a save only on applied or no_change. For write_unconfirmed retry the identical body and key. Re-read after a conflict or before addressing newly inserted nodes. If the saved binding and native model disagree, stop the edit and report the conflict. For a confirmed HTML-only email, use the host's HTML editing workflow. After localization, verify the saved copy and module binding on the target and inspect `get_email_message_preview_png` on that variant with mode="both".

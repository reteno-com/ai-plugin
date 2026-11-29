---
name: email-from-reference
description: Create a native Reteno email from a brief, supplied media, a named email or template, or rebuild an explicitly named target.
---

# Email From Reference

Resolve the intended resource kind, subject, sender, layout, copy, translations and required assets. Read the Business Profile for brand choices and inspect only references authorized by the user. Retain links, merge tags, module identities, desktop and mobile settings. When the user supplies a design file, use the host's attachment reader. Use `stage_image_file` for a selected host attachment or `stage_image_attachment` for supplied bytes and finalize via `upload_image`.

For a full duplicate of an existing email or Saved Template, call `copy_email_message` with its source_message_id, the requested name and one stable idempotency_key per destination. It creates the entire language family. Retain the returned message ID. Retry an interrupted call with identical arguments and key. Report completion only on a verified receipt. For personalization, edit the verified copy.

For a new design, call `create_email_shell` once with the requested classification and metadata. Retain its message ID. For an in-place redesign, use the existing message ID the user named. Read `get_email_model` for the destination snapshot and its node IDs.

Build a design from a brief with `update_email_model`. Ask `get_email_model_schema` for the methods you need. Insert sections before the shell’s unsubscribe footer, then re-read the saved model for the generated IDs. Apply the requested text, links, images and theme to those nodes in an ordered batch. For an in-place redesign, insert and populate the replacements before removing the specific sections they supersede. Preserve the unsubscribe link. For a named saved module, follow the email-model-editor placement steps. A before/after insertion uses the library sync setting by default. Obtain a fresh snapshot after a verified `place_email_module` call.

When the user explicitly wants only the design of an existing email placed in a new shell, call `copy_email_model` with the new shell’s message_id, base_snapshot_id, a fresh idempotency_key and the authorized source_message_id. The shell keeps its metadata and classification. Read the destination again and use `update_email_model` for personalization.

For each write, report success on applied or no_change. On write_unconfirmed retry the identical request and key on the same destination. On conflict read the destination again before adjusting operations. Inspect the hosted preview and requested desktop or mobile details.

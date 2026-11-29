---
name: workflow-designer
description: Inspect, create, clone or edit Reteno workflows, their block connections, timers and start or stop rules.
---

# Workflow Designer

Read `get_workflow_export` with `view` set to `model`. The graph is an ordered JSON array containing blocks and connections. Inspect IDs, task names, task parameters, start and stop settings, and the paused state. For each nextOffset request the same workflow, view and modelHash as expected_model_hash. A conflict requires a fresh read.

Resolve message, event, group and field IDs with `get_organisation_info` before referencing them. Generate a focused JavaScript edit for the remote workflow editor. Pass it in `code` to `update_workflow` with the workflow ID and the modelHash you inspected. Use the [workflow SDK methods](methods.md) for the remote edit. Finish the edit with the SDK finish method. Preserve unrelated blocks, connections and settings. The SDK runs inside Reteno.

For a new workflow call `create_workflow` once, retain the paused shell ID, then read its graph and edit it. To clone, read the source and paused destination. Call `copy_workflow` with both IDs and both hashes. The destination keeps its identity and paused state.

Confirm commitStatus is committed and verification.verified is true. Re-read the graph to check the requested change. On a conflict recompute the edit against current state. On an unknown write outcome inspect the saved workflow before any retry. For editor capacity, follow the returned retry interval using the original arguments.

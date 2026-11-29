---
name: business-profile
description: Read and patch a Reteno Business Profile, including supplied brand facts, colors, languages and approved logos.
---

# Business Profile

Read `get_business_profile` for the current brandkit and profileHash. Use information the user supplied or an explicitly identified source. Keep omitted fields out of the patch. Use `patch_business_profile` with a partial document, the current expected_profile_hash and any intentional clear_paths. Objects merge recursively. An array replaces the complete saved array, so read it before adding or removing an entry. Preserve an unknown language list by omitting it. When changing existing paired language lists, update both together.

Authorize each explicit empty string, null or empty array with its exact JSON Pointer in clear_paths. Escape a tilde as ~0 and a slash as ~1 in a field name. For an approved logo, use `stage_image_file` with a selected host file or `stage_image_attachment`; place the staged uploadSessionId in the intended entry in brand.logos. Respect the existing logo role and unrelated variations.

Report verified changes and the returned changedPaths. A stale hash requires a fresh read and a revised patch. For a read-back mismatch, inspect the saved profile before retrying.

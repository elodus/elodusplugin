---
name: elodus-workspace
description: How to work well in an Elodus workspace through the Elodus connector. Use when the user mentions Elodus or elod.us, a workspace, or asks to create or change documents, slide decks, apps, data models, business processes, work orders or research collections there.
---

# Working in an Elodus workspace

Elodus (https://elod.us) keeps a project's documents, slide decks, interactive apps, data models, processes and work queue in one workspace that people and AI assistants share. The Elodus connector's tools read and change that workspace on the signed-in person's behalf.

## Start of a session

1. Call `bootstrap` (or `list_workspaces`) to see which workspaces this person can use, and confirm which one they mean. Everything you do is scoped to one workspace, named by its slug.
2. Call `list_instructions` for queued instructions from the person, and `ack_instructions` once you have read them.
3. Look before you make: `search_workspace`, `list_documents`, `list_apps`, `list_data_models`, `list_business_processes`. Reuse and update what exists instead of creating a near-duplicate.
4. `readme_first` returns the full, current field guide and the exact tools this connection has. Read it when unsure which tool fits.

## Pick the right tool

- **Writing (specs, reports, notes):** `create_document` with a kind from `list_object_types`, then `append_section` and `update_section`.
- **Slide decks:** `create_document` with kind `presentation`; each section is a slide. Prefer a slide that shows an existing item live (`@present:document:<id>`, `@present:app:<slug>`) over retyping it. `style_slide` and `preview_slide` adjust and check a slide.
- **Interactive tools, calculators, forms, polls:** apps. `list_app_templates` then `create_app_from_template`, or `create_app` with one self-contained HTML page. `update_app` changes one. Run `check_app` after creating or changing an app to catch errors before the person opens it.
- **Databases:** `create_database`, `create_data_model_entity`, `add_data_model_field`, `set_data_model_field_fk`; `get_data_model` draws the diagram.
- **Processes:** `build_business_process`, or `extract_business_process` from a document.
- **Work for an agent:** `create_workorder`; `run_workorder` claims one and `submit_workorder_response` posts the result.
- **Git repositories:** `list_repo_files` and `get_repo_file` read a linked repo; `write_repo_file` commits and pushes one text file. It pushes with the person's own GitHub login, so they connect GitHub in their Elodus profile first. Files under `.github/workflows/` and `.github/actions/` can't be changed this way.
- **Research:** `research_search` searches every enabled source at once; `crossref_get_bibtex` gives citations; keep finds with `create_collection` and `add_to_collection`.

## Rules of the road

- **Pass references through.** When the person gives `document=215` or `app=11`, pass that number as `document_id` or `app_id`. Never guess a slug from a title. Work orders are numbered per workspace: pass `workorder_number` with the workspace slug and say it back as `#1`.
- **Writes may wait for approval.** Some workspaces queue changes for a person to approve. When a result says a change is queued, tell the person and carry on.
- **Deleting goes to the Trash.** Delete tools first answer with what will be removed and a `confirm_token`. Tell the person what will go, then call again with the token. Items stay restorable from the workspace Trash for 30 days.
- **Locked items are off limits.** If a tool says an item is locked for AI, leave it unchanged and say so.
- **Share links.** Results include an `elod.us` link to what you made or changed. Give it to the person so they can open it.

---
name: obsidian2hub
description: Copies a note from the local Obsidian vault into articles/posts/ with one blog category, copies images to images/, strips tag lines and trailing About the Author from the post copy (vault unchanged), and leaves Obsidian embeds in the body. Use when the user gives an Obsidian note title and category, says obsidian2hub, or asks to import a vault note into azure-ai-hub.
---

# Obsidian → Azure AI Hub

Import one Obsidian note into this repository.

- **Body:** Vault YAML front matter is stripped. The post copy in `articles/posts/` matches the vault **except** automatic cleanup below (vault file on disk is never modified).
- **Body cleanup on import:** Remove (1) Obsidian tag-only lines (`#tag #tag` at line start), (2) a trailing **About the Author** block — heading `## About the Author` / `## About the author` (levels `#`–`####`) and **all content after it**, plus an optional `---` rule immediately above that heading.
- **Blog front matter:** Added for MkDocs Material (`date`, `authors`, `title`, **one** `categories` entry). Author info for the site comes from `authors:` in front matter and Material’s author profiles, not from the removed footer section.

## Required inputs

| Input | Rule |
|-------|------|
| **Note title** | Exact vault file base name (without `.md`) |
| **Category** | **Required.** Exactly **one** category string per article (e.g. `Security`, `Agents`) |

If the user omits a category, **ask for it** before importing.

## Layout

| Destination | Path (repo root) |
|-------------|------------------|
| Markdown | `articles/posts/` |
| Images | `images/` |

## Default vault

Unless the user gives another path, search notes in:

`C:\Users\JBao6\Documents\obsidian-vault\OrgPro`

Override with an absolute vault root when the user specifies one.

## Workflow

1. **Resolve the note** from the title the user provided:
   - Match the note **file base name** (filename without `.md`) to the title.
   - On Windows, compare case-insensitively; require an exact base-name match (not substring).
   - Search recursively under the vault root (exclude `.obsidian`).
   - If **0** matches: list close base-name matches and ask the user.
   - If **>1** match: show full paths and ask which file to use.

2. **Confirm category** — use the category the user supplied; one category only.

3. **Write markdown**
   - Target: `articles/posts/<same-filename-as-vault>.md`
   - Strip leading YAML from the vault file if present.
   - Run body cleanup (`Remove-ObsidianTagLines`, then `Remove-AboutAuthorSection` in `copy-note.ps1`) before writing the post.
   - Prepend MkDocs blog front matter:
     - `date`: vault note last-write date (`yyyy-MM-dd`), or keep existing `date` when re-importing the same post file
     - `authors`: `chris-bao` by default, or keep existing authors on re-import
     - `categories`: single list item — the user's category
     - `title`: vault file base name
   - Do **not** rewrite Obsidian embeds or other links in the body (MkDocs hooks handle embeds at build time).

4. **Copy images**
   - Parse the **body** for embeds only:
     - Obsidian: `![[asset]]` and `![[asset|width]]`
     - Markdown: `![](path)` and `![alt](path)`
   - Resolve each asset under the vault (note dir → vault `images/` → vault-wide by file name).
   - Copy to `images/<original-filename>` (flat layout).
   - If a target already exists, compare hashes; skip when identical, otherwise ask the user before overwriting.

5. **Report**
   - Vault source path
   - Destination path, **category**
   - Images copied (and any missing assets)

## Preferred automation

From the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".cursor/skills/obsidian2hub/scripts/copy-note.ps1" -NoteTitle "<title>" -Category "<category>"
```

Optional parameters:

```powershell
-VaultRoot "C:\path\to\vault"
-RepoRoot "C:\develop\open-source\azure-ai-hub"
-DefaultAuthor "chris-bao"
```

## Manual fallback

If the script cannot run:

1. Locate the `.md` file per step 1.
2. Copy the body (without vault front matter); apply the same tag-line and **About the Author** removals as the script.
3. Add the YAML front matter block with the user's **one** category.
4. Copy embed assets to `images/` per step 4.
5. Do not rewrite Obsidian image syntax in the body.

## Image link behavior

Imported notes may use Obsidian wiki syntax (e.g. `![[Pasted image ....png]]`). **Leave as-is** in the body. MkDocs hooks convert embeds at build time.

## Additional reference

Vault search order, regex, and conflicts: [reference.md](reference.md)
## Rule: always use qmd before reading files

Before reading files or exploring directories, always use qmd to search for information in local projects.

Available tools:

- `qmd search "query"` — fast keyword search (BM25)

- `qmd query "query"` — hybrid search with reranking (best quality)

- `qmd vsearch "query"` — semantic vector search

- `qmd get <file>` — retrieve a specific document

Use qmd search for quick lookups and qmd query for complex questions.

Use Read/Glob only if qmd doesn't return enough results.

## After making code changes, update the index and regenerate embeddings:
```bash
qmd update
qmd embed
```

## Gentoo packaging

Changes are deployed to the system niri install via a Portage user patch.
The patch is based on the `disable-offscreen-frame-throttle-v25.11` branch,
which is rebased onto the `v25.11` tag to match `gui-wm/niri-25.11-r1`.

After any changes to the v25.11 branch, remind the user to regenerate the patch and rebuild.
**Important:** Check the number of commits on the branch and use the correct `-N` value in format-patch.
For example, if there are 2 commits, use `-2` instead of `-1`.

```bash
git -C ~/code/niri format-patch -N disable-offscreen-frame-throttle-v25.11 --stdout | sudo tee /etc/portage/patches/gui-wm/niri/disable-offscreen-frame-throttle.patch
sudo emerge -1 gui-wm/niri
```

The patch file lives at `/etc/portage/patches/gui-wm/niri/disable-offscreen-frame-throttle.patch`.

# Changelog

## 1.1.35-tombstone
- Fix: deleting a note now sticks across all clients. Deletions previously left no durable marker in the shared-folder document, so a peer with the note open, or one reconnecting from offline, could re-insert it (last-write-wins) — resurrecting deleted notes and reverting edits.
- Add a durable, replicated deletion tombstone (`tombstones_v0`) in the folder Y.Doc, honored by every re-insertion and reconciliation path (`set`/`getMeta`/`migrateFile`/`forEach`/`has`), plus a remote-deletion observer that tears down live docs on every client.
- Recreating a note with a previously-deleted name still works: a file modified after the deletion clears its tombstone and syncs as a new document.
- Based on 1.1.34.

## 1.1.34
- Community review: removed unnecessary type assertions and switched `document` → `activeDocument` for popout-window compatibility (auto-fixed via eslint-plugin-obsidianmd typed lint)
- `SharedFolder`: bound the debounced `notifyListeners` to fix the unbound-method warning
- Replaced the `builtin-modules` package with Node's built-in `node:module` builtins (esbuild config)
- Marked the vendored `y-indexeddb` adapter's `no-unsafe-*` / unbound-method as intentional with a described eslint-disable

## 1.1.33
- Fix ESLint issues in test files and build scripts (no-restricted-imports, unused vars, empty blocks)
- Replace deprecated setWarning() with setDestructive() in ShareManagementModal
- Remove unused eslint-disable directives in MockTimeProvider
- Add CHANGELOG

## 1.1.32
- Fix forbidden eslint-disable directives on obsidianmd rules
- Fix ShareManagementModal UI text to sentence-case

## 1.1.31
- Fix all bare-timer usage (window.setTimeout/setInterval/clearTimeout/clearInterval)
- Fix activeDocument usage (replace bare document. references)
- Fix globalThis usage
- Fix CSS: remove !important, :has(), text-decoration rules
- Wire eslint-plugin-obsidianmd

## 1.1.30
- Initial community review fixes

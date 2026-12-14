# Select several modules, 14 December 2026

Commits `4b97ad7` (cherry-picked as `b9104e7`) and the follow-up correction
added the "Select several modules" section to
`src/content/docs/concepts/signal-chain.md`. The `CHAIN` row, AUX send and
module state text that the 2026-12-10 review checked is unchanged.

## Verification

- Source review by Claude (AI agent) against Hex Composer `c12923b2`, reading
  the chain strip's click, key and menu handling, the selection model and the
  several-module edit actions:
  - A plain click selects one module. `Ctrl+click` toggles a module (a
    collapsed group's pill toggles all its members). `Shift+click` selects the
    chain range from the previous click, and `Ctrl+Shift+click` adds it.
  - The module shown in `Module` always stays in the selection. `Escape` over
    the strip, outside a drag, rename or open menu, and a click on empty strip
    space keep only that module.
  - With two or more selected, the right-click menu offers `Duplicate`,
    `Copy`, `Paste`, `Group Selected` and `Remove` for the selection, and
    `Delete`, `Ctrl+D`, `Ctrl+C` and `Ctrl+V` over the strip act on it. Each
    action pushes one undo snapshot.
  - Duplicates go as one block after the last selected module in chain
    order. When every selected module is in one group, the copies join that
    group at that position. The first review draft said group membership was
    never copied; the page was corrected before this record.
  - Paste puts the copied modules after the last selected module, in their
    copied order, with their copied names, outside any group. With one module
    selected and one module on the clipboard, paste changes the selected
    module, as before.
  - A paste or duplicate that would pass a type's cap is refused as a whole,
    and the message names the type.
  - Modulation routings are not copied. A `FEEDBACK` copied with the module
    it injects into is pointed at that module's copy.
  - Dragging a selected module moves the whole selection as one block at the
    drop point. Releasing a press inside the selection without a drag selects
    only that module.
  - A change to the patch's set of modules (switching patches, adding or
    removing a module) keeps only the module shown in `Module` selected.
- `reference/modules/feedback.md`, `guides/feedback-trails.md` and
  `guides/crt-feedback.md` are unchanged by these commits.

## Remaining checks

No native observation, macOS check of the `Cmd` modifiers, new capture or
rendered-page review of this section was made for this record.

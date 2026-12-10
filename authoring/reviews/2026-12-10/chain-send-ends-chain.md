# CHAIN send ends the chain, 10 December 2026

Commits `d1c41b8` to `006ba6b` rewrote the `CHAIN` row text in
`src/content/docs/concepts/signal-chain.md` and
`src/content/docs/reference/modules/feedback.md`, and the AUX send text in
two pages outside the pilot (`aux-sends-and-buses.md`,
`aux-buses-monitor.md`). Turning `SENDING` off now ends the chain at the
module, the row can't be removed, and every AUX send carries the chain up to
and including its module. This replaces the `SENDING` / `MUTED` / removed
states and the routed-FEEDBACK lock that the 2026-11-24 review checked.

## Verification

- Source review by Claude (AI agent) against Hex Composer `b8df85e7`, reading
  the renderer's chain loop and the chain route rules:
  - With `SENDING` off the module renders as usual, its AUX sends are
    dispatched, and the chain is emptied before the next module.
  - With no AUX send either, the module is skipped and the chain is still
    emptied. The strip labels are `AUX ONLY` and `NO OUTPUT`, and the link
    after the module is drawn dead.
  - A bypassed module sends what it receives. A muted one sends nothing and
    empties the chain.
  - A FEEDBACK routed to an earlier module is never skipped, so its loop keeps
    running with `SENDING` off.
  - The `CHAIN` send is not a modulation target.
- `guides/feedback-trails.md` and `guides/crt-feedback.md` are unchanged.
  Their instruction to keep the row on `SENDING` is still correct.
- The 2026-11-24 capture `feedback-chain-controls.png` still shows the right
  controls and values. Its layout is older: the row no longer has an `x`, and
  `Dry/Wet` sits beside its slider.

## Remaining checks

No native observation, new capture or rendered-page review of these edits was
made for this record. The notices about verification in the released app
remain in the affected pages.

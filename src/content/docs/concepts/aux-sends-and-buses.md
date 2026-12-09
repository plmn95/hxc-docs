---
title: "AUX Sends and Buses"
description: "Route, duplicate, and combine module outputs with AUX buses, sends, and returns in Hex Composer."
---

The image at a given point in the chain can be redirected, duplicated, and combined via the `AUX` buses.
Every module has a `SENDS` section from which the module's output can be sent to one or more of the `AUX` buses. All AUX buses can be used as the main input for modules with a `source` parameter and to affect how an image is processed in modules with additional optional inputs (ex. depth/color maps, motion inputs, etc.). A single module can send to multiple buses, and multiple
modules can send to a single bus. Use the `AUX` buses to send the same image to multiple points in the chain, or to merge images from multiple points
in the chain at a single point.

`SENDS` can only be returned at a later point in the chain. An AUX bus used as an input will only return `SENDS` from prior modules in the chain.

## What AUX sends get

Every AUX send carries the chain up to and including its module, with the
module on top by its `Blend` and `Mix`. This is the picture the chain has at
that point, and it is the same whether or not the module sends to the chain:
turning off `SENDING` on the module's `CHAIN` row ends the chain after the
module but doesn't change its AUX sends.

To send a module on its own, put it first in the chain, or turn off
`SENDING` on the module just before it so the chain ends there. An `INSERT`
that processes the chain sends the processed chain, and `FEEDBACK` sends the
chain with its loop on top by `Blend` and `Dry/Wet`.

A bypassed module's sends carry what it receives. A muted module (its own
`MUTE`) sends nothing.

These controls are from a development build and still need verification in
the released app.

Related: [AUX Buses](../../reference/windows/aux-buses-monitor/),
[Insert FX Chains](../insert-fx-chains/), [Signal Chain](../signal-chain/).

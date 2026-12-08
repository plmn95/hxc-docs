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

Each AUX send has its own `ISOLATE` Rocker, just before `SENDING`. It
decides what that send carries, and works the same whether or not the module
sends to the chain, and whether or not its `CHAIN` row is muted.

- `ISOLATE` off: the chain up to and including this module, with the module on top
  by its `Blend` and `Mix`. This is the picture the chain has at that point
  when the module sends to it.
- `ISOLATE` on: the module alone, at full strength. The module's `Blend` and
  `Mix` don't apply to that send.

One module can feed one bus with itself alone and another with the chain.
To feed a bus with a module alone while the chain passes it by, set its
`CHAIN` row's `SENDING` off and turn on that send's `ISOLATE`. To feed a bus
and then start the chain after the module from nothing, use the `CHAIN` row's
`MUTE`: the module's sends are unchanged. Once nothing reaches the chain and
every sending AUX send is `ISOLATE`, `Blend` and `Mix` change nothing and are
dimmed.

For a generator, the module alone is its own picture. For an ISF filter,
`FEEDBACK` and `POINTCLOUD` it is their processed picture: `FEEDBACK` sends
its loop alone, and `POINTCLOUD` its cloud over an empty background. `SCOPE`
with Insert FX runs them on the trace alone as soon as one of its sends is
`ISOLATE`, and that result is also what goes into the chain and its other
sends. An `INSERT` that processes the chain, and a `FEEDBACK` whose loop
feeds back to an earlier module, change the chain itself, so their AUX sends
always carry the chain up to here and `ISOLATE` is greyed on every send.

A bypassed module's `ISOLATE` sends carry an empty picture if it draws its own
picture, and what it receives otherwise. A muted module (its own `MUTE`) sends nothing.
`ISOLATE` can't be modulated: switching it would swap that bus between two
different pictures.

These `ISOLATE` controls are from a development build and still need
verification in the released app.

Related: [AUX Buses](../../reference/windows/aux-buses-monitor/),
[Insert FX Chains](../insert-fx-chains/), [Signal Chain](../signal-chain/).

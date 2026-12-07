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

`SOLO`, between a module's `CHAIN` row and its AUX rows, decides what all of
the module's AUX sends get. It works the same whether or not the module
sends to the chain.

- `SOLO` off: the chain up to this module, with the module blended on top
  by its `Blend` and `Mix`. This is the picture the chain has at that point
  when the module sends to it.
- `SOLO` on: the module alone, at full strength. Its `Blend` and `Mix` then
  shape only the chain.

To feed a bus with a module alone while the chain passes it by, set its
`CHAIN` row to `MUTED` and turn on `SOLO`. `Blend` and `Mix` then change
nothing and are dimmed.

For a generator, the module alone is its own picture. For an ISF filter,
`FEEDBACK` and `POINTCLOUD` it is their processed picture: `FEEDBACK` sends
its loop alone, and `POINTCLOUD` its cloud over an empty background. `SCOPE`
with Insert FX runs them on the trace alone, and that result is also what
goes into the chain. An `INSERT` that processes the chain, and a `FEEDBACK`
whose loop feeds back to an earlier module, change the chain itself, so
their AUX sends always get the chain up to here and `SOLO` is greyed.

A bypassed module with `SOLO` on sends an empty picture if it draws its own
picture, and what it receives otherwise. A blanked module sends nothing.
`SOLO` can't be modulated: switching it would swap every bus it feeds
between two different pictures.

These `SOLO` controls are from a development build and still need
verification in the released app.

Related: [AUX Buses](../../reference/windows/aux-buses-monitor/),
[Insert FX Chains](../insert-fx-chains/), [Signal Chain](../signal-chain/).

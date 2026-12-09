---
title: "AUX Buses"
description: "Inspect each AUX bus, its senders and readers, and its current image."
---

Open `View > AUX Buses` to check which modules send to or read from a bus.
The table lists `BUS`, `SENDERS`, and `READERS`, with a live `PREVIEW` image.

`SENDERS` lists every enabled Send currently targeting that bus, across every
module in the chain. Each carries the chain up to and including that module (see
[What AUX sends get](../../../concepts/aux-sends-and-buses/#what-aux-sends-get)).
`READERS` lists `INSERT` and `FEEDBACK` inputs, plus `POINTCLOUD` color
and depth inputs reading the bus.

Related: [AUX Sends and Buses](../../../concepts/aux-sends-and-buses/).

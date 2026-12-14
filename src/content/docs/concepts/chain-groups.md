---
title: "Chain Groups"
description: "Name and collapse related modules in Chain, and move them together."
---

Group related modules to name, collapse, or move them together in `Chain`.
Groups do not add another processing stage; their members still run in
chain order.

Select the modules first (see
[Select several modules](../signal-chain/#select-several-modules)), then
right-click one of them and choose `Group Selected`. If other
modules sit between the selected ones, grouping moves the selection
together at its earliest position in the chain. The selected modules keep
their relative order, but their order against unselected modules changes,
which can change the output.

The group's right-click menu offers naming, color, and collapse controls.
A collapsed group shows its first member; clicking it selects that member
and expands the group. `Ctrl+click` or `Shift+click` on a collapsed group
selects all of its members without expanding it. `Ungroup` leaves the
modules in place.

Dragging a selection that holds a whole group moves the group intact.
Dropping a selection inside an expanded group's bracket makes every dragged
module a member there. Selected members of a group dragged out of it leave
the group, and a group left with one member ends.

Related: [Signal Chain](../signal-chain/).

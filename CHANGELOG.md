# Changelog

## Unreleased

`<SiteWorld doorStyle>`: `"steel"` (the default, as before) or `"plain"`, a flat unlit slab with no frame, no
textures and no door lighting. New exports: `DoorStyle`, `DEFAULT_DOOR_STYLE`, `doorsNeedLighting`, `doorParts`,
`PlainDoorLeaf`. `SlidingDoor`, `BiPartingDoor` and `SiteDoorLeaves` take `doorStyle`.

A powered room terminal lets the orbit camera come in to 1.2m, as a host console already did. The 4m floor
pushed a terminal's fly-in back out to where its screen could not be read.

## 0.1.0

First public release, extracted from a private operations dashboard: `<SiteWorld>`, the room contract,
terminals, doors, walk mode, `GridFloor`/`WallBoxes`, and the optional demon game.

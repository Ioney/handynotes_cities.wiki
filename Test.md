# Node Classes

## ns.node.Node
Base class for all displayed nodes.

* label (`string`):
  > Tooltip title for this node

* sublabel (`string`):
  > Oneline string to display under label

* group (`Group`):
  > Options group for this node (display, scale, alpha)

* fgroup (`string`):
  > A category of nodes that should be focused together

* icon (`string|number`):
  > The icon texture to display

* alpha (`float`):
  > The default alpha value for this type

* scale (`float`):
  > The default scale value for this type

* minimap (`bool`):
  > Should the node be displayed on the minimap

* parent (`int|int[]|[{mapId,label,poi}]`):
  > Parent map IDs to display the node on

* quest (`int|int[]`):
  >  Quest IDs that cause this node to disappear

* questAny (`boolean`):
  > Hide node if *any* quests are true (default *all*)

* questCount (`boolean`):
  > Display completed quest count as rlabel

* questDeps (`int|int[]`):
  > Quest IDs that must be true to appear

* requires (`str|Requirement[]`):
  > Requirements to interact or unlock

* rewards (`Reward[]`):
  > Array of rewards for this node
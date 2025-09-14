Wikiful introduces a simple event system for unlocking tips, wiki pages, and individual sections on wiki pages.

---

### `any_of`

Holds multiple triggers. If any trigger inside triggers, this triggers.

```json
{
  "type": "wikiful:any_of",
  "triggers": []
}
```

- `triggers`: A list of event triggers.

---

### `destroy_block`

Fires when a block is destroyed.
```json
{
  "type": "wikiful:destroy_block",
  "blocks": "minecraft:tuff_slab",
  "properties": {
    "type": "bottom"
  }
}
```

- `condition`: An optional predicate / loot condition to check the player for. Provided context is `this_entity`, `origin`, `tool`, and `block_state`.
- `blocks`: A block, list of blocks, or hash-prefixed block tag. If omitted, any blocks will pass.
- `properties`: A map of block states. If omitted, any block state will pass.

---

### `hit_block`

Fires when a block is hit (left click).

```json
{
  "type": "wikiful:hit_block",
  "blocks": "minecraft:stone_slab",
  "properties": {
    "type": "bottom"
  }
}
```

- `condition`: An optional predicate / loot condition to check the player for. Provided context is `this_entity`, `origin`, `tool`, and `block_state`.
- `blocks`: A block, list of blocks, or hash-prefixed block tag. If omitted, any blocks will pass.
- `properties`: A map of block states. If omitted, any block state will pass.

---

### `inventory_changed`

Fired when the player's inventory changes.

```json
{
  "type": "wikiful:inventory_changed",
  "items": [
    {
      "items": "minecraft:cornflower"
    }
  ]
}
```

- `condition`: An optional predicate / loot condition to check the player for. Provided context is `this_entity` and `origin`.
- `slots`: A check on the number of empty/occupied/full slots, identical in format to the [`inventory_changed`](https://minecraft.wiki/w/Advancement_definition#minecraft:inventory_changed) advancement critereon.
- `items`: A list of item predicates, identical in format to the [`inventory_changed`](https://minecraft.wiki/w/Advancement_definition#minecraft:inventory_changed) advancement critereon.

---

### `location_changed`

Fires when the player's location changes.

```json
{
  "type": "wikiful:location_changed",
  "location": {
    "biomes": "#c:is_mountain/peak"
  }
}
```

- `condition`: An optional predicate / loot condition to check the player for. Provided context is `this_entity` and `origin`.
- `location`: A [location predicate](https://minecraft.wiki/w/Template:Nbt_inherit/conditions/location).
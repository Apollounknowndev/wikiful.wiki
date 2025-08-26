Tips and wiki pages use the same body element system for defining text and visual elements.

---

### `empty`

Displays nothing, meant as a spacer. It can either be defined as a full object with a `type` field or as a single integer.

**Full**
```json
{
  "type": "wikiful:empty",
  "spacing": 2
}
```

**Simple**
```json
2
```

---

### `text`

Displays a text component. It can either be defined as a full object with a `type` field or as a standalone text component object or string.

**Full**
```json
{
  "type": "wikiful:text",
  "contents": {
    "text": "Hi!",
    "color": "green"
  }
}
```

**Simple (Object)**
```json
{
  "text": "Hi!",
  "color": "green"
}
```

**Simple (String)**
```json
"Hi!"
```

--- 

### `sprite`

Displays a gui sprite. 

```json
{
  "type": "wikiful:sprite",
  "sprite": "minecraft:icon/ping_5",
  "texture_width": 10,
  "texture_height": 8,
  "scale": 0.2
}
```

- `sprite`: A gui sprite. The texture location for `foo:bar` is `assets/foo/textures/gui/sprites/bar.png`.
- `texture_width`: The width of the texture. Should always match the width of the provided sprite.
- `texture_height`: The height of the texture. Should always match the height of the provided sprite.
- `scale`: The size of the texture relative to its rendering context. For example, a value of `0.2` means the texture will have a width 20% of the full tip/wiki page width. Defaults to `0.5`.

---

### `item`

Renders an item stack.

```json
{
  "type": "wikiful:item",
  "item": {
    "id": "diamond",
    "components": {
      "enchantment_glint_override": true
    }
  },
  "show_decorations": false
}
```

- `item`: The item stack to display. Can also be a list of item stacks to cycle through items.
- `show_decorations`: Whether to show decorations on an item like the durability bar and stack count. Defaults to true.
- `show_slot`: Whether to show the item slot under the item. Defaults to true.
- `centered`: Whether the item is centered in the tip/wiki page. Defaults to true.

---

### `horizontal_line`

Take a wild guess at what it renders.

```json
{
  "type": "wikiful:horizontal_line",
  "height": 2,
  "spacing": 1,
  "color": "#FF55FF55"
}
```

- `height`: The height of the line. Defaults to 1.
- `spacing`: The upper and lower padding on the line. Defaults to 0.
- `color`: The color of the line, as a hash-prefixed ARGB hex value. Defaults to `#FFFFFFFF`.
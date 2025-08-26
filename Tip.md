Tips are popups on the top right of the screen (like advancements and recipes) that can be used to give the player introductory information on features. These tips will display based on [event triggers](Event-Triggers).

Tips are stored in the `wikiful/tip` folder of the `data/(namespace)` folder. This means that a tip with the identifier `foo:bar` is stored in `data/foo/wikiful/tip/bar.json`.

---

```json
{
  "trigger": {
    "type": "wikiful:inventory_changed",
    "items": [
      {
        "items": "minecraft:cornflower"
      }
    ]
  },
  "sprite": "wikiful:tip/console",
  "body": [
    {
      "text": "Cornflower",
      "color": "#788dff"
    },
    2,
    "A small blue flower that can be crafted into blue dye.",
    {
      "type": "wikiful:item",
      "item": {
        "id": "minecraft:cornflower"
      }
    }
  ]
}
```

- `trigger`: An [event trigger](Event-Triggers) that will display the tip when fired.
- `sprite`: An id for a gui sprite for the tip background. Defaults to `wikiful:tip/default`, the advancement-styled background. You can use `wikiful:tip/console` to get a background styled like the Legacy Console Edition tooltips.
- `width`: The width of the tip. Defaults to 240.
- `padding`: The amount of padding for the body in each direction on the tip. Defaults to 12.
- `display_time_multiplier`: A multiplier on the display time of the tip. Defaults to 1.
- `body`: A list of [body elements](Body-Elements).
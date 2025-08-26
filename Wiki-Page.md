Wiki Pages are accessible via the `Wiki` button on the pause menu, not bound to in-game items. Similar to tips, they can be configured to only display once an [event trigger](Event-Triggers) is fired.

Wiki pages are stored in the `wikiful/wiki_page` folder of the `data/(namespace)` folder. This means that a wiki page with the identifier `foo:bar` is stored in `data/foo/wikiful/wiki_page/bar.json`.

---

```json
{
  "type": "wikiful:base",
  "title": "Clouds",
  "sprites": {
    "background": "wikiful:page/box"
  },
  "opener": [
    "Clouds float in the Overworld skies at y192 to y196.",
    {
      "type": "wikiful:sprite",
      "sprite": "minecraft:icon/ping_5",
      "texture_width": 10,
      "texture_height": 8,
      "scale": 0.2
    },
    {
      "text": "That isn't a cloud texture, but it's fine.",
      "italic": true
    }
  ],
  "sections": [
    {
      "title": "A Built-in Section",
      "body": [
        "This is a section that is built into the wiki page."
      ]
    }
  ]
}
```

- `type`: The wiki page type. Currently, the only type is `base`.
- `trigger`: An [event trigger](Event-Triggers) that will allow the page to be accessible when fired. If omitted, the page is always accessible.
- `title`: The title of the page, as a text component.
- `sprites`: The sprites for textures on the page. Can be omitted to use the default sprites.
  - `background`: The background sprite. Defaults to `wikiful:page/box`.
- `opener`: A list of [body elements](Body-Elements) to display first.
- `sections`: A list of built-in sections. These sections **cannot be trigger-driven**, meaning they are always visible upon opening the page.
  - `title`: The title of the section, as a text component.
  - `body`: A list of [body elements](Body-Elements).
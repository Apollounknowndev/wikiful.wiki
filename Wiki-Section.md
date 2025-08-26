Wiki sections can be defined separately from the base wiki pages. This unlocks two new pieces of functionality:
1. The ability to make individual sections on a wiki accessible upon an [event trigger](Event-Triggers) being fired.
2. The ability to add new sections to wiki pages from other mods, allowing cross-mod information on pages.

Wiki sections are stored in the `wikiful/wiki_section` folder of the `data/(namespace)` folder. This means that a wiki page with the identifier `foo:bar` is stored in `data/foo/wikiful/wiki_section/bar.json`.

---

```json
{
  "parent": "example:clouds",
  "trigger": {
    "type": "wikiful:inventory_changed",
    "items": [
      {
        "items": "minecraft:dirt"
      }
    ]
  },
  "visibility": "locked_contents",
  "title": "A Locked Section (Hint: Obtain Dirt)",
  "body": [
    "This is a locked section, only obtainable via triggering an event. Here, that is obtaining dirt."
  ]
}
```

- `parent`: The [wiki page](Wiki-Page) this section is a part of.
- `trigger`: An [event trigger](Event-Triggers) that will allow the section to be accessible when fired. If omitted, the section is always accessible.
- `visibility`: The visibility of the page.
  - `visible` -> The section is always visible.
  - `locked_contents` -> Only the title is visible until the trigger is fired.
  - `locked_all` -> Similar to `locked_contents`, but the title is replaced with ???.
  - `invisible` -> The entire section including the title is invisible until the trigger is fired.
- `title`: The title of the section, as a text component.
- `body`: A list of [body elements](Body-Elements).
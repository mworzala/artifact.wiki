An `Item` is the most basic concept in artifact. It represents a specification for an item in the game.

`Item`s can be defined in JSON resources, or a builder is also available if you wish to create them programmatically.

### JSON
Items are individually defined by a single JSON file as follows:
```json
{
    "id": "unique identifier for the item",
    "extends": "(optional) inherit properties from another item, see below",
    "item": "the material to use for the item",
    "tags": "(optional) tags for the item, see the dedicated page",
    "types": "(optional) types for the item, see the dedicated page",
    "title": "title component for the item, parsed using MiniMessage",
    "description": "(optional) description lines, parsed using MiniMessage",
    "stack_size": "(optional, concept) max stack size for the item, min 0/max 127",
    "glowing": "(optional, concept) true to give the item an enchant glow"
}
```

Some sample item definitions can be found [here (todo)].

### [WIP] Builder
todo

### [WIP] Extending Items
It is possible to extend another registered `Item`. Extended items will inherit all properties from the parent, with the exception of `id` which must be unique on every `Item`.
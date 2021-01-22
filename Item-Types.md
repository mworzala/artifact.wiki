`ItemType`s are used to add dynamic data and functionality to `Item`s.

Types are an implementation of `ItemType`, they can apply lore and metadata (see below) however functionality should be handled external to the type. See [here](https://github.com/mworzala/artifact/blob/master/extension/src/main/java/com/mattworzala/artifact/type/BlockItem.java) for an example.

It is possible to retrieve an `ItemType` from an `Item` as follows:
```java
Item#getType(Identifier); 
```

#### Priority
Types may have an integer priority which defines the order that meta functions will be applied. All types have a priority of `0` by default, however it can be changed by implementing `ItemType#getPriority()`.

#### Lore
Types may apply lore to `ItemStack`s being created from an `Item`. Lore can be added by implementing `ItemStack#applyLore()`.

Lore will be applied in order of priority, with higher priority rendering earlier in the lore.

> Lore is currently never re applied to the `ItemStack`, however that is on the roadmap.

#### Data
Types may apply extra to `ItemStack`s being created. This is useful if the type has `ItemStack` specific data which needs to be saved. 

> Data is currently never re applied to the `ItemStack`, however that is on the roadmap.

### JSON
`ItemType`s can be added to an `Item` definition via the `types` tag which supports any number of tags. They follow the following format, or shorthand as just the `Identifier` of the type if there is no associated data.
```json
{
    "id": "some:type",
    "other": "data"
}
```

The following are all valid item type definitions:
```json
{
    "types": "artifact:type_a",
    "types": {
        "id": "artifact:type_a",
        "some": "data"
    },
    "types": [
        "artifact:type_a",
        {
            "id": "artifact:type_b",
        }
    ]
}
```

#### Type Factories
`ItemType.Factory`s are used to create item type instances from JSON objects. Factories are (essentially) an implementation of the following function:
```java
@NotNull
public T create(@NotNull JsonObject rawType);
```

This can be accomplished either by implementing `ItemType.Factory` or by using the shorthand `ItemType.factory(Identifier, Function<JsonObject, T>);`. An example `ItemType` can be found [here](https://github.com/mworzala/artifact/blob/master/extension/src/main/java/com/mattworzala/artifact/type/BlockItem.java).

> Factories must be registered in `ItemType.REGISTRY` for them to be used when parsing.

### [WIP] Builder
`ItemType`s can be added in the builder using the following method:
```java
ItemBuilder#type(ItemType);
```

### Built-in Types
Artifact provides a set of built-in types for common item needs.

#### BlockItem
`BlockItem`s are items which place a custom block when used on the ground.

##### JSON
```json
{
    "id": "artifact:block_item",
    "block": "id of the custom block to place",
    "display": "(optional) state id of the block to place, will use custom block default by default",
    "item_compat": "(optional, WIP) true if the 'item' field is not a Minecraft block" 
}
```

#### InteractableItem
`InteractableItem`s are items which perform an action when they are used (right click) by a player.

All `InteractableItem`s must have an associated `handler` class which implements `Interactable`. Any
of the methods in `Interactable` may be overridden if the behavior is needed.
```java
public interface Interactable {
    void onUseInAir(Player player, Item item, ItemStack itemStack, Player.Hand hand);

    void onUseOnEntity(Player player, Item item, ItemStack itemStack, Player.Hand hand, Entity entity);

    void onUseOnBlock(Player player, Item item, ItemStack itemStack, Player.Hand hand, BlockPosition position, Direction blockFace);
}
```

##### JSON
```json
{
    "id": "artifact:interactable",
    "handler": "FQCN of a class which implements Interactable"
}
``` 
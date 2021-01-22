`ItemType`s are used to add dynamic data and functionality to `Item`s.

### Using Types

### JSON

#### Type Factories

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
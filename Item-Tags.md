`ItemTag`s define a group of items which can be treated as one group. This concept is most prominent in recipes, where multiple similar items may be used in place of each other, however, it has uses outside of that as well.

For example, a tag `artifact:armor_t2` may contain the items `artifact:iron_boots`, `artifact:chain_boots`, `artifact:iron_leggings`, etc. This could be used to ensure a player is wearing appropriate armor for a specific area of a map.

### Using Tags
`ItemTag`s are all stored in the tag registry (`ItemTag.REGISTRY`).

> Registry items can be fetched using `Registry.get(Registry, Identifier);`

### JSON
In item definitions, tags can be added as one or more `Identifier`s in the `tags` property. The following are all valid (omitting other required fields, see [Item JSON](https://github.com/mworzala/artifact/wiki/Item#JSON) for more information).
```json
{
    "tags": "artifact:tag_a"
}
```

```json
{
    "tags": ["artifact:tag_a", "artifact:tag_b"]
}
```

### [WIP] Builder
If using the item builder, the following methods may be used to attach tags to an `Item`.

```java
ItemBuilder#tag(Identifier);
ItemBuilder#tag(ItemTag);
```
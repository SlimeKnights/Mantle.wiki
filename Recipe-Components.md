This page describes additional common JSON recipe features that Mantle supports.

<table>
  <thead><th>Table of Contents</th></thead>
  <tbody><td>

* [ResourceLocation](#resourcelocation)
* [Ingredient](#ingredient)
    * [Fluid Container](#fluid-container)
    * [Intersection](#intersection)
    * [Without](#without)
* [FluidIngredient](#fluidingredient)
* [EntityIngredient](#entityingredient)
* [SizedIngredient](#sizedingredient)
* [ItemOutput](#itemoutput)
* [FluidStack](#fluidstack)
</td>
</table>

## ResourceLocation

String representing the registry name of an object in the game. Format is always `<domain>:<name>`, where `<domain>` typically represents a mod or datapack ID, and `<name>` is the specific name for this object. Valid characters are any lowercase letter, any number, `-`, `_`, and `/`. A single `:` is allowed between the domain and name.

## Ingredient
Vanilla recipe input. Can be either an item stack or a tag, or additional custom types added by mods. Mantle adds a few custom ingredient types that work in any recipes with ingredient support.

### Fluid Container

Ingredient that matches a fluid container containing exactly a specified fluid amount. This ingredient also requires that emptying the container is the same as the result of `ItemStack::getContainerItem` as there is no API in Forge for an ingredient to specify what it does when drained.

#### Keys

* `type` (string): Always `mantle:fluid_container`
* `fluid` ([FluidIngredient](#fluidingredient)): Fluid to match. Must be an exact match
* `display` (Ingredient): Ingredient to display items in recipe views such as JEI. Typically a good idea to find a container which holds the desired amount of fluid.

### Intersection

Ingredient that matches anything matched by all the contained ingredients.

#### Keys

* `type` (string): Always `mantle:intersection`
* `ingredients` (array): List of [Ingredients](#ingredient). For a result to match, it must match all contained ingredients

### Without

Ingredient that matches anything in the first ingredient that is not in the second.

#### Keys

* `type` (string): Always `mantle:without`
* `base` ([Ingredient](#ingredient)): The main ingredient to match. Anything matching this ingredient but not matching `without` is valid.
* `without` ([Ingredient](#ingredient)): Ingredient to exclude.

## [FluidIngredient](/SlimeKnights/Mantle/blob/1.16/src/main/java/slimeknights/mantle/recipe/FluidIngredient.java)

A fluid recipe input. The input can be either an object, or an array of fluid ingredient objects.
### Keys
* `name` (string): The fluid's registry name. Cannot be used alongside `tag` 
* `tag` (string): Fluid tag to match. Cannot be used alongside `name`
* `amount` (integer): The fluid amount in millibuckets.  

### Examples

Matches 144mb of molten gold from Tinkers' Construct:
```json
"fluid": {
  "name": "tconstruct:molten_gold",
  "amount": 144
}
```
Matches 1000mb of water from Minecraft or 500mb of any fluid tagged as steam:
```json
"fluid": [
  {
    "name": "minecraft:water",
    "amount": 1000
  },
  {
    "tag": "forge:steam",
    "amount": 500
  }
]
```

## [EntityIngredient](/SlimeKnights/Mantle/blob/1.16/src/main/java/slimeknights/mantle/recipe/EntityIngredient.java)
An entity. Used for entity melting.  The input can be either an object, or an array of entity ingredient objects.

### Keys

Any of these three keys can be set, but no more than one.

* `type`: Registry name of the entity type.
* `types`: An array of entity type registry names. 
* `tag`: Entity type tag.

### Example

Matches the creeper entity

```json
"entity": {
  "type": "minecraft:creeper"
}
```

Matches any entity tagged as skeletons or the skeleton horse:

```json
"entity": [
  {
    "tag": "minecraft:skeletons"
  },
  {
    "type": "minecraft:skeleton_horse"
  }
]
```

Matches villagers or wandering traders:
```json
"entity": {
  "types": [
    "minecraft:villager",
    "minecraft:wandering_trader"
  ]
}
```

## [SizedIngredient](/SlimeKnights/Mantle/blob/1.16/src/main/java/slimeknights/mantle/recipe/SizedIngredient.java)
Similar to [Ingredient](#ingredient), but needs at least `amount_needed` of the ingredient to be present.

### Keys
* `ingredient` ([Ingredient](#ingredient)): Optional, if missing, the whole object is considered an ingredient. Determines the matched ingredient
* `amount_needed` (integer): Defaults to 1. The amount of `ingredient` needed for the recipe.  
### Examples

Matches a single iron reinforcement from Tinkers' Construct:
```json
{
  "item": "tconstruct:iron_reinforcement"
}
```

Matches 9 or more cobalt nuggets from Tinkers' Construct:
```json
{
  "ingredient": {
    "item": "tconstruct:cobalt_nugget"
  },
  "amount_needed": 9
}
```

## [ItemOutput](/SlimeKnights/Mantle/blob/1.16/src/main/java/slimeknights/mantle/recipe/ItemOutput.java)

Used for recipe outputs to allow crafting a result from a tag, used for better mod support.

### Keys
* `item`: Item registry name. Used for a strict item output. Cannot be used alongside `tag`
* `tag`: Forge tag. Result will be the highest priority item in the tag, as determined by Mantle's config. Cannot be used alongside `item`
* `count`: Integer. Defaults to 1. The item count.  
* `nbt`: NBT for the item. Only available if `item` is set

### Example

Return the highest priority invar ingot:
```json
"result": {
  "tag": "forge:ingots/invar"
}
```
Return the Tinkers' Construct copper ingot:
```json
"result": {
  "item": "tconstruct:copper_ingot"
}
```

## FluidStack
Similar to [FluidIngredient](#fluidingredient), but cannot take a tag (the fluid must be exact). Not added by Mantle, but Mantle adds serializing and deserializing support in [RecipeHelper](/SlimeKnights/Mantle/blob/1.16/src/main/java/slimeknights/mantle/recipe/RecipeHelper.java).

### Example
```json
"result": {
  "fluid": "tconstruct:molten_electrum",
  "amount": 288
}
```
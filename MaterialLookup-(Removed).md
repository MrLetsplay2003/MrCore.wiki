Note: Since type ids are completely gone from Spigot since MC 1.13 this class had to be removed

The MaterialLookup class can be used to look up minecraft material names (e.g. "minecraft:stone") or the "friendly" names (e.g. Stone). This can be done by using either a MaterialData instance (or material id and data), the bukkit material and its data or the minecraft material name.

## Getting a MaterialLookup instance
The MaterialLookup provides 3 methods for you to look up materials
```java
MaterialLookup.byMaterial(Material.STONE);
```
(will give you stone)<br><br>
```java
MaterialLookup.byMaterial(Material.WOOL, 15);
```
(will give you black wool)<br><br>
```java
MaterialLookup.byMaterual(someItemStack.getData());
```
(will give you the exact type of the ItemStack, e.g. green dye)<br>
<br>
## Using MaterialLookup
### getMaterial()
returns the bukkit material this MaterialLookup instance represents
### getTypeID()
returns the id of the material.<br>
This is basically equivalent to calling
```java
lookup.getMaterial().getId();
```
### getData()
returns the material data (e.g. 15 for black wool)
### getFriendlyName()
returns the "friendly" name for this material.<br>
This is the name for this material in the en_US locale in minecraft
### getMinecraftID()
returns the minecraft id for this material (e.g. "command_block").<br>
This will not be prefixed with "minecraft:"